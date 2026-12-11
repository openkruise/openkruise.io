import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# On-Demand Volume Mounting

This guide shows how to dynamically mount existing Persistent Volumes (PVs) into a sandbox at claim time. This is useful when you want to share storage across multiple sandboxes or attach pre-existing data volumes without defining them in the `SandboxSet` template.

## Overview

On-demand volume mounting lets you declare one or more PV mounts when claiming a sandbox, rather than provisioning a new PVC per sandbox through `volumeClaimTemplates`. The mount is performed by `agent-runtime` and the CSI sidecars injected into the sandbox Pod.

Key characteristics:

- Prepare the PV before claiming, either through Kubernetes or the E2B volume API.
- The same PV can be mounted into multiple sandboxes when its CSI driver and access mode support the requested sharing (for example, `ReadWriteMany` for cross-node access).
- Mounts can be requested through the Kubernetes `SandboxClaim` API, standard E2B `volumeMounts`, or the Kruise CSI metadata extension.
- In the E2B API, the volume `name` is the PVC name and `volumeID` is the bound PV name. They are not interchangeable.

## Prerequisites

1. The `SandboxSet` used to provide sandboxes must enable the `csi` and `agent-runtime` runtimes. For details on runtime injection, see [Runtime Injection](./runtime-injection.md).
2. One or more PVs must already exist in the cluster and be accessible from the sandbox nodes.
3. If your CSI driver requires credentials, the corresponding Secret must be created in advance and referenced by the PV.
4. To use `/volumes` endpoints, deploy a `sandbox-manager` build that includes [E2B volume API support](https://github.com/openkruise/agents/pull/1305) and enable `--e2b-enable-volume-api` (default: `false`). Otherwise these endpoints return `404`. This flag does not disable the mount interfaces.
5. For E2B examples, configure `E2B_API_URL`, `E2B_SANDBOX_URL`, and `E2B_API_KEY` as described in [E2B SDK Integration](./e2b-client.md). `E2B_API_URL` must be the control-plane base URL. Use a Python `e2b` SDK version that exposes `Volume` and supports `Sandbox.create(volume_mounts=...)`; the SDK reads these connection settings from the environment. Kubernetes examples use `default`; E2B volume operations use the API key team's namespace (the manager's system namespace for admin-team keys). Adjust the Kubernetes examples to that namespace when sharing volumes with E2B.

## Enable Mount Capability in SandboxSet

Add the `csi` and `agent-runtime` entries to `spec.runtimes` of your `SandboxSet`. The framework will automatically inject the required CSI sidecars and `agent-runtime` into every sandbox created from this template.

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxSet
metadata:
  name: shared-storage-template
  namespace: default
spec:
  replicas: 3
  runtimes:
    - name: csi
    - name: agent-runtime
  template:
    spec:
      containers:
        - name: sandbox
          image: ubuntu:latest
          command: ["sleep", "infinity"]
```

## Prepare a PersistentVolume

### Prepare a StorageClass

Dynamic provisioning through a PVC or the E2B volume API requires a StorageClass backed by an installed CSI driver. A manually provisioned static PV does not require one. The following is a template: replace `provisioner` and `parameters` with your provider's configuration, and ensure the injected CSI sidecars support the same driver.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: shared-storage
  annotations:
    e2b.agents.kruise.io/default-storage-class: "true"
    e2b.agents.kruise.io/default-volume-size: "10Gi"
    e2b.agents.kruise.io/default-volume-access-mode: "ReadWriteMany"
provisioner: csi-driver.example.com
parameters:
  server: <STORAGE_SERVER_ADDRESS>
  share: <STORAGE_SHARE_NAME>
reclaimPolicy: Retain
volumeBindingMode: Immediate
```

Kruise Agents uses these custom annotations as defaults for E2B volume creation:

| Annotation | Meaning |
| --- | --- |
| `e2b.agents.kruise.io/default-storage-class` | Set to `"true"` to select this class when the request omits a StorageClass. If several classes are marked, the newest-created class wins. |
| `e2b.agents.kruise.io/default-volume-size` | Default PVC capacity when the request omits the volume size. Use a positive Kubernetes quantity, such as `10Gi`. |
| `e2b.agents.kruise.io/default-volume-access-mode` | Default PVC access mode when the request omits it: `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`, or `ReadWriteOncePod`. |

These annotations do not alter CSI mount options such as `subPath` or `readOnly`, and Kubernetes does not apply them to PVCs created directly. The E2B default-class annotation is distinct from Kubernetes's `storageclass.kubernetes.io/is-default-class`. Use `volumeBindingMode: Immediate`: the E2B API rejects `WaitForFirstConsumer` because it waits for PVC binding before returning a volume, without creating a consumer Pod.

