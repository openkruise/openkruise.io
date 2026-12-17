import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Upgrade Sandboxes

This document describes how to upgrade sandboxes managed by OpenKruise Agents, including both **pre-warmed pool sandboxes** (managed by SandboxSet) and **claimed sandboxes** (already allocated to users).

:::info Version
The base upgrade flow (SandboxSet rolling update and SandboxUpdateOps recreate upgrade) is available since **v0.3.0**.
Upgrading paused sandboxes (`stateFilter`) and the `CheckpointRestore` upgrade mode require **v0.6.0**.
The `InstallerUpdate` upgrade mode requires **v0.7.0**.
:::

## Overview

OpenKruise Agents supports two upgrade scenarios:

| Scenario | Target Resource | Upgrade Method | Description |
|---|---|---|---|
| Pre-warmed pool | SandboxSet | Rolling update | Modify `spec.template` in SandboxSet to trigger a rolling upgrade of idle sandboxes |
| Claimed sandboxes | SandboxUpdateOps | Batch upgrade | Create a SandboxUpdateOps resource to batch upgrade sandboxes that are already claimed and running |

## Prerequisites

- OpenKruise Agents controller is installed and running.
- CRDs (`Sandbox`, `SandboxSet`, `SandboxUpdateOps`) are registered in the cluster.
- For claimed sandbox upgrades with lifecycle hooks, the `agent-runtime` sidecar must be enabled (for executing pre/post upgrade scripts) and `csi` must be enabled (if persistent storage mount is needed).

## Upgrade Pre-warmed Pool Sandboxes (SandboxSet)

Idle sandboxes in a warm pool are upgraded by modifying the SandboxSet template, which triggers a rolling update of the pool. Note that the controller continuously writes the warm pool's state back to the SandboxSet object, so replica count changes must go through the `scale` subresource, and template changes must be submitted as patches instead of full-object updates.

