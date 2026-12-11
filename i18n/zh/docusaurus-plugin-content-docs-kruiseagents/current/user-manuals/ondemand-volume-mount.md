import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# 按需挂载存储卷

本文介绍如何在申请沙箱时动态挂载已有的 Persistent Volume（PV）。这适用于在多个沙箱之间共享存储，或在不为 `SandboxSet` 模板定义存储的情况下挂载已有数据卷。

## 概述

按需卷挂载允许你在申请沙箱时声明一个或多个 PV 挂载，而不是通过 `volumeClaimTemplates` 为每个沙箱单独申请 PVC。挂载操作由注入到沙箱 Pod 中的 `agent-runtime` 和 CSI Sidecar 完成。

主要特点：

- 申请沙箱前，通过 Kubernetes 或 E2B 卷 API 准备好 PV。
- 当 CSI 驱动和访问模式支持所需的共享方式时，同一个 PV 可以挂载到多个沙箱中（例如跨节点共享使用 `ReadWriteMany`）。
- 可以通过 Kubernetes `SandboxClaim` API、标准 E2B `volumeMounts` 或 Kruise CSI metadata 扩展请求挂载。
- 在 E2B API 中，卷的 `name` 是 PVC 名称，`volumeID` 是已绑定 PV 的名称，两者不能互换。

## 前提条件