### Create the Volume

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

For static storage, create a PV and a PVC that explicitly references it. The example uses a generic CSI driver; replace `driver`, `volumeHandle`, and `volumeAttributes` with your provider's actual values.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: shared-pv
spec:
  accessModes:
    - ReadWriteMany
  capacity:
    storage: 50Gi
  csi:
    driver: csi-driver.example.com
    volumeHandle: shared-pv
    volumeAttributes:
      server: <STORAGE_SERVER_ADDRESS>
      share: <STORAGE_SHARE_NAME>
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  volumeMode: Filesystem
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-volume
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 50Gi
  storageClassName: ""
  volumeName: shared-pv
  volumeMode: Filesystem
```

Alternatively, let the CSI driver dynamically provision a PV through the prepared StorageClass:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-volume
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: shared-storage
  volumeMode: Filesystem
```

Choose one of these alternatives, apply its manifest, then wait for the PVC to become `Bound`:

```bash
kubectl get pvc shared-volume -n default -w
kubectl get pvc shared-volume -n default -o jsonpath='{.spec.volumeName}'
```

Use the resulting PV name in `SandboxClaim.spec.dynamicVolumesMount[].pvName` or the CSI metadata extension. E2B get/connect also require a bound PVC in the caller's namespace; a standalone PV is sufficient only for raw-PV mounts. A PVC created directly through Kubernetes is normally unowned: use its PV name in metadata, not standard E2B mounts, which resolve only caller-owned volumes. For CSI credentials, configure the PV's Secret references according to your provider's documentation.

</TabItem>
<TabItem value="e2b" label="E2B API">

Create a volume with `Volume.create`, which calls the standard `POST /volumes` interface. The name becomes the PVC name in the caller's namespace:

```python
from e2b import Volume

volume = Volume.create("shared-volume", request_timeout=90)
print(volume.name)
print(volume.volume_id)
```

With the annotated StorageClass above, this creates a `10Gi`, `ReadWriteMany` PVC using `shared-storage`. The manager waits for it to bind to a PV, then the SDK returns a `Volume` instance:

| SDK attribute | Meaning |
| --- | --- |
| `volume.name` | PVC name (`shared-volume`); use this as the value in `Sandbox.create(volume_mounts=...)` |
| `volume.volume_id` | Bound PV name (`volumeID` in the REST response); use this as the metadata extension's `pvName` and in volume get/connect/destroy calls |
| `volume.token` | Reserved field, always an empty string; not an authentication token |

The StorageClass annotations provide Kruise-specific defaults without changing the standard request body. Explicit per-request headers override these defaults:

| Header | Purpose | When omitted |
| --- | --- | --- |
| `x-e2b-kruise-volume-storage-class` | StorageClass name | Use the class marked with the Kruise default-class annotation |
| `x-e2b-kruise-volume-size` | Positive Kubernetes storage quantity | Use the selected class's default-size annotation |
| `x-e2b-kruise-volume-access-mode` | PVC access mode | Use the selected class's default-access-mode annotation |
| `x-e2b-kruise-volume-wait-success-seconds` | Integer binding timeout, in seconds | `60`; non-positive values also use `60` |

Pass Kruise's custom headers through the SDK's `api_headers` parameter. For example, create a different volume with explicit options:

```python
from e2b import Volume

volume = Volume.create(
    "custom-volume",
    api_headers={
        "x-e2b-kruise-volume-storage-class": "shared-storage",
        "x-e2b-kruise-volume-size": "20Gi",
        "x-e2b-kruise-volume-access-mode": "ReadWriteMany",
        "x-e2b-kruise-volume-wait-success-seconds": "120",
    },
    request_timeout=150,
)
print(volume.volume_id)
```

`request_timeout` is the SDK's HTTP timeout in seconds; set it longer than the server-side binding timeout so the SDK can receive the result.

There are no built-in size or access-mode defaults: missing required options without valid annotations return `400`. Names must be valid DNS-1123 labels. A same-owner create with an existing name returns its bound volume without resizing or reconfiguring it; a foreign-owner name collision returns `403`. A binding timeout returns `500` and leaves the PVC for inspection or retry.

</TabItem>
</Tabs>

## Mount Volumes When Claiming

Use the PV prepared above. For dynamically provisioned storage, replace `shared-pv` with the PVC's actual `spec.volumeName`. If `/data1` or `/data2` already exists, it must be empty. Ensure `sub/dir` already exists on the volume before using the sub-path examples.

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

