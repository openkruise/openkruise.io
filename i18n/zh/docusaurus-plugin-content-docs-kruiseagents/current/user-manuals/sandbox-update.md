import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 升级沙箱

本文档介绍如何升级由 OpenKruise Agents 管理的沙箱，包括 **预热池沙箱**（由 SandboxSet 管理）和 **已认领沙箱**（已分配给用户）。

:::info 版本
基础升级流程（SandboxSet 滚动升级和 SandboxUpdateOps 重建升级）自 **v0.3.0** 起可用。
升级已暂停沙箱（`stateFilter`）以及 `CheckpointRestore` 升级模式需要 **v0.6.0**。
`InstallerUpdate` 升级模式需要 **v0.7.0**。
:::

## 概述

OpenKruise Agents 支持两种升级场景：

| 场景 | 目标资源 | 升级方式 | 说明 |
|---|---|---|---|
| 预热池 | SandboxSet | 滚动升级 | 修改 SandboxSet 中的 `spec.template`，触发空闲沙箱的滚动升级 |
| 已认领沙箱 | SandboxUpdateOps | 批量升级 | 创建一个 SandboxUpdateOps 资源，对已被认领并正在运行的沙箱进行批量升级 |

## 前置条件

- 已安装并正在运行 OpenKruise Agents 控制器。
- 集群中已注册 CRD（`Sandbox`、`SandboxSet`、`SandboxUpdateOps`）。
- 对于带有生命周期钩子的已认领沙箱升级，必须启用 `agent-runtime` Sidecar（用于执行升级前/升级后脚本），如果需要持久化存储挂载，则还需启用 `csi`。

## 升级预热池沙箱（SandboxSet）

预热池中的空闲沙箱通过修改 SandboxSet 模板进行升级，模板变更会触发池内沙箱的滚动升级。需要注意的是，控制器会持续将预热池的状态写回 SandboxSet 对象，因此修改副本数必须通过 `scale` 子资源进行，模板变更也必须以 patch 的方式提交，而不是整体更新。