For the complete instructions, including how to use the `scale` subresource and patch-based updates, refer to [Upgrading Pre-warmed Pool Sandboxes](./warmpool-management.md#upgrading-pre-warmed-pool-sandboxes) in [Warm Pool Management](./warmpool-management.md).

## Upgrade Claimed Sandboxes (SandboxUpdateOps)

### How It Works

Claimed sandboxes are already allocated to users and running workloads. To upgrade them, you create a **SandboxUpdateOps** resource that:

1. Selects target sandboxes by label selector.
2. Applies a Strategic Merge Patch to each sandbox's template.
3. Optionally sets lifecycle hooks (pre/post upgrade) for data backup and restoration.
4. By default (`Recreate` mode), the sandbox controller then performs a recreate upgrade for each sandbox — executing the three-phase lifecycle:

```
PreUpgrade (backup) → UpgradePod (delete old pod + create new pod) → PostUpgrade (restore)
```

### Important Constraints

- **Service interruption**: The Recreate upgrade deletes the old pod and creates a new one. The sandbox will be unavailable during the upgrade.
- **Memory and IP loss**: Memory state and IP address are lost during the recreate process (the new pod gets a new IP).
- **One active SandboxUpdateOps per namespace**: Only one SandboxUpdateOps can be actively updating sandboxes in a namespace at a time.
- **Lifecycle hooks require agent-runtime**: Pre/post upgrade scripts are executed via the `agent-runtime` sidecar. Make sure `runtimes: [{name: "agent-runtime"}]` is configured on the target sandboxes.
- **Persistent storage requires CSI**: If the sandbox needs to preserve filesystem data across upgrades, `runtimes: [{name: "csi"}]` must be configured to mount external storage.

### Configuration

#### Basic Example (Image Update Only)

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-my-sandboxes
  namespace: default
spec:
  selector:
    matchLabels:
      agents.kruise.io/sandbox-template: my-sandbox-pool
  updateStrategy:
    # Maximum number of sandboxes that can be upgrading simultaneously.
    # Can be an absolute number or a percentage.
    maxUnavailable: 2
  patch:
    spec:
      containers:
        - name: sandbox
          image: my-registry/sandbox-image:v2
```

#### Full Example with Lifecycle Hooks

Use lifecycle hooks to backup workspace data before upgrade and restore it after the new pod is running:

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-with-backup
  namespace: default
spec:
  selector:
    matchLabels:
      agents.kruise.io/sandbox-template: my-sandbox-pool
  updateStrategy:
    maxUnavailable: 1
  patch:
    spec:
      containers:
        - name: sandbox
          image: my-registry/sandbox-image:v2
  lifecycle:
    preUpgrade:
      exec:
        command:
          - /bin/bash
          - -c
          - |
            # Backup workspace data to external storage before pod is destroyed
            tar czf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace .
            echo "Backup completed"
      timeoutSeconds: 120
    postUpgrade:
      exec:
        command:
          - /bin/bash
          - -c
          - |
            # Restore workspace data from external storage after new pod is ready
            if [ -f /mnt/shared/backup-$(hostname).tar.gz ]; then
              tar xzf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace
              rm -f /mnt/shared/backup-$(hostname).tar.gz
              echo "Restore completed"
            fi
      timeoutSeconds: 120
```

**Notes on lifecycle hooks:**
- `preUpgrade`: Executed **before** the old pod is deleted. Use it to save state (e.g., backup files to external/shared storage).
- `postUpgrade`: Executed **after** the new pod is running and ready. Use it to restore state.
- `timeoutSeconds`: Maximum time (in seconds) to wait for the hook to complete. Default is 60 seconds.
- The `exec.command` runs inside the sandbox via the agent-runtime (envd) interface.

### Patch Capabilities

The `spec.patch` field is applied to each selected sandbox as a
[Strategic Merge Patch](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/).
It supports the following operations:

- **Update**: change existing fields, such as a container image or environment variables.
- **Add**: introduce new fields, such as an additional volume or volume mount.
- **Delete**: remove a list item (e.g. a volume or mount) by marking it with `$patch: delete` and its merge key.

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: patch-demo
  namespace: default
spec:
  patch:
    spec:
      containers:
        - name: sandbox
          image: my-registry/sandbox-image:v2   # update
          env:
            - name: LOG_LEVEL                    # add
              value: debug
      volumes:
        - name: legacy-cache                     # delete
          $patch: delete
```

### Upgrade Modes

:::info Version
The `CheckpointRestore` mode is available since **v0.6.0**, and the `InstallerUpdate` mode is available since **v0.7.0**.
:::

`spec.updateStrategy.type` selects how each sandbox is upgraded:

| Mode | Pod replaced? | What is preserved | Image change | Best for |
|---|---|---|---|---|
| `Recreate` (default) | Yes — deletes the old pod and creates a new one | Nothing: rootfs, memory, and IP are all lost | Yes | Business container image changes; use lifecycle hooks to back up and restore data. |
| `CheckpointRestore` | Yes — deletes the old pod and creates a new one from a checkpoint | Rootfs of containers whose image is unchanged | **No** | Sidecar or non-image field updates that must keep filesystem state. |
| `InstallerUpdate` | **No** — injects an ephemeral installer container into the running pod | Pod, IP address, writable layer, and running processes; the target container is not restarted | **No** | Replacing files inside a running sandbox (for example, upgrading an agent harness) without interrupting the container. |

<Tabs>
<TabItem value="Recreate" label="Recreate (default)">

Deletes the old pod and creates a new one. The sandbox is unavailable during the upgrade and gets a new IP; rootfs, memory, and IP are all lost. Container images can be changed. Use lifecycle hooks (`preUpgrade` / `postUpgrade`) to back up and restore data when needed.

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-image
  namespace: default
spec:
  selector:
    matchLabels:
      agents.kruise.io/sandbox-template: my-sandbox-pool
  updateStrategy:
    type: Recreate
    maxUnavailable: 2
  patch:
    spec:
      containers:
        - name: sandbox
          image: my-registry/sandbox-image:v2
```

</TabItem>
<TabItem value="CheckpointRestore" label="CheckpointRestore">

Takes a checkpoint of the rootfs before the upgrade, deletes the old pod, and restores the rootfs onto the new pod, preserving filesystem state for containers whose image is unchanged. The pod is still replaced, so the sandbox is temporarily unavailable and gets a new IP. The business container image **cannot** be changed; only sidecar versions (via annotation) or non-image fields (env, resources, volumes) can be updated.

:::warning
Changing the business container image while using `CheckpointRestore` causes the rootfs to be lost. Use `CheckpointRestore` only for sidecar or non-image field updates; use `Recreate` when the business image must change.
:::

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-sidecar
  namespace: default
spec:
  updateStrategy:
    type: CheckpointRestore
  patch:
    metadata:
      annotations:
        # Bump this value to trigger a sidecar version update
        agents.kruise.io/upgrade-sidecar: "20260714"
```

</TabItem>
<TabItem value="InstallerUpdate" label="InstallerUpdate">

Leaves the pod and its containers running in place. The controller injects an ephemeral container that joins the target container's PID namespace and writes new files into the target container's filesystem through `/proc/1/root`. The writable layer, installed packages, caches, and process memory survive, and the target container is not restarted. Container images **cannot** be changed; the update payload is carried by the installer image instead.

The result is written to the container's writable layer, so it is lost if the container restarts, the pod is replaced, a `Stop` pause deletes the pod, or the sandbox is recycled. Use `Commit` to bake the result into an image or install onto a persistent volume if the content must outlive the pod.

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-harness
  namespace: default
spec:
  selector:
    matchLabels:
      app: my-sandbox
  updateStrategy:
    type: InstallerUpdate
    installer:
      # The installer image carries both the update payload and the tooling to install it.
      image: registry.example.com/harness-installer:1.4.0
```

For `InstallerUpdate`, `updateStrategy.installer` is required and `spec.patch` is normally omitted because the update comes from the installer image rather than a template patch. See [InstallerUpdate Example](#installerupdate-example) below for a complete walkthrough and the installer contract.

#### InstallerUpdate Example

This example upgrades an agent harness installed in a running sandbox from `1.3.0` to `1.4.0` without replacing the Pod, changing the container image, or restarting the sandbox container. The controller drives the upgrade through `PreUpgrade → Installing → PostUpgrade → Succeeded`; `Checkpointing` and `UpgradePod` are skipped. For the design rationale and full installer contract, see the [SandboxUpdateOps InstallerUpdate Strategy proposal](https://github.com/openkruise/agents/blob/master/docs/proposals/20261023-sandboxupdateops-installer-update.md).

##### How the upgrade works

1. The `SandboxUpdateOps` selects claimed sandboxes by label and sets `spec.upgradePolicy` on each sandbox to `InstallerUpdate` with a patch version equal to the ops UID. `spec.template` is not modified.
2. The sandbox controller runs the optional `preUpgrade` hook.
3. The controller injects an ephemeral container named `installer-<hash>` into the running Pod. The container joins the target container's PID namespace, so the target's root filesystem is available at `/proc/1/root`.
4. The installer writes the new files into the target container's filesystem through `/proc/1/root` (exported as `SANDBOX_INSTALLER_TARGET_ROOT`). The Pod is not replaced and the target container is not restarted.
5. After the installer exits with code `0`, the sandbox records `status.completedPatchVersion`, and the optional `postUpgrade` hook runs inside the target container to restart the harness and assert the new version.

##### Complete example

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-harness-1-4-0
  namespace: default
spec:
  selector:
    matchLabels:
      app: my-harness-sandbox
  updateStrategy:
    type: InstallerUpdate
    maxUnavailable: 1
    installer:
      # Carries the 1.4.0 payload and the tooling that installs it.
      image: registry.example.com/harness-installer:1.4.0
      command:
        - /bin/bash
        - -ec
        - |
          # Exit 125 if the runtime did not apply namespace targeting.
          [ /proc/1/root -ef / ] && { echo "namespace targeting unavailable" >&2; exit 125; }

          # Run tooling from the installer image and redirect its output into the
          # target container's filesystem.
          /opt/installer/install-harness \
            --version 1.4.0 \
            --prefix "$SANDBOX_INSTALLER_TARGET_ROOT/opt/harness"

          # Exit 126 if absolute /proc/1/root paths were baked into the result.
          if grep -rq "$SANDBOX_INSTALLER_TARGET_ROOT" "$SANDBOX_INSTALLER_TARGET_ROOT/opt/harness"; then
            echo "installed files contain absolute target paths" >&2
            exit 126
          fi
      targetContainerName: sandbox
      env:
        - name: HARNESS_CHANNEL
          value: stable
      imagePullPolicy: IfNotPresent
      timeoutSeconds: 600
  lifecycle:
    postUpgrade:
      exec:
        command:
          - /bin/bash
          - -ec
          - |
            /opt/harness/bin/restart-harness
            /opt/harness/bin/harness --version | grep -F 1.4.0
      timeoutSeconds: 120
  stateFilter:
    states:
      - Running
      - Paused
```

##### Installer contract and fields

The controller injects the following environment variables into the installer container. Operator-provided `installer.env` entries cannot use the reserved `SANDBOX_INSTALLER_` prefix.

| Variable | Value |
|---|---|
| `SANDBOX_INSTALLER_TARGET_ROOT` | `/proc/1/root`, the root filesystem of the target container |
| `SANDBOX_INSTALLER_TARGET_CONTAINER` | Resolved target container name |
| `SANDBOX_INSTALLER_PATCH_VERSION` | Patch version of this operation (the `SandboxUpdateOps` UID) |
| `SANDBOX_NAME`, `SANDBOX_NAMESPACE`, `SANDBOX_UID` | Identity of the sandbox |

Key fields:

| Field | Description |
|---|---|
| `updateStrategy.installer.image` | Required. Installer image carrying the payload and tooling. Its tag is the record of what was installed. |
| `updateStrategy.installer.command` | Optional argv entrypoint; defaults to the image's `ENTRYPOINT`/`CMD`. It should be idempotent so a later operation can install over a previous result. |
| `updateStrategy.installer.targetContainerName` | Optional target container; defaults to the first container of the sandbox Pod template. |
| `updateStrategy.installer.env` | Optional environment variables appended to the injected ones. |
| `updateStrategy.installer.securityContext` | Optional full override. When unset, the controller adds `SYS_PTRACE` and inherits the target container's `runAsUser` when set. `privileged: true` is rejected. |
| `updateStrategy.installer.imagePullPolicy` | Optional; defaults to `IfNotPresent`. The Pod's existing `imagePullSecrets` are used for private registries. |
| `updateStrategy.installer.timeoutSeconds` | Optional; defaults to `600`. Bounds the install starting when the sandbox enters `Installing`, including image pull time. |
| `lifecycle.preUpgrade` / `lifecycle.postUpgrade` | Optional hooks executed inside the sandbox via `agent-runtime` before installation and after the installer exits successfully. `postUpgrade` is the right place to restart the harness and verify the new version. |
| `stateFilter.states` | Optional; defaults to `[Running]`. Add `Paused` to upgrade paused sandboxes: the controller wakes each sandbox, installs, then re-pauses it. |

Reserved installer exit codes:

| Exit code | Meaning |
|---|---|
| `0` | Install succeeded; advance to `PostUpgrade`. |
| `125` | Container runtime does not support namespace targeting. |
| `126` | The installed files contain absolute `/proc/1/root` paths and will not work inside the target. |
| Other non-zero | Installer failed; the error message is copied into the `Upgrading` condition. |

##### Requirements and limitations

- **Container runtime support**: the runtime must implement CRI namespace targeting (`targetContainerName`). A runtime that does not support it can leave `/proc/1/root` pointing at the installer's own root, so the example's `-ef` guard is important.
- **PID 1 must not be the harness**: if the harness is PID 1 of the target container, stopping it terminates the container, the kubelet creates a fresh writable layer, and the installed files are lost. Run an init or supervisor as PID 1 and the harness as its child, then restart only the harness in `postUpgrade`.
- **No shared PID namespace**: sandboxes with `shareProcessNamespace: true` or `hostPID: true` fail at the `Installing` step because `/proc/1/root` would not point at the target container. The controller checks this before injecting.
- **Cannot directly execute binaries in the target container**: the ephemeral container shares the target's PID and IPC namespaces, not its mount namespace. Files written through `/proc/1/root` land in the target, but binaries executed from `/proc/1/root/...` load the installer image's loader and libraries. Run only tooling from the installer image with its output redirected into `$SANDBOX_INSTALLER_TARGET_ROOT`, and verify the result in `postUpgrade`. If you must run a binary inside the target's mount namespace, the installer command can opt into `nsenter`, for example `nsenter -t 1 -m -p -i -n -- sh -c 'cd / && /opt/harness/bin/restart-harness'`. This requires granting `CAP_SYS_ADMIN` yourself alongside `SYS_PTRACE` in `installer.securityContext.capabilities.add`, and the failure is reported as `InstallingFailed` without retry; keeping a version-asserting `postUpgrade` hook is still recommended.
- **No image changes**: `spec.patch` must not change any container or init container image, and `spec.template` stays unchanged. `spec.patch` is normally omitted.
- **One attempt per operation**: a non-zero exit, timeout, or failed `postUpgrade` is terminal for that patch version and fail-stops the batch. The ephemeral container cannot be removed, restarted, or stopped; a runaway installer keeps running until the Pod is deleted. Recover by creating a new `SandboxUpdateOps` (which carries a new patch version and injects a new container). If `postUpgrade` failed after a successful install, create a new operations object with only the `postUpgrade` hook and no installer side effects you want to repeat.
- **Durability**: the installed files live in the container's writable layer. They survive while the Pod keeps running, but are lost if the container restarts, the Pod is deleted or evicted, a `Stop` pause deletes the Pod, or the sandbox is recycled. Use `Commit` to bake the writable layer into an image, or install onto persistent storage mounted through a PVC, if the result must outlive the Pod.
- **Dependencies**: `postUpgrade` and `preUpgrade` hooks require `runtimes: [{name: "agent-runtime"}]`. Each operation appends one permanent entry to the Pod's `ephemeralContainers`; there is at most one per operation.

</TabItem>
</Tabs>

### Upgrading Paused Sandboxes

:::info Version
Upgrading paused sandboxes is available since **v0.6.0**.
:::

By default, a SandboxUpdateOps only upgrades sandboxes in the `Running` state. To include paused sandboxes, add
`Paused` to `spec.stateFilter.states`. The controller wakes each paused sandbox, upgrades it, and then re-pauses it if
`spec.paused` remains `true` on the sandbox.

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-with-paused
  namespace: default
spec:
  stateFilter:
    states:
      - Running
      - Paused
```

### Applying the Upgrade

```bash
kubectl apply -f sandboxupdateops.yaml
```

### Monitoring Progress

Check the SandboxUpdateOps status:

```bash
kubectl get sandboxupdateops upgrade-my-sandboxes
```

Example output:

```
NAME                    PHASE      TOTAL   UPDATED   UPDATING   FAILED   AGE
upgrade-my-sandboxes    Updating   10      3         2          0        5m
```

| Field | Description |
|---|---|
| `PHASE` | Current phase: `Pending`, `Updating`, `Completed`, or `Failed` |
| `TOTAL` | Total number of sandboxes selected for update |
| `UPDATED` | Number of sandboxes successfully updated |
| `UPDATING` | Number of sandboxes currently being updated |
| `FAILED` | Number of sandboxes that failed to update |

Check individual sandbox status during upgrade:

```bash
kubectl get sandbox -l agents.kruise.io/sandbox-template=my-sandbox-pool
```

A sandbox going through the upgrade will show phase `Upgrading` and transition back to `Running` once the upgrade is complete.

### Detailed Sandbox Upgrade Status

Inspect the conditions on a specific sandbox to see the upgrade progress:

```bash
kubectl get sandbox <sandbox-name> -o yaml
```

The `Upgrading` condition indicates the current stage:

| Condition Reason | Description |
|---|---|
| `PreUpgrade` | Executing the pre-upgrade lifecycle hook |
| `PreUpgradeFailed` | Pre-upgrade hook failed |
| `Installing` | Waiting for the injected installer container to finish (InstallerUpdate) |
| `InstallingFailed` | Installer container failed, exited 125/126, or exceeded `timeoutSeconds` (InstallerUpdate) |
| `UpgradePod` | Deleting old pod and creating new pod |
| `UpgradePodFailed` | New pod failed to start (e.g., image pull error, container crash) |
| `PostUpgrade` | Executing the post-upgrade lifecycle hook |
| `PostUpgradeFailed` | Post-upgrade hook failed |
| `Succeeded` | Upgrade completed successfully |

Example condition during upgrade:

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: Sandbox
metadata:
  name: my-sandbox
  namespace: default
spec:
  paused: false
status:
  phase: Upgrading
  conditions:
    - type: Ready
      status: "False"
      reason: Upgrading
      message: "sandbox is upgrading"
    - type: Upgrading
      status: "False"
      reason: UpgradePod
      message: ""
```

## Upgrade Lifecycle Flow

The following diagram illustrates the three-phase Recreate upgrade lifecycle for a single sandbox:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Sandbox Upgrade Flow                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Template Changed (revision mismatch detected)                  │
│       │                                                         │
│       ▼                                                         │
│  ┌──────────┐   success   ┌────────────┐   success   ┌───────┐ │
│  │PreUpgrade├────────────►│ UpgradePod ├────────────►│Post   │ │
│  │ (backup) │             │(delete old │             │Upgrade│ │
│  └────┬─────┘             │ create new)│             │(restore)││
│       │                   └─────┬──────┘             └───┬───┘ │
│       │ fail                    │ fail                    │fail │
│       ▼                         ▼                        ▼     │
│  PreUpgrade              UpgradePod                PostUpgrade  │
│  Failed                  Failed                    Failed       │
│                                                                 │
│  On success of PostUpgrade:                                     │
│    Phase: Upgrading → Running                                   │
│    Ready: False → True                                          │
│    Upgrading condition: Succeeded                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Troubleshooting

### Diagnosing Upgrade Failures

Check the sandbox conditions for detailed error information:

```bash
kubectl get sandbox <sandbox-name> -o jsonpath='{.status.conditions}' | jq .
```

### Pre-Upgrade Hook Failed

**Symptom**: Sandbox stuck in `Upgrading` phase with condition reason `PreUpgradeFailed`.

**Resolution**:
1. Check the error message in the `Upgrading` condition for script failure details.
2. Fix the pre-upgrade script.
3. Delete the failed SandboxUpdateOps and create a new one to retry.

If backup is not needed, remove the `lifecycle` section from the SandboxUpdateOps spec.

### UpgradePod Failed

**Symptom**: Sandbox stuck in `Upgrading` phase with condition reason `UpgradePodFailed`.

**Common causes**:
- Image pull errors (wrong image name or registry authentication issues).
- Container crash loops (application startup failures).
- Insufficient node resources.

**Resolution**:
1. Check the condition message for container error details.
2. Fix the underlying issue (image, resources, etc.).
3. Delete the failed SandboxUpdateOps and create a new one. If `postUpgrade` hooks are configured, create a new SandboxUpdateOps with only the `postUpgrade` hook (no `preUpgrade` and no `patch`) to complete the recovery.

### Post-Upgrade Hook Failed

**Symptom**: Sandbox stuck in `Upgrading` phase with condition reason `PostUpgradeFailed`.

**Resolution**:
1. Check the error message for script failure details.
2. Fix the post-upgrade script.
3. Delete the failed SandboxUpdateOps and create a new one with only the `postUpgrade` lifecycle (no `preUpgrade` or `patch`) to retry the restoration step.

### Rollback

Two rollback paths are available:

- **Recommended (when a checkpoint exists)**: if a `Checkpoint` was taken before the upgrade (for example, in
  `CheckpointRestore` mode), clone the sandbox from that Checkpoint to restore the previous state. See
  [Snapshot Management](./checkpoint.md#creating-a-sandbox-from-a-checkpoint).
- **Recreate with the original config**: create a new SandboxUpdateOps whose `patch` reverts to the original
  image/configuration.

:::tip
On any retry that runs **after** the pod has already been rebuilt (for example, recovering from an `UpgradePodFailed` or
`PostUpgradeFailed` state), remove the `preUpgrade` hook so the backup step is not executed again. Keep only the
`postUpgrade` hook if restoration is still needed.
:::

To rollback by recreating with the original config:

1. Delete the current SandboxUpdateOps:
   ```bash
   kubectl delete sandboxupdateops <name>
   ```

2. Create a new SandboxUpdateOps that reverts the patch (set the original image/configuration):
   ```yaml
   apiVersion: agents.kruise.io/v1alpha1
   kind: SandboxUpdateOps
   metadata:
     name: rollback-sandboxes
     namespace: default
   spec:
     patch:
       spec:
         containers:
           - name: sandbox
             image: my-registry/sandbox-image:v1  # Revert to the previous version
     lifecycle:
       postUpgrade:
         exec:
           command:
             - /bin/bash
             - -c
             - |
               # Restore data if needed
               if [ -f /mnt/shared/backup-$(hostname).tar.gz ]; then
                 tar xzf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace
               fi
         timeoutSeconds: 120
   ```

## Pausing an Update Operation

You can pause an ongoing SandboxUpdateOps to stop it from upgrading additional sandboxes:

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-my-sandboxes
  namespace: default
spec:
  paused: true
```

This prevents new sandboxes from being picked up for upgrade but does not affect sandboxes that are already mid-upgrade.