### Via SandboxClaim

Declare `dynamicVolumesMount` in your `SandboxClaim`. This interface takes PV names directly and does not require the E2B volume API:

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxClaim
metadata:
  name: shared-storage-claim
  namespace: default
spec:
  templateName: shared-storage-template
  replicas: 1
  claimTimeout: 5m
  dynamicVolumesMount:
    - pvName: shared-pv
      mountPath: /data1
    - pvName: shared-pv
      mountPath: /data2
      subPath: sub/dir
      readOnly: true
```

| Field | Description | Required |
| --- | --- | --- |
| `pvName` | Name of the existing PV | Yes |
| `mountPath` | Mount target path in the container | Yes |
| `subPath` | Sub-directory within the persistent volume | No |
| `readOnly` | Whether to mount read-only; defaults to `false` | No |

</TabItem>
<TabItem value="e2b" label="E2B API">

### Standard E2B Volume Mounts

Pass a path-to-volume-name dictionary to `Sandbox.create(volume_mounts=...)`. Each value is the volume's **PVC name**, such as `shared-volume`, not its `volumeID` or PV name:

```python
from e2b import Sandbox

sbx = Sandbox.create(
    template="shared-storage-template",
    timeout=300,
    volume_mounts={"/data1": "shared-volume"},
)
```

The SDK serializes this dictionary as `volumeMounts` entries with `name` and `path`; the CSI metadata extension below uses `mountPath` instead. The manager resolves names through caller-owned, bound PVCs in the caller's namespace and mounts the corresponding PV. Missing, unbound, or foreign-owned names fail with `400` when lookup is needed. Standard mounts work independently of `--e2b-enable-volume-api`, provided the owned PVCs already exist.

Use the same API key that created `shared-volume`. To mount a Kubernetes-created unowned volume, use the raw-PV metadata extension instead.

### Kruise CSI Metadata Extension

Use `e2b.agents.kruise.io/csi-volume-config` to specify raw PV names and CSI-specific options. Its metadata value is a **JSON-encoded string containing an array**, not an embedded JSON array:

```python
import json
from e2b import Sandbox

csi_config = json.dumps([
    {"pvName": "shared-pv", "mountPath": "/data1"},
    {"pvName": "shared-pv", "mountPath": "/data2", "subPath": "sub/dir", "readOnly": True}
])