完整的操作说明（包括如何使用 `scale` 子资源和以 patch 方式更新），请参考 [预热池管理](./warmpool-management.md) 中的 [升级预热池沙箱](./warmpool-management.md#升级预热池沙箱)。

## 升级已认领沙箱（SandboxUpdateOps）

### 工作原理

已认领沙箱是已分配给用户并运行了工作负载的沙箱。要升级它们，你需要创建一个 **SandboxUpdateOps** 资源，它会：

1. 通过标签选择器选择目标沙箱。
2. 对每个沙箱的模板应用 Strategic Merge Patch。
3. 可选地设置生命周期钩子（升级前/升级后），用于数据备份和恢复。
4. 默认情况下，沙箱控制器会以 `Recreate` 模式对每个沙箱执行重建升级——执行三阶段生命周期：

```
PreUpgrade（备份） → UpgradePod（删除旧 Pod + 创建新 Pod） → PostUpgrade（恢复）
```

### 重要约束

- **服务中断**：Recreate 升级会删除旧 Pod 并创建新 Pod。沙箱在升级过程中将不可用。
- **内存与 IP 丢失**：在重建过程中内存状态和 IP 地址会丢失（新 Pod 会获得新 IP）。
- **每个命名空间只允许一个活跃的 SandboxUpdateOps**：在同一命名空间内，同一时间只能有一个 SandboxUpdateOps 在主动升级沙箱。
- **生命周期钩子需要 agent-runtime**：升级前/升级后脚本通过 `agent-runtime` Sidecar 执行。请确保目标沙箱配置了 `runtimes: [{name: "agent-runtime"}]`。
- **持久化存储需要 CSI**：如果沙箱需要在升级过程中保留文件系统数据，必须配置 `runtimes: [{name: "csi"}]` 来挂载外部存储。

### 配置

#### 基础示例（仅更新镜像）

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
    # 同时进行升级的沙箱最大数量。
    # 可以是绝对值或百分比。
    maxUnavailable: 2
  patch:
    spec:
      containers:
        - name: sandbox
          image: my-registry/sandbox-image:v2
```

#### 带生命周期钩子的完整示例

使用生命周期钩子，可以在升级前备份工作区数据，并在新 Pod 运行后恢复数据：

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
            # 在 Pod 销毁之前，将工作区数据备份到外部存储
            tar czf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace .
            echo "Backup completed"
      timeoutSeconds: 120
    postUpgrade:
      exec:
        command:
          - /bin/bash
          - -c
          - |
            # 在新 Pod 就绪之后，从外部存储恢复工作区数据
            if [ -f /mnt/shared/backup-$(hostname).tar.gz ]; then
              tar xzf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace
              rm -f /mnt/shared/backup-$(hostname).tar.gz
              echo "Restore completed"
            fi
      timeoutSeconds: 120
```

**关于生命周期钩子的说明：**
- `preUpgrade`：在旧 Pod 被删除 **之前** 执行。可用于保存状态（例如将文件备份到外部/共享存储）。
- `postUpgrade`：在新 Pod 运行并就绪 **之后** 执行。可用于恢复状态。
- `timeoutSeconds`：等待钩子完成的最长时间（秒）。默认为 60 秒。
- `exec.command` 通过 agent-runtime（envd）接口在沙箱内部执行。

### Patch 能力

`spec.patch` 字段会以
[Strategic Merge Patch](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/update-api-object-kubectl-patch/)
的方式应用到每个被选中的沙箱。它支持以下操作：

- **更新（Update）**：修改已有字段，例如容器镜像或环境变量。
- **新增（Add）**：引入新字段，例如新增一个 volume 或 volume mount。
- **删除（Delete）**：通过使用 `$patch: delete` 及其 merge key 标记某个列表项（如 volume 或 mount）来将其删除。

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
          image: my-registry/sandbox-image:v2   # 更新
          env:
            - name: LOG_LEVEL                    # 新增
              value: debug
      volumes:
        - name: legacy-cache                     # 删除
          $patch: delete
```

### 升级模式

:::info 版本
`CheckpointRestore` 模式自 **v0.6.0** 起可用，`InstallerUpdate` 模式自 **v0.7.0** 起可用。
:::

`spec.updateStrategy.type` 用于选择每个沙箱的升级方式：

| 模式 | 是否重建 Pod？ | 保留的内容 | 是否支持修改镜像 | 适用场景 |
|---|---|---|---|---|
| `Recreate`（默认） | 是——删除旧 Pod 并创建新 Pod | 不保留任何内容：rootfs、内存和 IP 都会丢失 | 支持 | 需要更新业务容器镜像；通过生命周期钩子备份和恢复数据。 |
| `CheckpointRestore` | 是——删除旧 Pod 并从 checkpoint 创建新 Pod | 镜像未变化的容器的 rootfs | **不支持** | 更新 Sidecar 或非镜像字段，同时需要保留文件系统状态。 |
| `InstallerUpdate` | **否**——向正在运行的 Pod 注入一个临时 installer 容器 | Pod、IP 地址、可写层和运行中的进程；目标容器不会重启 | **不支持** | 在运行业务不中断的情况下替换沙箱内的文件（例如升级 agent harness）。 |

<Tabs>
<TabItem value="Recreate" label="Recreate（默认）">

删除旧 Pod 并创建新 Pod。升级期间沙箱不可用，且会获得新的 IP；rootfs、内存和 IP 都会丢失。支持修改容器镜像。如有需要，可通过生命周期钩子（`preUpgrade` / `postUpgrade`）备份和恢复数据。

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

在升级前对 rootfs 做一次 checkpoint，删除旧 Pod 后在新 Pod 上恢复 rootfs，从而保留镜像未变化的容器的文件系统状态。Pod 仍会被重建，因此沙箱在升级期间暂时不可用并会获得新的 IP。**不能**修改业务容器镜像，仅支持更新 Sidecar 版本（通过 annotation）或非镜像字段（env、resources、volumes）。

:::warning
在 `CheckpointRestore` 模式下修改业务容器镜像会导致 rootfs 丢失。请仅在更新 Sidecar 或非镜像字段时使用 `CheckpointRestore`；当必须修改业务镜像时，请使用 `Recreate`。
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
        # 修改此值以触发 Sidecar 版本更新
        agents.kruise.io/upgrade-sidecar: "20260714"
```

</TabItem>
<TabItem value="InstallerUpdate" label="InstallerUpdate">

让 Pod 及其容器原地保持运行。控制器注入的临时容器会加入目标容器的 PID 命名空间，并通过 `/proc/1/root` 将新文件写入目标容器文件系统。可写层、已安装的软件包、缓存和进程内存都会保留，目标容器不会重启。**不能**修改容器镜像，更新负载由 installer 镜像承载。

安装结果写入容器的可写层，因此容器重启、Pod 被重建、使用 `Stop` 策略暂停删除 Pod 或沙箱被回收时都会丢失。如果需要结果在 Pod 生命周期之外继续存在，可以使用 `Commit` 将结果提交为镜像，或安装到持久化存储卷。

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
      # installer 镜像同时包含更新负载和用于安装的工具
      image: registry.example.com/harness-installer:1.4.0
```

使用 `InstallerUpdate` 时必须设置 `updateStrategy.installer`，并且通常省略 `spec.patch`，因为更新内容来自 installer 镜像而不是模板 patch。完整的操作流程和 installer 契约请参考下方的 [InstallerUpdate 详细示例](#installerupdate-详细示例)。

#### InstallerUpdate 详细示例

这个示例将运行中的沙箱里已安装的 agent harness 从 `1.3.0` 升级到 `1.4.0`，不重建 Pod、不修改容器镜像，也不重启沙箱容器。控制器按照 `PreUpgrade → Installing → PostUpgrade → Succeeded` 驱动升级，跳过 `Checkpointing` 和 `UpgradePod`。设计背景和完整 installer 契约请参考 [SandboxUpdateOps InstallerUpdate Strategy 提案](https://github.com/openkruise/agents/blob/master/docs/proposals/20261023-sandboxupdateops-installer-update.md)。

##### 升级流程

1. `SandboxUpdateOps` 按标签选择已认领的沙箱，并将每个沙箱的 `spec.upgradePolicy` 设置为 `InstallerUpdate`，patch version 等于该 ops 的 UID。`spec.template` 不会被修改。
2. 沙箱控制器执行可选的 `preUpgrade` 钩子。
3. 控制器向运行中的 Pod 注入名为 `installer-<hash>` 的临时容器。该容器会加入目标容器的 PID 命名空间，因此目标容器的根文件系统可以通过 `/proc/1/root` 访问。
4. installer 通过 `/proc/1/root`（以 `SANDBOX_INSTALLER_TARGET_ROOT` 导出）将新文件写入目标容器文件系统。Pod 不会被重建，目标容器也不会重启。
5. installer 以退出码 `0` 结束后，沙箱记录 `status.completedPatchVersion`，然后在目标容器内执行可选的 `postUpgrade` 钩子，用于重启 harness 并校验新版本。

##### 完整示例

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
      # 包含 1.4.0 更新负载以及安装所需的工具
      image: registry.example.com/harness-installer:1.4.0
      command:
        - /bin/bash
        - -ec
        - |
          # 如果运行时未启用命名空间定位，则以 125 退出。
          [ /proc/1/root -ef / ] && { echo "namespace targeting unavailable" >&2; exit 125; }

          # 运行 installer 镜像自带的工具，并将其输出重定向到目标容器文件系统。
          /opt/installer/install-harness \
            --version 1.4.0 \
            --prefix "$SANDBOX_INSTALLER_TARGET_ROOT/opt/harness"

          # 如果安装结果中写入了绝对的 /proc/1/root 路径，则以 126 退出。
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

##### Installer 契约与字段说明

控制器会向 installer 容器注入以下环境变量。用户提供的 `installer.env` 不能使用保留的 `SANDBOX_INSTALLER_` 前缀。

| 变量 | 值 |
|---|---|
| `SANDBOX_INSTALLER_TARGET_ROOT` | `/proc/1/root`，即目标容器的根文件系统 |
| `SANDBOX_INSTALLER_TARGET_CONTAINER` | 解析后的目标容器名称 |
| `SANDBOX_INSTALLER_PATCH_VERSION` | 本次操作的 patch version（即 `SandboxUpdateOps` UID） |
| `SANDBOX_NAME`、`SANDBOX_NAMESPACE`、`SANDBOX_UID` | 沙箱的身份信息 |

关键字段：

| 字段 | 说明 |
|---|---|
| `updateStrategy.installer.image` | 必填。包含更新负载和工具的 installer 镜像，其标签就是本次安装内容的记录。 |
| `updateStrategy.installer.command` | 可选的 argv 形式入口命令；省略时使用镜像的 `ENTRYPOINT`/`CMD`。命令应当幂等，以便后续操作可以在之前的结果之上再次安装。 |
| `updateStrategy.installer.targetContainerName` | 可选的目标容器；默认为沙箱 Pod 模板中的第一个容器。 |
| `updateStrategy.installer.env` | 可选的环境变量，追加到控制器注入的变量之后。 |
| `updateStrategy.installer.securityContext` | 可选，且为完整覆盖而非合并。未设置时，控制器会添加 `SYS_PTRACE`，并在目标容器设置了 `runAsUser` 时继承该值。不允许 `privileged: true`。 |
| `updateStrategy.installer.imagePullPolicy` | 可选；默认为 `IfNotPresent`。私有镜像仓库沿用 Pod 已有的 `imagePullSecrets`。 |
| `updateStrategy.installer.timeoutSeconds` | 可选；默认为 `600`。从沙箱进入 `Installing` 开始计时，包含镜像拉取时间。 |
| `lifecycle.preUpgrade` / `lifecycle.postUpgrade` | 可选钩子，分别在安装前和 installer 成功退出后通过 `agent-runtime` 在沙箱内执行。`postUpgrade` 适合用来重启 harness 并校验新版本。 |
| `stateFilter.states` | 可选；默认为 `[Running]`。加入 `Paused` 可升级已暂停沙箱：控制器会唤醒沙箱、执行安装，然后再将其暂停。 |

保留的 installer 退出码：

| 退出码 | 含义 |
|---|---|
| `0` | 安装成功，进入 `PostUpgrade`。 |
| `125` | 容器运行时不支持命名空间定位。 |
| `126` | 安装结果包含绝对的 `/proc/1/root` 路径，在目标容器内无法正常工作。 |
| 其他非零值 | installer 失败；错误信息会写入 `Upgrading` condition。 |

##### 要求与限制

- **容器运行时支持**：运行时必须实现 CRI 命名空间定位（`targetContainerName`）。如果运行时不支持，`/proc/1/root` 可能仍然指向 installer 自己的根文件系统，因此示例中的 `-ef` 检查非常重要。
- **PID 1 不能是 harness**：如果 harness 是目标容器的 PID 1，停止它会终止容器，kubelet 会创建新的可写层，导致安装的文件丢失。请让 init 或 supervisor 作为 PID 1、harness 作为其子进程，并在 `postUpgrade` 中只重启 harness。
- **不能共享 PID 命名空间**：设置了 `shareProcessNamespace: true` 或 `hostPID: true` 的沙箱会在 `Installing` 阶段失败，因为此时 `/proc/1/root` 不指向目标容器。控制器会在注入前检查这些字段。
- **不能直接执行目标容器中的二进制**：临时容器与目标容器共享 PID 和 IPC 命名空间，但不共享 mount 命名空间。通过 `/proc/1/root` 写入的文件会落到目标容器中，但从 `/proc/1/root/...` 执行二进制时会加载 installer 镜像的加载器和动态库。请只运行 installer 镜像自带的工具，并将输出重定向到 `$SANDBOX_INSTALLER_TARGET_ROOT`，然后在 `postUpgrade` 中校验结果。如果确实需要在目标容器的 mount 命名空间中运行二进制，可以在 installer 命令中显式使用 `nsenter`，例如 `nsenter -t 1 -m -p -i -n -- sh -c 'cd / && /opt/harness/bin/restart-harness'`。这需要你在 `installer.securityContext.capabilities.add` 中除 `SYS_PTRACE` 外自行授予 `CAP_SYS_ADMIN`，且失败会以 `InstallingFailed` 上报且不会重试；仍然建议保留校验版本的 `postUpgrade` 钩子。
- **不能修改镜像**：`spec.patch` 不能修改任何容器或 init 容器的镜像，`spec.template` 保持不变。通常应省略 `spec.patch`。
- **每次操作只有一次尝试**：非零退出、超时或 `postUpgrade` 失败对该 patch version 都是终态，并会让整个批次 fail-stop。临时容器无法被删除、重启或停止；失控的 installer 会一直运行到 Pod 被删除。恢复方式是创建一个新的 `SandboxUpdateOps`（它会携带新的 patch version 并注入新的容器）。如果安装成功但 `postUpgrade` 失败，可以新建一个仅包含 `postUpgrade` 钩子的操作对象，避免重复执行安装步骤。
- **持久性**：安装的文件位于容器的可写层中。只要 Pod 保持运行就会一直存在，但容器重启、Pod 被删除或驱逐、使用 `Stop` 策略暂停删除 Pod 或沙箱被回收时都会丢失。如果结果需要在 Pod 生命周期之外存在，请使用 `Commit` 将可写层提交为镜像，或安装到通过 PVC 挂载的持久化存储。
- **依赖项**：`postUpgrade` 和 `preUpgrade` 钩子需要配置 `runtimes: [{name: "agent-runtime"}]`。每次操作都会向 Pod 的 `ephemeralContainers` 追加一个永久条目；每个操作最多追加一个。

</TabItem>
</Tabs>

### 升级已暂停的沙箱

:::info 版本
升级已暂停沙箱自 **v0.6.0** 起可用。
:::

默认情况下，SandboxUpdateOps 只会升级处于 `Running` 状态的沙箱。若要将已暂停的沙箱纳入升级范围，请在
`spec.stateFilter.states` 中加入 `Paused`。控制器会唤醒每个已暂停的沙箱、对其进行升级，然后在该沙箱的
`spec.paused` 仍为 `true` 时重新将其暂停。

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

### 应用升级

```bash
kubectl apply -f sandboxupdateops.yaml
```

### 监控进度

查看 SandboxUpdateOps 状态：

```bash
kubectl get sandboxupdateops upgrade-my-sandboxes
```

输出示例：

```
NAME                    PHASE      TOTAL   UPDATED   UPDATING   FAILED   AGE
upgrade-my-sandboxes    Updating   10      3         2          0        5m
```

| 字段 | 说明 |
|---|---|
| `PHASE` | 当前阶段：`Pending`、`Updating`、`Completed` 或 `Failed` |
| `TOTAL` | 选中需要升级的沙箱总数 |
| `UPDATED` | 已成功升级的沙箱数量 |
| `UPDATING` | 当前正在升级的沙箱数量 |
| `FAILED` | 升级失败的沙箱数量 |

在升级过程中查看单个沙箱的状态：

```bash
kubectl get sandbox -l agents.kruise.io/sandbox-template=my-sandbox-pool
```

正在升级的沙箱会显示阶段为 `Upgrading`，升级完成后会回到 `Running` 状态。

### 沙箱升级状态详情

查看特定沙箱的 conditions 来了解升级进度：

```bash
kubectl get sandbox <sandbox-name> -o yaml
```

`Upgrading` condition 标识当前所处的阶段：

| Condition Reason | 说明 |
|---|---|
| `PreUpgrade` | 正在执行升级前生命周期钩子 |
| `PreUpgradeFailed` | 升级前钩子执行失败 |
| `Installing` | 正在等待注入的 installer 容器完成（InstallerUpdate） |
| `InstallingFailed` | installer 容器失败、以 125/126 退出或超过 `timeoutSeconds`（InstallerUpdate） |
| `UpgradePod` | 正在删除旧 Pod 并创建新 Pod |
| `UpgradePodFailed` | 新 Pod 启动失败（如镜像拉取错误、容器崩溃） |
| `PostUpgrade` | 正在执行升级后生命周期钩子 |
| `PostUpgradeFailed` | 升级后钩子执行失败 |
| `Succeeded` | 升级成功完成 |

升级过程中的 condition 示例：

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

## 升级生命周期流程

下图展示了单个沙箱的三阶段 Recreate 升级生命周期：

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

## 故障排查

### 诊断升级失败

查看沙箱 conditions 获取详细的错误信息：

```bash
kubectl get sandbox <sandbox-name> -o jsonpath='{.status.conditions}' | jq .
```

### 升级前钩子执行失败

**现象**：沙箱卡在 `Upgrading` 阶段，condition reason 为 `PreUpgradeFailed`。

**解决方法**：
1. 在 `Upgrading` condition 的 message 中查看脚本失败的详细信息。
2. 修复升级前脚本。
3. 删除失败的 SandboxUpdateOps，新建一个进行重试。

如果不需要备份，可以从 SandboxUpdateOps spec 中移除 `lifecycle` 部分。

### UpgradePod 失败

**现象**：沙箱卡在 `Upgrading` 阶段，condition reason 为 `UpgradePodFailed`。

**常见原因**：
- 镜像拉取错误（镜像名错误或镜像仓库认证问题）。
- 容器反复崩溃（应用启动失败）。
- 节点资源不足。

**解决方法**：
1. 在 condition message 中查看容器错误详情。
2. 修复底层问题（镜像、资源等）。
3. 删除失败的 SandboxUpdateOps，新建一个。如果配置了 `postUpgrade` 钩子，可以新建一个仅包含 `postUpgrade` 钩子（不含 `preUpgrade` 和 `patch`）的 SandboxUpdateOps 来完成恢复。

### 升级后钩子执行失败

**现象**：沙箱卡在 `Upgrading` 阶段，condition reason 为 `PostUpgradeFailed`。

**解决方法**：
1. 查看错误信息以获取脚本失败详情。
2. 修复升级后脚本。
3. 删除失败的 SandboxUpdateOps，新建一个仅包含 `postUpgrade` 生命周期（不含 `preUpgrade` 或 `patch`）的 SandboxUpdateOps 来重试恢复步骤。

### 回滚

有两种可用的回滚方式：

- **推荐（当存在 checkpoint 时）**：如果在升级前已经创建了 `Checkpoint`（例如在 `CheckpointRestore` 模式下），可以从该
  Checkpoint 克隆沙箱以恢复到之前的状态。参见
  [快照管理](./checkpoint.md#从-checkpoint-创建沙箱)。
- **使用原配置重建**：新建一个 SandboxUpdateOps，让其 `patch` 回退到原始的镜像/配置。

:::tip
对于在 Pod 已经重建**之后**执行的任何重试（例如从 `UpgradePodFailed` 或 `PostUpgradeFailed` 状态恢复），请移除
`preUpgrade` 钩子，以免再次执行备份步骤。如果仍需要恢复数据，则只保留 `postUpgrade` 钩子。
:::

通过使用原配置重建来回滚：

1. 删除当前的 SandboxUpdateOps：
   ```bash
   kubectl delete sandboxupdateops <name>
   ```

2. 创建一个新的 SandboxUpdateOps，将 patch 改回原配置（设置原镜像/配置）：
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
             image: my-registry/sandbox-image:v1  # 回退到之前的版本
     lifecycle:
       postUpgrade:
         exec:
           command:
             - /bin/bash
             - -c
             - |
               # 如有需要，恢复数据
               if [ -f /mnt/shared/backup-$(hostname).tar.gz ]; then
                 tar xzf /mnt/shared/backup-$(hostname).tar.gz -C /home/user/workspace
               fi
         timeoutSeconds: 120
   ```

## 暂停升级操作

你可以暂停一个正在进行的 SandboxUpdateOps，以阻止它继续升级更多的沙箱：

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SandboxUpdateOps
metadata:
  name: upgrade-my-sandboxes
  namespace: default
spec:
  paused: true
```

这会阻止新的沙箱被纳入升级，但不会影响已经处于升级中的沙箱。