1. 提供沙箱的 `SandboxSet` 必须启用 `csi` 和 `agent-runtime` 运行时。运行时注入的详细说明请参考 [Runtime Injection](./runtime-injection.md)。
2. 集群中必须已存在一个或多个 PV，并且沙箱所在节点可以访问这些 PV。
3. 如果你的 CSI 驱动需要凭证，请提前创建对应的 Secret 并在 PV 中引用。
4. 使用 `/volumes` 接口时，需要部署包含 [E2B 卷 API 支持](https://github.com/openkruise/agents/pull/1305)的 `sandbox-manager` 版本，并启用 `--e2b-enable-volume-api`（默认为 `false`），否则这些接口返回 `404`。此开关不影响挂载接口。
5. E2B 示例需要按照 [E2B SDK 集成](./e2b-client.md)配置 `E2B_API_URL`、`E2B_SANDBOX_URL` 和 `E2B_API_KEY`。`E2B_API_URL` 必须是控制面基础 URL。请使用提供 `Volume` 并支持 `Sandbox.create(volume_mounts=...)` 的 Python `e2b` SDK 版本；SDK 会从环境变量读取这些连接配置。Kubernetes 示例使用 `default`；E2B 卷操作使用 API key 所属团队的命名空间（管理员团队 key 使用管理器的系统命名空间）。与 E2B 共享卷时，请将 Kubernetes 示例调整为对应命名空间。

## 在 SandboxSet 中开启挂载能力

在 `SandboxSet` 的 `spec.runtimes` 中添加 `csi` 和 `agent-runtime`。框架会自动为从该模板创建的每个沙箱注入所需的 CSI Sidecar 和 `agent-runtime`。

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

## 准备 PersistentVolume

### 准备 StorageClass

通过 PVC 或 E2B 卷 API 动态制备存储，需要由已安装 CSI 驱动支持的 StorageClass。手动制备静态 PV 不需要 StorageClass。以下仅为模板：请将 `provisioner` 和 `parameters` 替换为你的存储提供商配置，并确保注入的 CSI Sidecar 支持同一个驱动。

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

Kruise Agents 使用这些自定义标注，为 E2B 卷创建提供默认参数：

| 标注 | 含义 |
| --- | --- |
| `e2b.agents.kruise.io/default-storage-class` | 设为 `"true"`，在请求未指定 StorageClass 时选择此类。如果多个类带有此标注，选择创建时间最新的类。 |
| `e2b.agents.kruise.io/default-volume-size` | 请求未指定卷大小时的默认 PVC 容量。使用正数 Kubernetes quantity，例如 `10Gi`。 |
| `e2b.agents.kruise.io/default-volume-access-mode` | 请求未指定访问模式时的默认 PVC 访问模式：`ReadWriteOnce`、`ReadOnlyMany`、`ReadWriteMany` 或 `ReadWriteOncePod`。 |

这些标注不会修改 `subPath` 或 `readOnly` 等 CSI 挂载选项，Kubernetes 也不会将其应用到直接创建的 PVC。E2B 默认类标注与 Kubernetes 的 `storageclass.kubernetes.io/is-default-class` 不同。请使用 `volumeBindingMode: Immediate`：E2B API 会在返回卷前等待 PVC 绑定，但不会创建消费卷的 Pod，因此会拒绝 `WaitForFirstConsumer`。

### 创建卷

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

使用静态存储时，创建 PV 和显式引用它的 PVC。示例使用通用 CSI 驱动；请将 `driver`、`volumeHandle` 和 `volumeAttributes` 替换为你的存储提供商实际要求的值。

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

也可以通过准备好的 StorageClass，由 CSI 驱动动态制备 PV：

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

选择其中一种方式，应用其清单，然后等待 PVC 进入 `Bound` 状态：

```bash
kubectl get pvc shared-volume -n default -w
kubectl get pvc shared-volume -n default -o jsonpath='{.spec.volumeName}'
```

将返回的 PV 名称用于 `SandboxClaim.spec.dynamicVolumesMount[].pvName` 或 CSI metadata 扩展。E2B 查询和连接还要求调用方的命名空间内存在已绑定 PVC；独立 PV 仅适用于直接指定 PV 名称的挂载。通过 Kubernetes 直接创建的 PVC 通常没有所有者，应在 metadata 中使用其 PV 名称，而不是使用只解析调用方自有卷的标准 E2B 挂载。如 CSI 驱动需要凭证，请按照存储提供商说明配置 PV 的 Secret 引用。

</TabItem>
<TabItem value="e2b" label="E2B API">

使用 `Volume.create` 创建卷，它调用标准 `POST /volumes` 接口。名称将成为调用方命名空间内的 PVC 名称：

```python
from e2b import Volume

volume = Volume.create("shared-volume", request_timeout=90)
print(volume.name)
print(volume.volume_id)
```

使用上文带有标注的 StorageClass 时，这会通过 `shared-storage` 创建容量为 `10Gi`、访问模式为 `ReadWriteMany` 的 PVC。管理器等待它绑定到 PV 后，SDK 返回 `Volume` 实例：

| SDK 属性 | 含义 |
| --- | --- |
| `volume.name` | PVC 名称（`shared-volume`），用作 `Sandbox.create(volume_mounts=...)` 中的值 |
| `volume.volume_id` | 已绑定的 PV 名称（REST 响应中的 `volumeID`），用于 metadata 扩展的 `pvName` 和卷查询、连接、销毁调用 |
| `volume.token` | 保留字段，始终为空字符串，不是认证令牌 |

StorageClass 标注提供 Kruise 专有的默认参数，不改变标准请求体。显式传入的请求头会覆盖这些默认值：

| 请求头 | 用途 | 省略时的行为 |
| --- | --- | --- |
| `x-e2b-kruise-volume-storage-class` | StorageClass 名称 | 使用带有 Kruise 默认类标注的类 |
| `x-e2b-kruise-volume-size` | 正数 Kubernetes 存储 quantity | 使用所选类的默认大小标注 |
| `x-e2b-kruise-volume-access-mode` | PVC 访问模式 | 使用所选类的默认访问模式标注 |
| `x-e2b-kruise-volume-wait-success-seconds` | 整数绑定超时时间，单位为秒 | `60`；非正数也使用 `60` |

通过 SDK 的 `api_headers` 参数传入 Kruise 自定义请求头。例如，显式指定参数创建另一个卷：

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

`request_timeout` 是 SDK 的 HTTP 超时时间，单位为秒。请将其设为大于服务端绑定超时时间，以便 SDK 能收到结果。

卷大小和访问模式没有内置默认值：缺少必要参数且没有有效标注时返回 `400`。名称必须是有效的 DNS-1123 label。同一所有者重复创建已有名称时，会返回其已绑定的卷，不会扩容或重新配置；与其他所有者的名称冲突时返回 `403`。绑定超时返回 `500`，PVC 会保留，便于检查或重试。

</TabItem>
</Tabs>

## 申请时挂载卷

使用上文准备的 PV。对于动态制备的存储，将 `shared-pv` 替换为 PVC 实际的 `spec.volumeName`。如果 `/data1` 或 `/data2` 已存在，它必须为空。使用子路径示例前，还需要确保卷上已有 `sub/dir` 目录。

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

### 通过 SandboxClaim 挂载

在 `SandboxClaim` 中声明 `dynamicVolumesMount`。此接口直接使用 PV 名称，不需要 E2B 卷 API：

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

| 字段 | 说明 | 是否必填 |
| --- | --- | --- |
| `pvName` | 已存在 PV 的名称 | 是 |
| `mountPath` | 容器内挂载目标路径 | 是 |
| `subPath` | 持久卷内的子目录 | 否 |
| `readOnly` | 是否以只读方式挂载，默认为 `false` | 否 |

</TabItem>
<TabItem value="e2b" label="E2B API">

### 标准 E2B 卷挂载

向 `Sandbox.create(volume_mounts=...)` 传入路径到卷名称的字典。每个值都是卷的 **PVC 名称**，例如 `shared-volume`，而不是 `volumeID` 或 PV 名称：

```python
from e2b import Sandbox

sbx = Sandbox.create(
    template="shared-storage-template",
    timeout=300,
    volume_mounts={"/data1": "shared-volume"},
)
```

SDK 将此字典序列化为含有 `name` 和 `path` 的 `volumeMounts` 条目；下方 CSI metadata 扩展则使用 `mountPath`。管理器通过调用方命名空间内、属于调用方的已绑定 PVC 解析名称，挂载对应的 PV。需要查找时，不存在、未绑定或属于其他调用方的名称会返回 `400`。只要自有 PVC 已存在，标准挂载就不受 `--e2b-enable-volume-api` 开关影响。

请使用创建 `shared-volume` 时的同一个 API key。挂载通过 Kubernetes 创建的无所有者卷时，应改用直接指定 PV 的 metadata 扩展。

### Kruise CSI Metadata 扩展

使用 `e2b.agents.kruise.io/csi-volume-config` 直接指定 PV 名称及 CSI 专有选项。metadata 的值是**包含数组的 JSON 编码字符串**，而不是内嵌 JSON 数组：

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

| 字段 | 类型 | 说明 | 是否必填 |
| --- | --- | --- | --- |
| `pvName` | String | 已存在 PV 的名称，也就是 E2B 返回的 `volumeID` | 仅使用 metadata 挂载时必填；同一路径上有标准挂载提供 PV 时可省略 |
| `mountPath` | String | 容器内挂载目标路径 | 是 |
| `subPath` | String | 持久卷内的子目录 | 否 |
| `readOnly` | Boolean | 是否以只读方式挂载，默认为 `false` | 否 |
| `attributes` | String map | 存储提供商专有的卷属性；`path`、`authType` 和 `csi.storage.k8s.io/*` 为保留键 | 否 |

不要将凭证放入 `attributes`：这些值会持久化到沙箱标注中。请改用 CSI 驱动的 Secret 引用。

此扩展不需要 `/volumes` 接口，直接查找 PV 时也不要求存在已绑定 PVC，但仍需满足 CSI 驱动的访问和凭证要求。

### 结合标准挂载与 Metadata

使用标准 E2B 卷名称进行查找，再在同一个 `mountPath` 上补充 CSI 选项。这里 `/data1` 的 metadata 条目省略 `pvName`，继承从 `shared-volume` 解析出的 PV；`/data2` 的条目则独立挂载直接指定的 PV：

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

合并以 `mountPath` 为键，而不是以卷名称为键：

- 路径不同时，两条挂载都保留。
- 路径相同时，metadata 条目替换标准挂载，采用它的 `subPath` 和 `readOnly`。显式指定 `pvName` 时，会直接使用该 PV，跳过对被覆盖标准名称的查找。
- metadata 省略 `pvName` 时，仅从同一路径的标准挂载继承已解析出的 PV。存在标准挂载时，如果 metadata 条目既没有 `pvName`，又没有匹配的标准路径，请求返回 `400`；仅使用 metadata 挂载时必须提供 `pvName`。

</TabItem>
</Tabs>

## 验证挂载结果

当 `SandboxClaim` 进入 `Completed` 阶段后，列出该声明分配出的沙箱：

```bash
kubectl get sandbox -n default -l agents.kruise.io/claim-name=shared-storage-claim
```

预期输出：

```text
NAME                          STATUS    AGE
shared-storage-template-xxx   Running   22h
```

在沙箱 Pod 内执行命令验证挂载：

```bash
kubectl exec -it <POD_NAME> -- df -h /data1
```

你应该能在请求的路径下看到已挂载的卷。

## 注意事项

- 按需卷挂载依赖 `agent-runtime` 和 CSI Sidecar，相比不带额外挂载的申请，会在一定程度上影响沙箱交付速度。
- 挂载路径必须为规范化的绝对路径，且不能与受保护的系统或可执行路径重叠。标准 E2B 挂载路径还必须唯一。已有的目标目录必须为空，但不要求目录预先存在。
- 如果指定了 `subPath`，子目录不会自动在存储后端创建。请在挂载前确保该目录已存在，或使用会自动创建缺失目录的存储驱动。

## 管理 PersistentVolume

<Tabs groupId="volume-api">
<TabItem value="k8s" label="Kubernetes API">

### 查看卷

查看命名空间内的 PVC 和集群级 PV：

```bash
kubectl get pvc -n default
kubectl get pvc shared-volume -n default -o yaml
kubectl get pv shared-pv -o yaml
```

通过 E2B 连接前，PVC 必须处于 `Bound` 状态，其 `spec.volumeName` 指向 PV。

### 连接已有卷

Kubernetes 没有单独的 E2B 式卷连接操作。可以在 `SandboxClaim.spec.dynamicVolumesMount` 中复用 PV 名称，或通过下方的 E2B API 连接。如果静态 PV 没有 PVC，使用 E2B 卷查询前需要先创建准备章节中的 PVC。

### 删除卷

删除 PVC 前，先停止所有使用该卷的沙箱：

```bash
kubectl delete pvc shared-volume -n default
```

如果 PV 的 `persistentVolumeReclaimPolicy` 为 `Retain`，PV 和后端数据会保留，需要管理员清理。确认不再需要数据后，删除保留的 PV 对象：

```bash
kubectl delete pv shared-pv
```

删除保留的 PV 对象不会删除后端存储，需要按照 CSI 提供商的说明单独清理。`Delete` 回收策略可能在删除 PVC 时移除后端数据。

</TabItem>
<TabItem value="e2b" label="E2B API">

### 查看卷

使用 `Volume.list()` 列举调用方自有且已绑定的卷（没有卷时为 `[]`），不支持分页。使用类方法 `Volume.get_info(volume_id)`，通过 PV 名称查询单个卷。请将 `shared-pv` 替换为创建卷时返回的 `volume.volume_id`：

```python
from e2b import Volume

for volume in Volume.list():
    print(volume.name, volume.volume_id)

info = Volume.get_info("shared-pv")
print(info.name, info.volume_id)
```

### 连接已有卷

使用 `Volume.connect(volume_id)`，传入 **PV 名称**，而不是 `Volume.create` 的参数或 `Sandbox.create(volume_mounts=...)` 中使用的 **PVC 名称**：

```python
from e2b import Volume

volume = Volume.connect("shared-pv")
print(volume.name, volume.volume_id)
```

SDK 通过 `GET /volumes/{volumeID}` 连接并返回 `Volume` 实例。这仅执行查找，不会创建 PVC、绑定未绑定的 PV、接管所有权、申请沙箱或挂载卷。对于调用方自有卷，标准 E2B 挂载使用 `volume.name`；对于无所有者卷，metadata 扩展的 `pvName` 使用 `volume.volume_id`。

Kruise 还提供 `POST /volumes/connect`，其 `name` 字段为 PV 名称。Python SDK 的 `Volume.connect` 不使用此扩展；两种接口都会通过调用方命名空间内已绑定的 PVC 解析卷。

只能解析调用方命名空间内已绑定的 PVC。PV 没有对应的已绑定 PVC 时返回 `404`；多个已绑定 PVC 指向同一个 PV 时会因存在歧义而被拒绝。其他调用方拥有的卷也返回 `404`。没有所有者的预先创建 PVC 可以被已认证调用方查看和连接，但不会被 E2B 列举，也不能通过 E2B 删除。所有权绑定 API key ID，而不只是团队成员身份。

### 删除卷

先停止所有使用该卷的沙箱，再调用 `Volume.destroy(volume_id)`，传入其 PV 名称：

```python
from e2b import Volume

accepted = Volume.destroy("shared-pv")
print(accepted)
```

DELETE 被接受（`204`）时，SDK 返回 `True`；API 返回 `404` 时返回 `False`，包括卷不存在、属于其他调用方或没有所有者的情况。删除要求所有者完全匹配，移除的是后端 PVC，而不是直接删除 PV。PV 的回收策略决定后端存储是保留还是删除；返回 `True` 不代表后端数据已经被移除。

</TabItem>
</Tabs>