sbx = Sandbox.create(template="shared-storage-template", timeout=300, metadata={
    "e2b.agents.kruise.io/csi-volume-config": csi_config
})
```

| Field | Type | Description | Required |
| --- | --- | --- | --- |
| `pvName` | String | Existing PV name, also returned as E2B `volumeID` | Yes for metadata-only mounts; may be omitted when a standard mount on the same path supplies the PV |
| `mountPath` | String | Mount target path in the container | Yes |
| `subPath` | String | Sub-directory within the persistent volume | No |
| `readOnly` | Boolean | Whether to mount read-only; defaults to `false` | No |
| `attributes` | String map | Provider-specific volume attributes; `path`, `authType`, and `csi.storage.k8s.io/*` keys are reserved | No |

Do not put credentials in `attributes`: these values are persisted in sandbox annotations. Use the CSI driver's Secret references instead.

This extension does not require `/volumes` endpoints or a bound PVC for raw-PV lookup. It does not replace the CSI driver's access or credential requirements.

### Combine Standard Mounts and Metadata

Use standard E2B volume names for lookup, then add CSI options on the same `mountPath`. Here, the `/data1` metadata entry omits `pvName` and inherits the PV resolved from `shared-volume`; the `/data2` entry mounts a raw PV independently:

```python
import json
from e2b import Sandbox

sbx = Sandbox.create(
    template="shared-storage-template",
    timeout=300,
    volume_mounts={"/data1": "shared-volume"},
    metadata={
        "e2b.agents.kruise.io/csi-volume-config": json.dumps([
            {"mountPath": "/data1", "subPath": "sub/dir", "readOnly": True},
            {"pvName": "shared-pv", "mountPath": "/data2"},
        ])
    },
)
```

The merge is keyed by `mountPath`, not by volume name:

- Different paths keep both mounts.
- On the same path, the metadata entry replaces the standard mount. Its `subPath` and `readOnly` apply. With an explicit `pvName`, it uses that PV directly and skips lookup of the overridden standard name.
- If metadata omits `pvName`, it borrows the resolved PV only from a standard mount on the same path. With native mounts present, a metadata entry missing both `pvName` and a matching standard path fails with `400`; metadata-only mounts must supply `pvName`.

</TabItem>
</Tabs>

## Verify the Mount

After the `SandboxClaim` reaches the `Completed` phase, list the sandboxes allocated by the claim:

```bash
kubectl get sandbox -n default -l agents.kruise.io/claim-name=shared-storage-claim
```

Expected output:

```text
NAME                          STATUS    AGE
shared-storage-template-xxx   Running   22h
```

Run a command inside the sandbox Pod to verify the mount:

```bash
kubectl exec -it <POD_NAME> -- df -h /data1
```

You should see the mounted volume at the requested path.

## Notes

- On-demand volume mounting relies on `agent-runtime` and CSI sidecars. It may affect sandbox delivery speed compared to claiming a sandbox without extra mounts.
- Mount paths must be absolute, normalized, and outside protected system or executable paths. Standard E2B mount paths must also be unique. Existing target directories must be empty; they do not need to preexist.
- If `subPath` is specified, the sub-directory is not automatically created on the storage backend. Ensure it exists before mounting, or use a storage driver that creates missing directories.

## Manage PersistentVolume

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

### View the Volume

Inspect the namespaced PVC and its cluster-scoped PV:

```bash
kubectl get pvc -n default
kubectl get pvc shared-volume -n default -o yaml
kubectl get pv shared-pv -o yaml
```

The PVC must be `Bound` before it can be connected through E2B. Its `spec.volumeName` identifies the PV.

### Connect an Existing Volume

Kubernetes has no separate E2B-style volume connection operation. Reuse the PV name in `SandboxClaim.spec.dynamicVolumesMount`, or connect it through the E2B API below. If a static PV has no PVC, create the PVC shown in the preparation section before using E2B volume lookup.

### Delete the Volume

Stop all sandboxes using the volume before deleting its PVC:

```bash
kubectl delete pvc shared-volume -n default
```

For a PV whose `persistentVolumeReclaimPolicy` is `Retain`, the PV and backing data remain and need administrator cleanup. After confirming the data is no longer needed, delete the retained PV object:

```bash
kubectl delete pv shared-pv
```

Deleting a retained PV object does not delete the backing storage; clean it up separately according to the CSI provider's instructions. A `Delete` reclaim policy can remove the backing data when its PVC is deleted.

</TabItem>
<TabItem value="e2b" label="E2B API">

### View the Volume

Use `Volume.list()` to list caller-owned, bound volumes (`[]` when empty), without pagination. Use the class method `Volume.get_info(volume_id)` to retrieve a single volume by its PV name. Replace `shared-pv` with the `volume.volume_id` returned when creating the volume:

```python
from e2b import Volume

for volume in Volume.list():
    print(volume.name, volume.volume_id)

info = Volume.get_info("shared-pv")
print(info.name, info.volume_id)
```

### Connect an Existing Volume

Use `Volume.connect(volume_id)` with the **PV name**, not the **PVC name** passed to `Volume.create` or used in `Sandbox.create(volume_mounts=...)`:

```python
from e2b import Volume

volume = Volume.connect("shared-pv")
print(volume.name, volume.volume_id)
```

The SDK connects through `GET /volumes/{volumeID}` and returns a `Volume` instance. This is lookup only: it does not create a PVC, bind an unbound PV, adopt ownership, claim a sandbox, or mount the volume. For caller-owned volumes, use `volume.name` in standard E2B mounts; for unowned volumes, use `volume.volume_id` as the metadata extension's `pvName`.

Kruise also provides `POST /volumes/connect`, whose `name` field is the PV name. The Python SDK's `Volume.connect` does not use this extension; both interfaces resolve the volume through a bound PVC in the caller's namespace.

Only bound PVCs in the caller's namespace are resolvable. A PV without one returns `404`; multiple bound PVCs referencing the same PV are rejected as ambiguous. Volumes owned by another caller also return `404`. An unowned, pre-existing PVC can be viewed and connected by authenticated callers, but is not listed or deletable through E2B. Ownership is tied to the API key ID, not merely team membership.

### Delete the Volume

Stop all sandboxes using the volume, then call `Volume.destroy(volume_id)` with its PV name:

```python
from e2b import Volume

accepted = Volume.destroy("shared-pv")
print(accepted)
```

The SDK returns `True` when DELETE is accepted (`204`), or `False` when the API returns `404`, including for missing, foreign-owned, or unowned volumes. Deletion requires an exact owner match and removes the backing PVC, not the PV directly. The PV's reclaim policy determines whether its backing storage is retained or deleted; `True` does not guarantee that the backing data has already been removed.

</TabItem>
</Tabs>
