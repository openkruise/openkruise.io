# 网络模型
## 功能概述

如[OKG设计理念](../design-concept.md)中提到的，游戏服接入层网络是游戏开发者非常关注的问题。
非网关架构下，游戏开发者需要考虑如何暴露游戏服的外部IP端口，供玩家连接访问。
在不同场景下，往往需要不同的网络产品，而有时网络产品由云厂商提供。OKG 的 Cloud Provider & Network Plugin 源于此而诞生。
OKG 会集成不同云提供商的不同网络插件，用户可通过GameServerSet设置游戏服的网络参数，并在生成的GameServer中查看网络状态信息，极大降低了游戏服接入网络的复杂度。

## 网络插件附录

当前支持的网络插件：
- Kubernetes-HostPort
- Kubernetes-NodePort
- Kubernetes-Ingress
- AlibabaCloud-NATGW
- AlibabaCloud-SLB
- AlibabaCloud-NLB
- AlibabaCloud-EIP
- AlibabaCloud-SLB-SharedPort
- AlibabaCloud-NLB-SharedPort
- AlibabaCloud-Multi-NLBs
- AlibabaCloud-AutoNLBs
- AlibabaCloud-AutoNLBs-V2
- AlibabaCloud-AutoNLBs-V3
- Volcengine-CLB
- AmazonWebServices-NLB
- AmazonWebServices-GlobalAcceleratorCustomRouting
- TencentCloud-CLB
- JdCloud-NLB
- JdCloud-EIP
- HwCloud-Multi-ELBs
- HwCloud-ELB

---
### Kubernetes-HostPort
#### 插件名称

`Kubernetes-HostPort`

#### Cloud Provider

Kubernetes

#### 插件说明
- Kubernetes-HostPort利用宿主机网络，通过主机上的端口转发实现游戏服对外暴露服务。宿主机需要配置公网IP，有被公网访问的能力。

- 用户在配置文件中可自定义宿主机开放的端口段（默认为8000-9000），该网络插件可以帮助用户分配管理宿主机端口，尽量避免端口冲突。

- 该插件不支持网络隔离。

- Kubernetes-HostPort 依赖Kubernetes提供的hostPort模式。需要注意存在一些CNI插件不支持hostPort，如Terway等。

- 自 v1.1.0 起，HostPort 插件支持跨节点端口复用。相同端口号可以同时被不同节点上的多个 Pod 使用。插件采用“最少使用”分配策略，自动选择使用次数最少的端口，避免热点集中，提高大规模部署的容量。

#### 网络参数

ContainerPorts

- 含义：填写提供服务的容器名以及对应暴露的端口和协议
- 填写格式：containerName:port1/protocol1,port2/protocol2,...（协议需大写） 比如：`game-server:25565/TCP`。 port 支持填写 SameAsHost ，表示容器使用与宿主机相同端口 比如: `game-server:SameAsHost/UDP`. protocol 支持填写 TCPUDP，表示TCP与UDP使用同个端口
- 是否支持变更：不支持，在创建时即永久生效，随pod生命周期结束而结束

#### 插件配置

```
[kubernetes]
enable = true
[kubernetes.hostPort]
#填写宿主机可使用的空闲端口段，用于为pod分配宿主机转发端口
max_port = 9000
min_port = 8000 
```

#### 示例说明

OKG支持在原生Kubernetes集群使用HostPort游戏服网络，使用游戏服所在宿主机暴露外部IP及端口，转发至游戏服内部端口中。使用方式如下。

部署一个带有network的GameServerSet：

```
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-hostport
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: Kubernetes-HostPort
    networkConf:
    #网络配置以k-v键值对的形式传入，由网络插件指定。不同网络插件有着不同的网络配置
    - name: ContainerPorts
      #ContainerPorts对应的值格式如下{containerName}:{port1}/{protocol1},{port2}/{protocol2},...
      value: "gameserver:80"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

生成的GameServer中通过networkStatus字段查看游戏服网络信息：

```shell
  networkStatus:
    createTime: "2022-11-23T10:57:01Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 48.98.98.8
      ports:
      - name: gameserver-80
        port: 8211
        protocol: TCP
    internalAddresses:
    - ip: 172.16.0.8
      ports:
      - name: gameserver-80
        port: 80
        protocol: TCP
    lastTransitionTime: "2022-11-23T10:57:01Z"
    networkType: Kubernetes-HostPort
```

访问 48.98.98.8:8211 即可

---

### Kubernetes-NodePort
#### 插件名称

`Kubernetes-NodePort`

#### Cloud Provider

Kubernetes

#### 插件说明
- Kubernetes-NodePort 利用Kubernetes NodePort 类型Service 实现游戏服对外暴露服务。宿主机需要配置公网IP，有被公网访问的能力。

- 该插件依赖节点NodePort数量限制，默认开放端口为30000-32767。若希望开放更多端口，请更改APIServer service-node-port-range 参数。

- 该插件不支持网络隔离。


#### 网络参数

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：`{containerName_0},{containerName_1},...` 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

#### 插件配置

无

#### 示例说明

```
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-nodeport
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: Kubernetes-NodePort
    networkConf:
    #网络配置以k-v键值对的形式传入，由网络插件指定。不同网络插件有着不同的网络配置
    - name: PortProtocols
      value: "80"
    - name: Fixed
      value: "false"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

生成的GameServer中通过networkStatus字段查看游戏服网络信息：

```shell
  networkStatus:
    createTime: "2024-04-28T12:28:27Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 120.78.78.8
      ports:
      - name: "80"
        port: 31480
        protocol: TCP
    internalAddresses:
    - ip: 172.16.0.82
      ports:
      - name: "80"
        port: 80
        protocol: TCP
    lastTransitionTime: "2024-04-28T12:28:27Z"
    networkType: Kubernetes-NodePort
```

访问 120.78.78.8:31480 即可

---

### Kubernetes-Ingress

#### 插件名称

`Kubernetes-Ingress`

#### Cloud Provider

Kubernetes

#### 插件说明

- 针对页游等需要七层网络模型的游戏场景，OKG提供了Ingress网络模型。该插件将会自动地为每个游戏服设置对应的访问路径，该路径与游戏服ID相关，每个游戏服各不相同。
- 是否支持网络隔离：否

#### 网络参数

Path

- 含义：访问路径。每个游戏服依据ID拥有各自的访问路径。
- 填写格式：将{'<id>'}添加到原始路径(与HTTPIngressPath中Path一致)的任意位置，该插件将会生成游戏服ID对应的路径。例如，当设置路径为 /game{'<id>'}，游戏服0对应路径为/game0，游戏服1对应路径为/game1，以此类推。
- 是否支持变更：支持

PathType

- 含义：路径类型。与HTTPIngressPath的PathType字段一致。
- 填写格式：与HTTPIngressPath的PathType字段一致。
- 是否支持变更：支持

Port

- 含义：游戏服暴露的端口值。
- 填写格式：端口数字
- 是否支持变更：支持

IngressClassName

- 含义：指定IngressClass的名称。与IngressSpec的IngressClassName字段一致。
- 填写格式：与IngressSpec的IngressClassName字段一致。
- 是否支持变更：支持

Host

- 含义：域名。每个游戏服依据ID拥有各自的访问域名。
- 填写格式：将{'<id>'}添加域名的任意位置，该插件将会生成游戏服ID对应的域名。例如，当设置域名为 test.game{'<id>'}.cn-hangzhou.ali.com，游戏服0对应域名为test.game0.cn-hangzhou.ali.com，游戏服1对应域名为test.game1.cn-hangzhou.ali.com，以此类推。
- 是否支持变更：支持

TlsHosts

- 含义：包含TLS证书的host列表。含义与IngressTLS的Hosts字段类似。
- 填写格式：host1,host2,... 例如，xxx.xx1.com,xxx.xx2.com
- 是否支持变更：支持

TlsSecretName

- 含义：与IngressTLS的SecretName字段一致。
- 填写格式：与IngressTLS的SecretName字段一致。
- 是否支持变更：支持

Annotation

- 含义：作为ingress对象的annotation
- 格式：key: value（注意:后有空格），例如：nginx.ingress.kubernetes.io/rewrite-target: /$2
- 是否支持变更：支持

Fixed

- 含义：是否需要保持ingress，让其不随pod的删除而删除
- 取值：true / false
- 是否支持变更：支持

_补充说明_

- 支持填写多个annotation，在networkConf中填写多个Annotation以及对应值即可，不区分填写顺序。
- 支持填写多个路径。路径、路径类型、端口按照填写顺序一一对应。当路径数目大于路径类型数目（或端口数目）时，无法找到对应关系的路径按照率先填写的路径类型（或端口）匹配。

#### 插件配置

无

#### 示例说明

GameServerSet中network字段声明如下：

```yaml
  network:
    networkConf:
    - name: IngressClassName
      value: nginx
    - name: Port
      value: "80"
    - name: Path
      value: /game<id>(/|$)(.*)
    - name: Path
      value: /test-<id>
    - name: Host
      value: test.xxx.cn-hangzhou.ali.com
    - name: PathType
      value: ImplementationSpecific
    - name: TlsHosts
      value: xxx.xx1.com,xxx.xx2.com
    - name: Annotation
      value: 'nginx.ingress.kubernetes.io/rewrite-target: /$2'
    - name: Annotation
      value: 'nginx.ingress.kubernetes.io/random: xxx'
    networkType: Kubernetes-Ingress
```

则会生成gss replicas对应数目的service与ingress对象。0号游戏服生成的ingress字段如下所示：

```yaml
spec:
  ingressClassName: nginx
  rules:
  - host: test.xxx.cn-hangzhou.ali.com
    http:
      paths:
      - backend:
          service:
            name: ing-nginx-0
            port:
              number: 80
        path: /game0(/|$)(.*)
        pathType: ImplementationSpecific
      - backend:
          service:
            name: ing-nginx-0
            port:
              number: 80
        path: /test-0
        pathType: ImplementationSpecific
  tls:
  - hosts:
    - xxx.xx1.com
    - xxx.xx2.com
status:
  loadBalancer:
    ingress:
    - ip: 47.xx.xxx.xxx
```

其他序号的游戏服只有path字段与service name不同，生成的其他参数都相同。

对应的0号GameServer的networkStatus如下：

```yaml
  networkStatus:
    createTime: "2023-04-28T14:00:30Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 47.xx.xxx.xxx
      ports:
      - name: /game0(/|$)(.*)
        port: 80
        protocol: TCP
      - name: /test-0
        port: 80
        protocol: TCP
    internalAddresses:
    - ip: 10.xxx.x.xxx
      ports:
      - name: /game0(/|$)(.*)
        port: 80
        protocol: TCP
      - name: /test-0
        port: 80
        protocol: TCP
    lastTransitionTime: "2023-04-28T14:00:30Z"
    networkType: Kubernetes-Ingress
```

---
### AlibabaCloud-NATGW
#### 插件名称

`AlibabaCloud-NATGW`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- AlibabaCloud-NATGW 使用阿里云公网网关作为游戏服对外服务的承载实体，外网流量通过DNAT规则转发至对应的游戏服中。

- 是否支持网络隔离：否

#### 网络参数

Ports

- 含义：填写pod需要暴露的端口
- 填写格式：port1,port2,port3… 例如：80,8080,8888
- 是否支持变更：不支持

Protocol

- 含义：填写服务的网络协议
- 填写格式：例如：tcp，默认为tcp
- 是否支持变更：不支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：不支持

#### 插件配置

无

#### 示例说明

OKG支持阿里云下NAT网关模型，使用NATGW的外部IP与端口暴露服务，流量最终将转发至Pod之中。使用方式如下：

```shell
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-natgw
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: AlibabaCloud-NATGW
    networkConf:
    - name: Ports
      #暴露的端口，格式如下 {port1},{port2}...
      value: "80"
    - name: Protocol
      #使用的协议，默认为TCP
      value: "tcp"
#   - name: Fixed
#     是否固定映射关系，默认不固定，pod删除后会生成新的外部IP及端口
#     value: "true"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

生成的GameServer中通过networkStatus字段查看游戏服网络信息：

```shell
  networkStatus:
    createTime: "2022-11-23T11:21:34Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 47.97.227.137
      ports:
      - name: "80"
        port: "512"
        protocol: TCP
    internalAddresses:
    - ip: 172.16.0.189
      ports:
      - name: "80"
        port: "80"
        protocol: TCP
    lastTransitionTime: "2022-11-23T11:21:34Z"
    networkType: AlibabaCloud-NATGW
```

访问 47.97.227.137:512 即可

---
### AlibabaCloud-SLB
#### 插件名称

`AlibabaCloud-SLB`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- AlibabaCloud-SLB 使用阿里云经典四层负载均衡（SLB，又称CLB）作为对外服务的承载实体，在此模式下，不同游戏服将使用同一SLB的不同端口，此时SLB只做转发，并未均衡流量。

- 是否支持网络隔离：是

相关设计：https://github.com/openkruise/kruise-game/issues/20

#### 网络参数

SlbIds

- 含义：填写slb的id。可填写多个。
- 填写格式：各个slbId用,分割。例如：lb-9zeo7prq1m25ctpfrw1m7,lb-bp1qz7h50yd3w58h2f8je,...
- 是否支持变更：支持。可追加填写SLB实例id。建议不要更换正在被使用的实例id。

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：`{containerName_0},{containerName_1},...` 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

LBHealthCheckSwitch

- 含义：是否开启健康检查
- 格式：“on”代表开启，“off”代表关闭。默认为on
- 是否支持变更：支持

LBHealthCheckFlag

- 含义：是否开启http类型健康检查
- 格式：“on”代表开启，“off”代表关闭。默认为off
- 是否支持变更：支持

LBHealthCheckType

- 含义：健康检查协议
- 格式：填写 “tcp” 或者 “http”，默认为tcp
- 是否支持变更：支持

LBHealthCheckConnectTimeout

- 含义：健康检查响应的最大超时时间。
- 格式：单位：秒。取值范围[1, 300]。默认值为“5”
- 是否支持变更：支持

LBHealthyThreshold

- 含义：健康检查连续成功多少次后，将服务器的健康检查状态由失败判定为成功。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBUnhealthyThreshold

- 含义：健康检查连续失败多少次后，将服务器的健康检查状态由成功判定为失败。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBHealthCheckInterval

- 含义：健康检查的时间间隔。
- 格式：单位：秒。取值范围[1, 50]。默认值为“10”
- 是否支持变更：支持

LBHealthCheckProtocolPort

- 含义：http类型健康检查的协议及端口。
- 格式：多个值之间用英文半角逗号（,）分隔。如https:443,http:80
- 是否支持变更：支持

LBHealthCheckUri

- 含义：健康检查类型为HTTP时对应的检查路径。
- 格式：长度为1~80个字符，只能使用字母、数字、字符。 必须以正斜线（/）开头。
- 是否支持变更：支持

LBHealthCheckDomain

- 含义：健康检查类型为HTTP时对应的域名。
- 格式：特定域名长度限制1~80个字符，只能使用小写字母、数字、短划线（-）、半角句号（.）。
- 是否支持变更：支持

LBHealthCheckMethod

- 含义：健康检查类型为HTTP时对应的方法。
- 格式：“GET” 或者 “HEAD”
- 是否支持变更：支持

#### 插件配置
```
[alibabacloud]
enable = true
[alibabacloud.slb]
#填写slb可使用的空闲端口段，用于为pod分配外部接入端口，范围为200
max_port = 700
min_port = 500
```

---

### AlibabaCloud-NLB
#### 插件名称

`AlibabaCloud-NLB`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- AlibabaCloud-NLB 使用阿里云网络型负载均衡作为对外服务的承载实体，在此模式下，不同游戏服将使用同一NLB的不同端口，此时NLB只做转发，并未均衡流量。

- 是否支持网络隔离：是

#### 网络参数

NlbIds

- 含义：填写nlb的id。可填写多个。
- 填写格式：各个nlbId用,分割。例如：nlb-ji8l844c0qzii1x6mc,nlb-26jbknebrjlejt5abu,...
- 是否支持变更：支持。可追加填写NLB实例id。建议不要更换正在被使用的实例id。

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持

TCPSSL

- 含义：是否为所有 TCP 端口开启 TCPSSL 监听。
- 格式：`true` 或 `false`
- 是否支持变更：支持

CertId

- 含义：服务器证书 ID，开启 TCPSSL 时必填。
- 格式：字符串
- 是否支持变更：支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：`{containerName_0},{containerName_1},...` 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

LBHealthCheckFlag

- 含义：是否开启健康检查
- 格式：“on”代表开启，“off”代表关闭。默认为on
- 是否支持变更：支持

LBHealthCheckType

- 含义：健康检查协议
- 格式：填写 “tcp” 或者 “http”，默认为tcp
- 是否支持变更：支持

LBHealthCheckConnectPort

- 含义：健康检查的服务器端口。
- 格式：取值范围[0, 65535]。默认值为“0”
- 是否支持变更：支持

LBHealthCheckConnectTimeout

- 含义：健康检查响应的最大超时时间。
- 格式：单位：秒。取值范围[1, 300]。默认值为“5”
- 是否支持变更：支持

LBHealthyThreshold

- 含义：健康检查连续成功多少次后，将服务器的健康检查状态由失败判定为成功。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBUnhealthyThreshold

- 含义：健康检查连续失败多少次后，将服务器的健康检查状态由成功判定为失败。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBHealthCheckInterval

- 含义：健康检查的时间间隔。
- 格式：单位：秒。取值范围[1, 50]。默认值为“10”
- 是否支持变更：支持

LBHealthCheckUri

- 含义：健康检查类型为HTTP时对应的检查路径。
- 格式：长度为1~80个字符，只能使用字母、数字、字符。 必须以正斜线（/）开头。
- 是否支持变更：支持

LBHealthCheckDomain

- 含义：健康检查类型为HTTP时对应的域名。
- 格式：特定域名长度限制1~80个字符，只能使用小写字母、数字、短划线（-）、半角句号（.）。
- 是否支持变更：支持

LBHealthCheckMethod

- 含义：健康检查类型为HTTP时对应的方法。
- 格式：“GET” 或者 “HEAD”
- 是否支持变更：支持

#### 插件配置
```
[alibabacloud]
enable = true
[alibabacloud.nlb]
#填写nlb可使用的空闲端口段，用于为pod分配外部接入端口，范围为500
max_port = 1500
min_port = 1000
```

#### 示例说明

```
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-nlb
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkConf:
    - name: NlbIds
      value: nlb-muyo7fv6z646ygcxxx
    - name: PortProtocols
      value: "80"
    - name: Fixed
      value: "true"
    networkType: AlibabaCloud-NLB
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

生成的GameServer中通过networkStatus字段查看游戏服网络信息：

```
  networkStatus:
    createTime: "2024-04-28T12:41:56Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - endPoint: nlb-muyo7fv6z646ygcxxx.cn-xxx.nlb.aliyuncs.com
      ip: ""
      ports:
      - name: "80"
        port: 1047
        protocol: TCP
    internalAddresses:
    - ip: 172.16.0.1
      ports:
      - name: "80"
        port: 80
        protocol: TCP
    lastTransitionTime: "2024-04-28T12:41:56Z"
    networkType: AlibabaCloud-NLB
```

访问 nlb-muyo7fv6z646ygcxxx.cn-xxx.nlb.aliyuncs.com:1047 即可

---

### AlibabaCloud-EIP
#### 插件名称

`AlibabaCloud-EIP`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- 为每个GameServer单独分配EIP
- 暴露的公网访问端口与容器中监听的端口一致，通过安全组管理
- 需要在ACK集群安装最新版本ack-extend-network-controller组件，详情请见[组件说明页](https://cs.console.aliyun.com/#/next/app-catalog/ack/incubator/ack-extend-network-controller)

#### 网络参数

ReleaseStrategy

- 含义：EIP回收策略。
- 填写格式：
    - Follow：默认值，跟随游戏服生命周期。当游戏服被删除时，EIP也将被回收。
    - Never：不删除podEIP。当不需要时需要手动删除这个podEIP。(通过`kubectl delete podeip {游戏服name} -n {游戏服所在namespace}`)
    - 可直接配置过期时间，例如：5m30s，表示Pod删除5.5分钟后删除podEIP。支持Go类型时间表达式。
- 是否支持变更：否

PoolId

- 含义：EIP地址池ID。可为空，则不使用EIP地址池。
- 是否支持变更：否

ResourceGroupId

- 含义：EIP资源组ID。可为空，则使用默认资源组。
- 是否支持变更：否

Bandwidth

- 含义：峰值带宽。单位：Mbps。可为空，默认为5
- 是否支持变更：否

BandwidthPackageId

- 含义：要绑定已有的共享带宽包ID。可为空，则EIP不绑定共享带宽包。
- 是否支持变更：否

ChargeType

- 含义：EIP的计费方式。
- 填写格式：
    - PayByTraffic：按使用流量计费。
    - PayByBandwidth：按带宽计费，为默认值。
- 是否支持变更：否

Description

- 含义：对EIP资源的描述。
- 是否支持变更：否

#### 插件配置

无

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: eip-nginx
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: AlibabaCloud-EIP
    networkConf:
      - name: ReleaseStrategy
        value: Never
      - name: Bandwidth
        value: "3"
      - name: ChargeType
        value: PayByTraffic
  gameServerTemplate:
    spec:
      containers:
        - image: nginx
          name: nginx
```

生成的gameserver eip-nginx-0 networkStatus字段如下所示：

```yaml
  networkStatus:
    createTime: "2023-07-17T10:10:18Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 47.98.xxx.xxx
    internalAddresses:
    - ip: 192.168.1.51
    lastTransitionTime: "2023-07-17T10:10:18Z"
    networkType: AlibabaCloud-EIP
```

生成对应的podeip eip-nginx-0 如下所示：

```yaml
apiVersion: alibabacloud.com/v1beta1
kind: PodEIP
metadata:
  annotations:
    k8s.aliyun.com/eip-controller: ack-extend-network-controller
  creationTimestamp: "2023-07-17T09:58:12Z"
  finalizers:
  - podeip-controller.alibabacloud.com/finalizer
  generation: 1
  name: eip-nginx-1
  namespace: default
  resourceVersion: "41443319"
  uid: 105a9575-998e-4e17-ab91-8f2597eeb55f
spec:
  allocationID: eip-xxx
  allocationType:
    releaseStrategy: Never
    type: Auto
status:
  eipAddress: 47.98.xxx.xxx
  internetChargeType: PayByTraffic
  isp: BGP
  networkInterfaceID: eni-xxx
  podLastSeen: "2023-07-17T10:36:02Z"
  privateIPAddress: 192.168.1.51
  resourceGroupID: rg-xxx
  status: InUse
```

此外，生成的EIP资源在阿里云控制台中会以\{pod namespace\}/\{pod name\}命名，与每一个游戏服一一对应。

---

### AlibabaCloud-SLB-SharedPort

`AlibabaCloud-SLB-SharedPort`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- AlibabaCloud-SLB-SharedPort 使用阿里云经典四层负载均衡（SLB，又称CLB）作为对外服务的承载实体。但与AlibabaCloud-SLB不同，`AlibabaCloud-SLB-SharedPort` 使用SLB同一端口转发流量，具有负载均衡的特点。
适用于游戏场景下代理（proxy）或网关等无状态网络服务。

- 是否支持网络隔离：是

#### 网络参数

SlbIds

- 含义：填写slb的id，支持填写多例
- 填写格式：例如：lb-9zeo7prq1m25ctpfrw1m7
- 是否支持变更：支持。

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：暂不支持。未来将支持

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：\{containerName_0\},\{containerName_1\},... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

#### 插件配置

无

---
### AlibabaCloud-NLB-SharedPort

#### 插件名称

`AlibabaCloud-NLB-SharedPort`

#### Cloud Provider

AlibabaCloud

#### 插件说明

- AlibabaCloud-NLB-SharedPort 使用阿里云网络型负载均衡（NLB）作为对外服务的承载实体。其与AlibabaCloud-SLB-SharedPort作用类似。
  适用于游戏场景下代理（proxy）或网关等无状态网络服务。

- 是否支持网络隔离：是

#### 网络参数

SlbIds

- 含义：填写nlb的id，暂不支持填写多例
- 填写格式：例如：nlb-9zeo7prq1m25ctpfrw1m7
- 是否支持变更：暂不支持。

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：暂不支持。

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：\{containerName_0\},\{containerName_1\},... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

#### 插件配置

无

#### 示例说明

部署一个具有两个容器的GameServerSet，一个容器名为app-2048，另一个为sidecar。
指定网络参数 AllowNotReadyContainers 为 sidecar，则在sidecar原地更新时整个pod依然会提供服务，不会断流。

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gss-2048-nlb
  namespace: default
spec:
  replicas: 3
  updateStrategy:
    rollingUpdate:
      maxUnavailable: 100%
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: AlibabaCloud-NLB-SharedPort
    networkConf:
      - name: NlbIds
        value: nlb-26jbknebrjlejt5abu
      - name: PortProtocols
        value: 80/TCP
      - name: AllowNotReadyContainers
        value: sidecar
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-beijing.aliyuncs.com/acs/2048:v1.0
          name: app-2048
          volumeMounts:
            - name: shared-dir
              mountPath: /var/www/html/js
        - image: registry.cn-beijing.aliyuncs.com/acs/2048-sidecar:v1.0
          name: sidecar
          args:
            - bash
            - -c
            - rsync -aP /app/js/* /app/scripts/ && while true; do echo 11;sleep 2; done
          volumeMounts:
            - name: shared-dir
              mountPath: /app/scripts
      volumes:
        - name: shared-dir
          emptyDir: {}
```

部署成功后，将sidecar镜像更新到v2.0版本，同时观察对应endpoint情况:
```bash
kubectl get ep -w | grep nlb-26jbknebrjlejt5abu
nlb-26jbknebrjlejt5abu      192.168.0.8:80,192.168.0.82:80,192.168.63.228:80    10m
```

等待整个更新过程结束，可以发现ep没有任何变化，说明并未进行摘流。

---

### AlibabaCloud-Multi-NLBs
#### 插件名称
`AlibabaCloud-Multi-NLBs`

#### Cloud Provider
AlibabaCloud

#### 插件说明

在游戏场景，往往有多线接入的需求，即通过两个或两个以上的运营商带宽接入，实现玩家跨运营商快速访问游戏服的目的。
此时，单个游戏服需要多个接入端点，每个接入端点绑定独立运营商的公网IP。

#### 网络参数

NlbIdNames

- 含义：填写nlb的id以及对应名称。可填写多个。
- 填写格式：\{nlb-id-0\}/\{name-0\},\{nlb-id-1\}/\{name-1\}。例如：nlb-ji8l844c0qzii1x6mc/DianXin,nlb-26jbknebrjlejt5abu/LianTong,...
- 是否支持变更：不支持

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写)。支持协议如下：TCP、UDP、TCPUDP（表示同时使用TCP与UDP）。
- 是否支持变更：支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：\{containerName_0\},\{containerName_1\},... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

LBHealthCheckFlag

- 含义：是否开启健康检查
- 格式：“on”代表开启，“off”代表关闭。默认为on
- 是否支持变更：支持

LBHealthCheckType

- 含义：健康检查协议
- 格式：填写 “tcp” 或者 “http”，默认为tcp
- 是否支持变更：支持

LBHealthCheckConnectPort

- 含义：健康检查的服务器端口。
- 格式：取值范围[0, 65535]。默认值为“0”
- 是否支持变更：支持

LBHealthCheckConnectTimeout

- 含义：健康检查响应的最大超时时间。
- 格式：单位：秒。取值范围[1, 300]。默认值为“5”
- 是否支持变更：支持

LBHealthyThreshold

- 含义：健康检查连续成功多少次后，将服务器的健康检查状态由失败判定为成功。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBUnhealthyThreshold

- 含义：健康检查连续失败多少次后，将服务器的健康检查状态由成功判定为失败。
- 格式：取值范围[2, 10]。默认值为“2”
- 是否支持变更：支持

LBHealthCheckInterval

- 含义：健康检查的时间间隔。
- 格式：单位：秒。取值范围[1, 50]。默认值为“10”
- 是否支持变更：支持

LBHealthCheckUri

- 含义：健康检查类型为HTTP时对应的检查路径。
- 格式：长度为1~80个字符，只能使用字母、数字、字符。 必须以正斜线（/）开头。
- 是否支持变更：支持

LBHealthCheckDomain

- 含义：健康检查类型为HTTP时对应的域名。
- 格式：特定域名长度限制1~80个字符，只能使用小写字母、数字、短划线（-）、半角句号（.）。
- 是否支持变更：支持

LBHealthCheckMethod

- 含义：健康检查类型为HTTP时对应的方法。
- 格式：“GET” 或者 “HEAD”
- 是否支持变更：支持

AllocatePolicy

- 含义：多个 NLB 可用时的分配策略。
- 格式："default"（顺序分配，溢出后使用下一个 NLB）或 "balanced"（选择可用端口最多的 NLB）。
- 是否支持变更：支持

#### 插件配置

复用nlb的参数配置，默认为：

```
[alibabacloud.nlb]
max_port = 1502
min_port = 1000
block_ports = [1025, 1434, 1068]
```

#### 示例说明

部署的Gss：
```
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: multi-nlbs
  namespace: default
spec:
  replicas: 2
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkConf:
    - name: NlbIdNames
      value: nlb-ji8l844c0qzii1x6mc/DianXin,nlb-26jbknebrjlejt5abu/LianTong,nlb-qi8lz598c0qzks1x6p2/YiDong
    - name: PortProtocols
      value: "8888/TCPUDP" #支持TCP UDP复用同个端口
    networkType: AlibabaCloud-Multi-NLBs
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

生成的GameServer：
```
  networkStatus:
    createTime: "2024-10-28T12:41:56Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - endPoint: nlb-xxx0.cn.nlb.aliyuncs.com/DianXin,nlb-xxx1.cn.nlb.aliyuncs.com/LianTong,nlb-xxx2.cn.nlb.aliyuncs.com/YiDong
      ip: ""
      ports:
      - name: "8888-udp"
        port: 1047
        protocol: UDP
    - endPoint: nlb-xxx0.cn.nlb.aliyuncs.com/DianXin,nlb-xxx1.cn.nlb.aliyuncs.com/LianTong,nlb-xxx2.cn.nlb.aliyuncs.com/YiDong
      ip: ""
      ports:
      - name: "8888-tcp"
        port: 1047
        protocol: TCP
    internalAddresses:
    - ip: 172.16.0.1
      ports:
      - name: "8888-udp"
        port: 8888
        protocol: UDP
      - name: "8888-tcp"
        port: 8888
        protocol: TCP
    lastTransitionTime: "2024-10-28T12:41:56Z"
    networkType: AlibabaCloud-Multi-NLBs
```

---

### AlibabaCloud-AutoNLBs

#### 插件名称
`AlibabaCloud-AutoNLBs`

#### Cloud Provider
AlibabaCloud

#### 插件说明

高效、灵活、自动化和扩展行更佳。支持：
1. 自动化NLB实例创建
2. 提供自动预热能力，根据用户参数定义，随着pod数量增多提前创建nlb端口，加快pod与nlb端口绑定速率。

#### 网络参数

PortProtocols
- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写)。支持协议如下：TCP、UDP、TCPUDP（表示同时使用TCP与UDP）。
- 是否支持变更：不支持

ReserveNlbNum
- 含义：为该GameServerSet预留的NLB个数
- 填写格式：正整数。默认为1。
- 是否支持变更：不支持

ZoneMaps
- 含义：希望创建NLB所在可用区及对应的交换机
- 填写格式：可用区1:vsw实例ID1,可用区2:vsw实例ID2,....例如，ap-southeast-1a:vsw-t4n9vjefpmmvu3uswixxx,ap-southeast-1b:vsw-t4nr8iynqud2mxu1lyxxx
- 是否支持变更：不支持

MinPort
- 含义：NLB实例Listener起始端口号
- 填写格式：正整数，必填
- 是否支持变更：不支持

MaxPort
- 含义：NLB实例Listener最大端口号
- 填写格式：正整数，必填
- 是否支持变更：不支持

BlockPorts
- 含义：NLB实例Listener禁用端口。遇到改列表下的端口号跳过不使用设计原因：https://github.com/openkruise/kruise-game/issues/174
- 填写格式：端口1,端口2,... 如，3127,3128
- 是否支持变更：不支持

---

### AlibabaCloud-AutoNLBs-V2

#### 插件名称
`AlibabaCloud-AutoNLBs-V2`

#### Cloud Provider
AlibabaCloud

#### 插件说明
AutoNLBs 的增强版本，具备有状态资源管理能力。该插件在 kruise-game 控制器内直接管理 NLB 和 EIP 云资源，支持：

1. 多运营商线路 EIP 分配（BGP、BGP_PRO、ChinaTelecom 等）
2. 预热机制，支持资源池预创建
3. 安全防护类型配置
4. GameServerSet 删除时可配置 NLB/EIP 保留策略

请安装 NLB 和 EIP Operator 及其 CRD。

#### 网络参数

EipIspTypes
- 含义：多线路接入的 EIP 运营商线路类型。
- 格式：逗号分隔的列表。支持的值：BGP、BGP_PRO、ChinaTelecom、ChinaUnicom、ChinaMobile 等。
- 是否支持变更：不支持

EipBandwidth
- 含义：新分配的 EIP 带宽，单位为 Mbps。
- 格式：字符串，例如 `"20"`，默认为 `"5"`。
- 是否支持变更：不影响已分配的 EIP。

MinPort
- 含义：NLB 实例 Listener 起始端口号。
- 格式：正整数，必填。
- 是否支持变更：不支持

MaxPort
- 含义：NLB 实例 Listener 最大端口号。
- 格式：正整数，必填。
- 是否支持变更：不支持

BlockPorts
- 含义：NLB 实例 Listener 禁用端口。
- 格式：端口1,端口2,...（如 3127,3128）
- 是否支持变更：不支持

PortProtocols
- 含义：Pod 暴露的端口及协议。格式：port1/protocol1,port2/protocol2,... 支持的协议：TCP、UDP、TCPUDP。
- 格式：port1/protocol1,port2/protocol2,...
- 是否支持变更：不支持

ZoneMaps
- 含义：创建 NLB 的可用区映射配置。
- 格式：vpc-id@zone-id1:vsw-id1,zone-id2:vsw-id2
- 是否支持变更：不支持

RetainNLBOnDelete
- 含义：GameServerSet 删除时是否保留 NLB/EIP 资源。
- 格式：true/false。默认值：true。
- 是否支持变更：支持

ExternalTrafficPolicyType
- 含义：NLB 服务的外部流量策略。
- 格式：Local 或 Cluster。
- 是否支持变更：支持

SecurityProtectionTypes
- 含义：NLB 实例的安全防护类型。
- 格式：安全防护类型标识字符串。
- 是否支持变更：不支持

#### 示例

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-auto-nlbs-v2
  namespace: default
spec:
  replicas: 3
  network:
    networkType: AlibabaCloud-AutoNLBs-V2
    networkConf:
    - name: EipIspTypes
      value: "BGP,BGP_PRO"
    - name: MinPort
      value: "30000"
    - name: MaxPort
      value: "32767"
    - name: PortProtocols
      value: "8080/TCP"
    - name: ZoneMaps
      value: "vpc-xxx@cn-hangzhou-h:vsw-aaa,cn-hangzhou-i:vsw-bbb"
    - name: RetainNLBOnDelete
      value: "true"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/acs/minecraft-demo:1.12.2
          name: gameserver
```

---

### AlibabaCloud-AutoNLBs-V3

#### 插件名称
`AlibabaCloud-AutoNLBs-V3`

#### Cloud Provider
AlibabaCloud

#### 插件说明
基于 PortAllocation (PA) 资源的无状态网络插件。与 V2 不同，该插件不直接管理云资源，而是通过 PortAllocation CR 与 NLB Pool Operator 协作：

1. **无状态架构**：插件仅向 Pod 写入注解并读取 PA Spec，所有云资源生命周期管理由 NLB Pool Operator 处理。
2. **可扩展性**：将游戏控制器与云资源管理的职责分离。
3. **前置条件**：需要在集群中部署 NLB Pool Operator 并预配置 NLBPool 资源。

#### 前置条件

使用 V3 插件前，必须部署 [AlibabaCloud Operator Charts](https://github.com/chrisliu1995/AlibabaCloud-Operator-Charts)，包含以下组件：
- NLB Pool Operator：管理 NLBPool CR 生命周期，创建 NLB/EIP/ServerGroup/Listener 云资源，并生成 PortAllocation 资源池。
- NLB Operator：管理单个 NLB 云资源的协调。
- EIP Operator：管理 NLB 实例的 EIP 分配与绑定。

**通过 Helm 安装：**

```bash
# 添加 chart 仓库（如使用私有 Helm 仓库）
# 或直接从本地 chart 目录安装：
helm install alibabacloud-operators ./chart \
  --namespace alibabacloud-operators-system \
  --create-namespace \
  --set global.alibabacloud.accessKeyId=<YOUR_ACCESS_KEY_ID> \
  --set global.alibabacloud.accessKeySecret=<YOUR_ACCESS_KEY_SECRET> \
  --set global.alibabacloud.region=<YOUR_REGION>
```

**关键配置参数（values.yaml）：**

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `global.alibabacloud.accessKeyId` | 阿里云 AccessKey ID | `""` |
| `global.alibabacloud.accessKeySecret` | 阿里云 AccessKey Secret | `""` |
| `global.alibabacloud.region` | 地域（如 `cn-hangzhou`） | `"cn-hangzhou"` |
| `components.nlb.enabled` | 启用 NLB Operator | `true` |
| `components.eip.enabled` | 启用 EIP Operator | `true` |
| `components.nlbPool.enabled` | 启用 NLB Pool Operator | `true` |

Operator 运行后，需要创建 **NLBPool** CR 定义资源池，然后再部署游戏服。

#### 架构说明

```
+------------------+       annotation        +-------------------+
|   kruise-game    | --------------------->  |       Pod         |
| (V3 Plugin)      |  nlb-pool-name          |                   |
+------------------+                         +-------------------+
        |                                            |
        | read PA endpoints                          | watch
        v                                            v
+------------------+       claim/bind        +-------------------+
| PortAllocation   | <--------------------- | NLB Pool Operator |
|   (PA CR)        |                         | (PA Controller)   |
+------------------+                         +-------------------+
                                                     |
                                                     | manage
                                                     v
                                             +-------------------+
                                             | Cloud Resources   |
                                             | NLB/EIP/SG/       |
                                             | Listener          |
                                             +-------------------+
```

- **kruise-game (V3 Plugin)**：无状态，仅向 Pod 写入 `alibabacloud.com/nlb-pool-name` 注解，并读取 PA 端点构建 NetworkStatus。不管理任何云资源。
- **NLB Pool Operator (PA Controller)**：监听带有 pool 注解的 Pod，通过乐观锁认领可用 PA，管理完整的 NLB/EIP/ServerGroup/Listener 云资源生命周期。
- **PortAllocation (PA)**：一个 PA 对应一个 Pod 的端口分配，包含端点信息（EIP 地址、Listener 端口、容器端口）。

#### 完整工作流程

从 GameServerSet 创建到网络就绪的完整流程：

1. 用户创建 **NLBPool** CR，定义 NLB 规格（地域、VPC、可用区、端口范围、线路等）。
2. NLB Pool Operator 预创建云资源（NLB 实例、EIP、ServerGroup、Listener），并生成一批处于 `Available` 状态的 **PortAllocation** CR。
3. Pod 创建时，V3 插件在 `OnPodAdded` 阶段向 Pod 写入 `alibabacloud.com/nlb-pool-name` 注解。
4. PA Controller 检测到 Pod 注解，选择一个可用 PA，通过乐观锁为该 Pod 认领（将 `alibabacloud.com/nlb-pa-claim` 注解写回 Pod）。
5. PA Controller 将 Pod 作为后端服务器添加到对应的 ServerGroup，然后将端点信息（EIP、Listener 端口）写入 `PA.Spec.Endpoints`。
6. 下一次 `OnPodUpdated` 循环中，V3 插件读取 PA claim 注解，获取 PA，验证绑定关系（`PA.Status.Phase == Bound`），从 `PA.Spec.Endpoints` 构建 `NetworkStatus`。
7. GameServer 网络变为 **Ready**，外部访问地址可用。

**与 V2 的对比：**

| 方面 | V2 | V3 |
|------|----|----|
| 架构 | 有状态 | 无状态 |
| 资源管理 | kruise-game 直接管理 | NLB Pool Operator 管理 |
| 可扩展性 | 单控制器瓶颈 | 多层 Operator，可水平扩展 |
| 云资源生命周期 | 按 Pod 按需创建 | 预创建资源池 |
| 依赖 | NLB/EIP Operator | NLB Pool Operator（包含 NLB/EIP Operator） |
| 网络隔离 | 通过删除 Service | 通过注解驱动 PA 禁用/启用 |

#### NLBPool CR 示例

```yaml
apiVersion: nlbpool.alibabacloud.com/v1alpha1
kind: NLBPool
metadata:
  name: my-game-pool
  namespace: default
spec:
  # NLB 实例所在地域
  region: cn-hangzhou
  # NLB 实例所在 VPC
  vpcId: vpc-bp1xxxxxxxxxxxxxxxxx
  # 可用区映射（至少需要 2 个可用区）
  zoneMaps:
    - zone: cn-hangzhou-j
      vswitchId: vsw-bp1xxxxxxxxxxxxxxxxx
    - zone: cn-hangzhou-k
      vswitchId: vsw-bp1yyyyyyyyyyyyyyyyy
  # 网络接入线路（ISP 线路）
  lanes:
    - name: bgp-1
      ispType: BGP
  # 端口定义
  ports:
    - name: game
      protocol: TCP
      containerPort: 8080
  # Listener 端口分配范围
  portRange:
    min: 30000
    max: 30099
  # 每个 NLB 实例的 slot 数（端口分配数）
  slotsPerNLB: 100
  # 保持可用的最小 NLB 实例数
  minAvailableNLBs: 1
  # 健康检查配置
  healthCheck:
    enabled: false
```

**关键字段说明：**
- `zoneMaps`：NLB 创建至少需要 2 个可用区。
- `lanes`：定义 ISP 线路（如 BGP、电信）。每条线路会创建一个独立的 EIP。
- `portRange`：Listener 端口分配范围。总 slot 数 = (max - min + 1)。
- `slotsPerNLB`：每个 NLB 实例支持的端口分配数。决定创建的 NLB 实例数量 = ceil(总slot数 / slotsPerNLB)。
- `minAvailableNLBs`：NLB Pool Operator 确保至少有这么多 NLB 实例有可用 slot。

#### 网络参数

NLBPoolName
- 含义：用于端口分配的 NLBPool CR 名称。NLBPool 必须预先创建在与 GameServerSet 相同的 namespace 中。
- 格式：字符串，必须引用已存在的 NLBPool 资源。
- 是否支持变更：不支持

#### GameServerSet 配置示例

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-auto-nlbs-v3
  namespace: default
spec:
  replicas: 3
  network:
    networkType: AlibabaCloud-AutoNLBs-V3
    networkConf:
      # 引用预先创建的 NLBPool CR
      - name: NLBPoolName
        value: "my-game-pool"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/acs/minecraft-demo:1.12.2
          name: gameserver
          ports:
            - containerPort: 8080
              name: game
              protocol: TCP
```

#### NetworkStatus 输出示例

当 PA 绑定完成且端点信息已填充后，GameServer 将显示如下网络状态：

```bash
kubectl get gs gs-auto-nlbs-v3-0 -o yaml
```

```yaml
status:
  networkStatus:
    currentNetworkState: Ready
    externalAddresses:
      - endPoint: "47.96.xx.xx/bgp-1"
        ip: "47.96.xx.xx"
        ports:
          - name: game
            port: 30000
            protocol: TCP
    internalAddresses:
      - ip: "172.16.0.100"
        ports:
          - name: game
            port: 8080
            protocol: TCP
```

**字段说明：**
- `externalAddresses[].endPoint`：格式为 `<EIP>/<线路名>`。配置多条线路时以逗号分隔（如 `47.96.xx.xx/bgp-1,47.97.xx.xx/telecom-1`）。
- `externalAddresses[].ip`：第一条线路的 EIP 地址。
- `externalAddresses[].ports[].port`：分配给该 Pod 的 NLB Listener 端口。
- `internalAddresses[].ip`：Pod 的内部 IP。
- `internalAddresses[].ports[].port`：游戏服监听的容器端口。

玩家通过外部 EIP 和 Listener 端口连接（如 `47.96.xx.xx:30000`）。

---

### Volcengine-CLB
#### 插件名称

`Volcengine-CLB`

#### Cloud Provider

Volcengine

#### 插件说明

- 火山引擎容器服务支持在k8s中对CLB复用的机制，不同的svc可以使用同一个CLB的不同端口。由此，Volcengine-CLB network plugin将记录各CLB对应的端口分配情况，对于指定了网络类型为Volcengine-CLB，Volcengine-CLB网络插件将会自动分配一个端口并创建一个service对象，待svc ingress字段的公网IP创建成功后，GameServer的网络处于Ready状态，该过程执行完成。

- 是否支持网络隔离：是

#### 网络参数

ClbIds

- 含义：填写clb的id，可填写多个，需要现在【火山引擎】中创建好clb。
- 填写格式：各个clbId用,分割。例如：clb-9zeo7prq1m25ctpfrw1m7,clb-bp1qz7h50yd3w58h2f8je,...
- 是否支持变更：是

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持

Fixed

- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllocateLoadBalancerNodePorts

- 含义：生成的service是否分配nodeport, 仅在clb的直通模式（passthrough）下，才能设置为false
- 填写格式：true/false
- 是否支持变更：是

AllowNotReadyContainers

- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：\{containerName_0\},\{containerName_1\},... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

Annotations

- 含义：添加在service上的anno，可填写多个
- 填写格式：key1:value1,key2:value2...
- 是否支持变更：是

#### 插件配置
```
[volcengine]
enable = true
[volcengine.clb]
#填写clb可使用的空闲端口段，用于为pod分配外部接入端口，范围最大为200
max_port = 700
min_port = 500
```

#### 示例说明

```
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gss-2048-clb
  namespace: default
spec:
  replicas: 3
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: Volcengine-CLB
    networkConf:
      - name: ClbIds
        #Fill in Volcengine Cloud LoadBalancer Id here
        value: clb-xxxxx
      - name: PortProtocols
        #Fill in the exposed ports and their corresponding protocols here. 
        #If there are multiple ports, the format is as follows: {port1}/{protocol1},{port2}/{protocol2}...
        #If the protocol is not filled in, the default is TCP
        value: 80/TCP
      - name: AllocateLoadBalancerNodePorts
        # Whether the generated service is assigned nodeport.
        value: "true"
      - name: Fixed
        #Fill in here whether a fixed IP is required [optional] ; Default is false
        value: "false"
      - name: Annotations
        #Fill in the anno related to clb on the service
        #The format is as follows: {key1}:{value1},{key2}:{value2}...
        value: "key1:value1,key2:value2"
  gameServerTemplate:
    spec:
      containers:
        - image: cr-helm2-cn-beijing.cr.volces.com/kruise/2048:v1.0
          name: app-2048
          volumeMounts:
            - name: shared-dir
              mountPath: /var/www/html/js
        - image: cr-helm2-cn-beijing.cr.volces.com/kruise/2048-sidecar:v1.0
          name: sidecar
          args:
            - bash
            - -c
            - rsync -aP /app/js/* /app/scripts/ && while true; do echo 11;sleep 2; done
          volumeMounts:
            - name: shared-dir
              mountPath: /app/scripts
      volumes:
        - name: shared-dir
          emptyDir: {}
EOF
```

检查GameServer中的网络状态:

```
networkStatus:
    createTime: "2024-01-19T08:19:49Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: xxx.xxx.xx.xxx
      ports:
      - name: "80"
        port: 6611
        protocol: TCP
    internalAddresses:
    - ip: 172.16.200.60
      ports:
      - name: "80"
        port: 80
        protocol: TCP
    lastTransitionTime: "2024-01-19T08:19:49Z"
    networkType: Volcengine-CLB
```

---

---

### AmazonWebServices-NLB

#### 插件名称

`AmazonWebServices-NLB`

#### Cloud Provider

AmazonWebServices

#### 插件说明

- 对于在AWS EKS集群中使用OKG的游戏业务，通过网络负载均衡将流量直接路由到Pod端口是实现高性能实时服务发现的基础。利用NLB进行动态端口映射，简化了转发链路，规避了Kubernetes kube-proxy负载均衡带来的性能损耗。这些特性对于处理副本战斗类型的游戏服务器尤为关键。对于指定了网络类型为AmazonWebServices-NLB的GameServerSet，AmazonWebServices-NLB网络插件将会调度一个NLB，自动分配端口，创建侦听器和目标组，并通过TargetGroupBinding CRD将目标组与Kubernetes服务进行关联。如果集群配置了VPC-CNI，那么此时流量将自动转发到Pod的IP地址；否则将通过ClusterIP转发。观察到GameServer的网络处于Ready状态时，该过程即执行成功。

- 是否支持网络隔离：否

#### 前提准备

由于AWS的设计有所区别，要实现NLB端口与Pod端口映射，需要创建三类CRD资源：Listener/TargetGroup/TargetGroupBinding

##### 部署elbv2-controller：

Listener/TargetGroup的CRD定义及控制器：https://github.com/aws-controllers-k8s/elbv2-controller ，该项目联动了k8s资源与AWS云资源，chart下载：https://gallery.ecr.aws/aws-controllers-k8s/elbv2-chart ，value.yaml示例：

```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: "arn:aws:iam::xxxxxxxxx:role/test"
aws:
  region: "us-east-1"
```

请将 `aws.region` 设置为 EKS 集群所在的地域，ELB 的 endpoint 会根据该地域自动解析。

:::caution
不要将 `aws.endpoint_url` 设置为 ELB 的 endpoint。该参数是全局的 endpoint 覆盖配置，会作用于 elbv2-controller 发起的所有 AWS API 调用，包括启动时的 `STS GetCallerIdentity` 调用。将其指向 ELB endpoint 会导致控制器启动失败，并报错 `InvalidAction: Could not find operation GetCallerIdentity`。如果确实需要自定义 endpoint（例如使用 VPC 终端节点），请同时将 `aws.identity_endpoint_url` 设置为 STS 的 endpoint。
:::

部署该项目最关键的在于授权k8s ServiceAccount访问NLB SDK，推荐通过IAM角色的方式：

###### 步骤 1：为 EKS 集群启用 OIDC 提供者

1. 登录到 AWS 管理控制台。
2. 导航到 EKS 控制台：https://console.aws.amazon.com/eks/
3. 选择您的集群。
4. 在集群详细信息页面上，确保 OIDC 提供者已启用。获取 EKS 集群的 OIDC 提供者 URL。在集群详细信息页面的 “Configuration” 部分，找到 “OpenID Connect provider URL”。

###### 步骤 2：配置 IAM 角色信任策略

1. 在 IAM 控制台中，创建一个新的身份提供商，并选择 “OpenID Connect”
  - 提供商URL填写EKS 集群的 OIDC 提供者 URL
  - 受众填写：`sts.amazonaws.com`
2. 在 IAM 控制台中，创建一个新的 IAM 角色，并选择 “Custom trust policy”。
  - 使用以下信任策略，允许 EKS 使用这个角色：
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>"
          },
          "Action": "sts:AssumeRoleWithWebIdentity",
          "Condition": {
            "StringEquals": {
              "oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>:sub": "system:serviceaccount:<NAMESPACE>:ack-elbv2-controller",
              "oidc.eks.<REGION>.amazonaws.com/id/<OIDC_ID>:aud": "sts.amazonaws.com"
            }
          }
        }
      ]
    }
    ```
  - 将 `<AWS_ACCOUNT_ID>`、`<REGION>`、`<OIDC_ID>`、`<NAMESPACE>` 和 `<SERVICE_ACCOUNT_NAME>` 替换为您的实际值。
  - 添加权限 `ElasticLoadBalancingFullAccess`

##### 部署AWS Load Balancer Controller：

TargetGroupBinding的CRD及控制器：https://github.com/kubernetes-sigs/aws-load-balancer-controller/

官方部署文档：https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html 其本质也是通过授权k8s ServiceAccount一个IAM角色的方式。

#### 网络参数

NlbARNs

- 含义：填写nlb的arn，支持填写多个（逗号分隔）用于多 NLB 部署。需要在 AWS 中提前创建好 nlb。
- 填写格式：各个nlbARN用,分割。例如：arn:aws:elasticloadbalancing:us-east-1:888888888888:loadbalancer/net/aaa/3b332e6841f23870,arn:aws:elasticloadbalancing:us-east-1:000000000000:loadbalancer/net/bbb/5fe74944d794d27e
- 是否支持变更：是

NlbVPCId

- 含义：填写nlb所在的vpcid，创建AWS目标组需要。
- 填写格式：字符串。例如：vpc-0bbc9f9f0ffexxxxx
- 是否支持变更：是

NlbHealthCheck

- 含义：填写nlb目标组的健康检查参数，可不填使用默认值。
- 填写格式：各个配置用,分割。例如："healthCheckEnabled:true,healthCheckIntervalSeconds:30,healthCheckPath:/health,healthCheckPort:8081,healthCheckProtocol:HTTP,healthCheckTimeoutSeconds:10,healthyThresholdCount:5,unhealthyThresholdCount:2"
- 是否支持变更：是
- 参数解释：
  - **healthCheckEnabled**：指示是否启用了健康检查。如果目标类型是lambda，默认情况下健康检查是禁用的，但可以启用。如果目标类型是instance、ip或alb，健康检查总是启用的，且不能禁用。
  - **healthCheckIntervalSeconds**：每个目标之间健康检查的时间间隔（以秒为单位）。 取值范围为5-300秒。如果目标组协议是TCP、TLS、UDP、TCP_UDP、HTTP或HTTPS，默认值为30秒。 如果目标组协议是GENEVE，默认值为10秒。如果目标类型是lambda，默认值为35秒。
  - **healthCheckPath**：[HTTP/HTTPS健康检查] 目标健康检查的路径。 [HTTP1或HTTP2协议版本] ping路径。默认值为/。  [GRPC协议版本] 自定义健康检查方法的路径，格式为/package.service/method。默认值为/Amazon Web Services.ALB/healthcheck。
  - **healthCheckPort**：负载均衡器在对目标执行健康检查时使用的端口。 如果协议是HTTP、HTTPS、TCP、TLS、UDP或TCP_UDP，默认值为traffic-port，这是每个目标接收负载均衡器流量的端口。 如果协议是GENEVE，默认值为端口80。
  - **healthCheckProtocol**：负载均衡器在对目标执行健康检查时使用的协议。 对于应用负载均衡器，默认协议是HTTP。对于网络负载均衡器和网关负载均衡器，默认协议是TCP。 如果目标组协议是HTTP或HTTPS，则不支持TCP协议进行健康检查。GENEVE、TLS、UDP和TCP_UDP协议不支持健康检查。
  - **healthCheckTimeoutSeconds**：在目标没有响应的情况下，认为健康检查失败的时间（以秒为单位）。取值范围为2-120秒。对于HTTP协议的目标组，默认值为6秒。对于TCP、TLS或HTTPS协议的目标组，默认值为10秒。对于GENEVE协议的目标组，默认值为5秒。如果目标类型是lambda，默认值为30秒。
  - **healthyThresholdCount**：在将目标标记为健康之前所需的连续健康检查成功次数。取值范围为2-10。如果目标组协议是TCP、TCP_UDP、UDP、TLS、HTTP或HTTPS，默认值为5。 对于GENEVE协议的目标组，默认值为5。如果目标类型是lambda，默认值为5。
  - **unhealthyThresholdCount**：指定在将目标标记为不健康之前所需的连续健康检查失败次数。取值范围为2-10。如果目标组的协议是TCP、TCP_UDP、UDP、TLS、HTTP或HTTPS，默认值为2。如果目标组的协议是GENEVE，默认值为2。如果目标类型是lambda，默认值为5。

PortProtocols
- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 填写格式：port1/protocol1,port2/protocol2,...（协议需大写）。支持协议：TCP、UDP、TCPUDP（表示同时使用TCP与UDP）。
- 是否支持变更：是

AllocatePolicy
- 含义：多 NLB 部署时的分配策略。
- 填写格式："default"（顺序分配）或 "balanced"（选择空闲端口最多的 NLB）。默认值："default"。
- 是否支持变更：是

Fixed
- 含义：是否固定访问端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：是

AllowNotReadyContainers
- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 填写格式：\{containerName_0\},\{containerName_1\},... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更

Annotations
- 含义：添加在service上的anno，可填写多个
- 填写格式：key1:value1,key2:value2...
- 是否支持变更：是

#### 插件配置
```toml
[aws]
enable = true
[aws.nlb]
# 填写nlb可使用的空闲端口段，用于为pod分配外部接入端口，范围最大为50(闭区间)
# 50限制来自AWS对侦听器数量的限制，参考：https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-limits.html
max_port = 32050
min_port = 32001
```

#### 示例说明

```shell
cat <<EOF | kubectl apply -f -
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-demo
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: AmazonWebServices-NLB
    networkConf:
    - name: NlbARNs
      value: "arn:aws:elasticloadbalancing:us-east-1:xxxxxxxxxxxx:loadbalancer/net/okg-test/yyyyyyyyyyyyyyyy"
    - name: NlbVPCId
      value: "vpc-0bbc9f9f0ffexxxxx"
    - name: PortProtocols
      value: "80/TCP"
    - name: NlbHealthCheck
      value: "healthCheckIntervalSeconds:15"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
EOF
```

检查GameServer中的网络状态：
```
networkStatus:
    createTime: "2024-05-30T03:34:14Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - endPoint: okg-test-yyyyyyyyyyyyyyyy.elb.us-east-1.amazonaws.com
      ip: ""
      ports:
      - name: "80"
        port: 32034
        protocol: TCP
    internalAddresses:
    - ip: 10.10.7.154
      ports:
      - name: "80"
        port: 80
        protocol: TCP
    lastTransitionTime: "2024-05-30T03:34:14Z"
    networkType: AmazonWebServices-NLB
```

---

### AmazonWebServices-GlobalAcceleratorCustomRouting

#### 插件名称

`AmazonWebServices-GlobalAcceleratorCustomRouting`

#### Cloud Provider

AmazonWebServices

#### 插件说明

OKG 可通过已有的 AWS Global Accelerator 自定义路由终端节点组，放行发往 Pod IP 和游戏端口的流量。Pod 删除后，OKG 会禁止发往该目标的流量。请先创建加速器、监听器、终端节点组和子网终端节点。建议使用独立的终端节点组，因为控制器启动时可能撤销没有匹配到存活 Pod 的目标的访问权限。

#### 网络参数

CustomRoutingEndpointGroupArn
- 含义：Global Accelerator 自定义路由终端节点组的 ARN。
- 格式：字符串，必填。

EndpointId
- 含义：单子网场景下的子网 ID。
- 格式：`subnet-aaa`

EndpointIds
- 含义：多子网场景下使用该参数代替 `EndpointId`，Pod IP 需匹配其中一个子网。
- 格式：`subnet-aaa=10.0.1.0/24,subnet-bbb=10.0.2.0/24`

GamePort
- 含义：终端节点组中的游戏服端口。
- 格式：整数，例如 `7777`。

Protocol
- 含义：游戏服端口协议。
- 格式：`UDP`（默认）、`TCP` 或 `TCPUDP`。

Region
- 含义：Global Accelerator API 客户端使用的 AWS 区域。
- 格式：字符串，默认 `us-west-2`。

Global Accelerator 在创建终端节点组时生成端口映射，设置 `Fixed` 不会改变这些映射。

#### 插件配置

在 `kruise-game-manager-config` ConfigMap 的 `config.toml` 中，将 `[aws]` 下的 `enable` 设为 `true`。为控制器配置 [Global Accelerator IAM 权限](https://github.com/openkruise/kruise-game/blob/v1.2.0/cloudprovider/amazonswebservices/README-globalaccelerator-customrouting.zh_CN.md)，然后重启控制器。

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: game
spec:
  replicas: 1
  gameServerTemplate:
    spec:
      containers:
        - name: game
          image: example.com/game:v1
  network:
    networkType: AmazonWebServices-GlobalAcceleratorCustomRouting
    networkConf:
      - name: CustomRoutingEndpointGroupArn
        value: "arn:aws:globalaccelerator::123456789012:accelerator/abcd1234/listener/5678/endpoint-group/9012"
      - name: EndpointId
        value: "subnet-0a1b2c3d"
      - name: GamePort
        value: "7777"
      - name: Protocol
        value: "UDP"
```

### TencentCloud-CLB

#### 插件名称

`TencentCloud-CLB`

#### Cloud Provider

TencentCloud

#### 插件说明

- TencentCloud-CLB 使用腾讯云负载均衡器（CLB）作为对外服务的承载实体，在此模式下，不同游戏服使用 CLB 的不同端口对外暴露，此时 CLB 只做转发，并未均衡流量。
- 需安装 [tke-extend-network-controller](https://github.com/tkestack/tke-extend-network-controller) 网络插件(可通过 TKE 应用市场安装)，且最低版本要求为 `2.1.1`；同时也需要安装 [cert-manager](https://cert-manager.io/) （`tke-extend-network-controller` 的依赖，也可通过 TKE 应用市场安装）。
- 是否支持网络隔离：是。

#### 网络参数

ClbIds

- 含义：填写clb的id。可填写多个。
- 填写格式：各个clbId用,分割。例如：lb-xxxx,lb-yyyy,...
- 是否支持变更：支持。

PortProtocols

- 含义：pod暴露的端口及协议，支持填写多个端口/协议。
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持。

MinPort

- 含义：（可选）指定分配 CLB 端口时的起始端口号，默认值为 30000。
- 格式：数字。例如：30000。
- 是否支持变更：不支持。

ListenerQuota
- 含义：（可选）指定分配 CLB 端口时的起始端口号，默认值为 50（仅在申请调整过 CLB 实例维度的监听器数量配额时才指定此参数，没有调整过或调整的是账号维度的监听器数量配额均无需配置此参数）。
- 格式：数字。例如：50。
- 是否支持变更：不支持。

#### 插件配置

```toml
[tencentcloud]
enable = true
```

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: clb-nginx
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: TencentCloud-CLB
    networkConf:
      - name: ClbIds
        value: "lb-3ip9k5kr,lb-4ia8k0yh"
      - name: PortProtocols
        value: "80/TCP,7777/UDP"
      - name: MinPort
        value: "30000"
  gameServerTemplate:
    spec:
      containers:
        - image: nginx
          name: nginx
```

生成的 gameserver clb-nginx-0 networkStatus 字段如下所示：

```yaml
  networkStatus:
    createTime: "2025-06-09T12:28:39Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: 139.155.64.52
      ports:
      - name: "80"
        port: 30000
        protocol: TCP
    - ip: 139.155.64.52
      ports:
      - name: "7777"
        port: 30000
        protocol: UDP
    internalAddresses:
    - ip: 172.16.41.2
      ports:
      - name: "80"
        port: 80
        protocol: TCP
    - ip: 172.16.41.2
      ports:
      - name: "7777"
        port: 7777
        protocol: UDP
    lastTransitionTime: "2025-06-09T12:28:39Z"
    networkType: TencentCloud-CLB
```

---

### JdCloud-NLB

#### 插件名称

`JdCloud-NLB`

#### Cloud Provider

JdCloud

#### 插件说明

京东云容器服务支持在k8s中对NLB复用的机制，不同的svc可以使用同一个NLB的不同端口。由此，JdCloud-NLB network plugin将记录各NLB对应的端口分配情况，对于指定了网络类型为JdCloud-NLB，JdCloud-NLB网络插件将会自动分配一个端口并创建一个service对象，待检测到svc公网IP创建成功后，GameServer的网络变为Ready状态，该过程执行完成。

#### 网络参数

NlbIds
- 含义：填写nlb的id，可填写多个，需要先在【京东云】中创建好nlb。
- 填写格式：各个nlbId用,分割。例如：netlb-aaa,netlb-bbb,...
- 是否支持变更：是

PortProtocols
- 含义：pod暴露的端口及协议，支持填写多个端口/协议
- 填写格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：是

Fixed
- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：是

#### 插件配置

```toml
[jdcloud]
enable = true
[jdcloud.nlb]
#填写nlb可使用的空闲端口段，用于为pod分配外部接入端口，范围最大为200
max_port = 700
min_port = 500
```

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: nlb
  namespace: default
spec:
  replicas: 3
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: JdCloud-NLB
    networkConf:
      - name: NlbIds
        #Fill in Jdcloud Cloud LoadBalancer Id here
        value: netlb-xxxxx
      - name: PortProtocols
        #Fill in the exposed ports and their corresponding protocols here. 
        #If there are multiple ports, the format is as follows: {port1}/{protocol1},{port2}/{protocol2}...
        #If the protocol is not filled in, the default is TCP
        value: 80/TCP
      - name: AllocateLoadBalancerNodePorts
        # Whether the generated service is assigned nodeport.
        value: "true"
      - name: Fixed
        #Fill in here whether a fixed IP is required [optional] ; Default is false
        value: "false"
      - name: Annotations
        #Fill in the anno related to clb on the service
        #The format is as follows: {key1}:{value1},{key2}:{value2}...
        value: "key1:value1,key2:value2"
  gameServerTemplate: 
    spec:
      containers:
        - args:
          - /data/server/start.sh
          command:
          - /bin/bash
          image: gss-cn-north-1.jcr.service.jdcloud.com/gsshosting/pal:v1
          name: game-server
```
生成的 gameserver nlb-0 networkStatus 字段如下所示：

```yaml
networkStatus:
    createTime: "2024-11-04T08:00:20Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: xxx.xxx.xxx.xxx
      ports:
      - name: "8211"
        port: 531
        protocol: UDP
    internalAddresses:
    - ip: 10.0.0.95
      ports:
      - name: "8211"
        port: 8211
        protocol: UDP
    lastTransitionTime: "2024-11-04T08:00:20Z"
    networkType: JdCloud-NLB
```

---

### JdCloud-EIP

#### 插件名称

`JdCloud-EIP`

#### Cloud Provider

JdCloud

#### 插件说明

京东云容器服务支持在k8s中，让一个 pod 和弹性公网 IP 直接进行绑定，可以让 pod 直接与外部网络进行通信。
- 集群的网络插件使用 yunjian-CNI，不可使用 flannel 创建集群
- 弹性公网 IP 使用限制请具体参考京东云弹性公网 IP 产品文档
- 安装 EIP-Controller 组件
- 弹性公网 IP 不会随 POD 的销毁而删除

#### 网络参数

BandwidthConfigName
- 含义：弹性公网IP的带宽，单位为 Mbps，取值范围为 [1,1024]
- 填写格式：必须填整数，且不带单位
- 是否支持变更：是

ChargeTypeConfigName
- 含义：弹性公网IP的计费方式，取值：按量计费：postpaid_by_usage，包年包月：postpaid_by_duration
- 填写格式：字符串
- 是否支持变更：是

FixedEIPConfigName
- 含义：是否固定弹性公网IP。若是，即使pod删除重建，弹性公网IP也不会改变
- 填写格式："false" / "true"，字符串
- 是否支持变更：是

AssignEIPConfigName
- 含义：是否指定使用某个弹性公网IP，请填写 true，否则自动分配一个EIP
- 填写格式："false" / "true"，字符串

EIPIdConfigName
- 含义：若指定使用某个弹性公网IP，则必须填写弹性公网IP的ID，，组件会自动进行进行查询和绑定
- 填写格式：字符串，例如：fip-xxxxxxxx

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: eip
  namespace: default
spec:
  gameServerTemplate:
    spec:
      containers:
        - image: gss-cn-north-1.jcr.service.jdcloud.com/gsshosting/pal:v1
          name: game-server
  network:
    networkType: JdCloud-EIP
    networkConf:
      - name: "BandWidth"
        value: "10"
      - name: "ChargeType"
        value: postpaid_by_usage
      - name: "Fixed"
        value: "false"
  replicas: 3
```

生成的 gameserver eip-0 networkStatus 字段如下所示：

```yaml
networkStatus:
    createTime: "2024-11-04T10:53:14Z"
    currentNetworkState: Ready
    desiredNetworkState: Ready
    externalAddresses:
    - ip: xxx.xxx.xxx.xxx
    internalAddresses:
    - ip: 10.0.0.95
    lastTransitionTime: "2024-11-04T10:53:14Z"
    networkType: JdCloud-EIP
```

---

### HwCloud-Multi-ELBs

#### 插件名称

`HwCloud-Multi-ELBs`

#### Cloud Provider

HwCloud

#### 插件说明

HwCloud-Multi-ELBs 通过多个华为云 ELB 实例对外暴露同一个游戏服。OKG 为每个选中的 ELB 实例创建一个 Service。

#### 网络参数

ElbIdNames
- 含义：ELB 实例 ID 和名称，每个名称对应的实例数量需一致。
- 格式：`elbId1/name1,elbId2/name2`

PortProtocols
- 含义：Pod 暴露的端口及协议。
- 格式：`port1/protocol1,port2/protocol2`

Fixed
- 含义：同名 Pod 重建时保留 ELB 和端口映射。
- 格式：`true` 或 `false`，默认 `false`。

ExternalTrafficPolicyType
- 含义：生成的 Service 的外部流量策略。
- 格式：`Cluster`（默认）或 `Local`。

AllocateLoadBalancerNodePorts
- 含义：是否为 LoadBalancer Service 分配 NodePort。
- 格式：`true` 或 `false`，默认 `false`。

AllocatePolicy
- 含义：为新的端口分配选择 ELB 实例组。
- 格式：`default` 选择首个空闲端口足够的组，`balanced` 选择空闲端口最多的组。默认 `default`。

ElbClass
- 含义：传给华为云 CCM 的 ELB 类型。
- 格式：字符串，默认 `performance`（独享型 ELB）。

ReadinessGate
- 含义：为 Pod 添加 ELB 后端健康状态的就绪门控。适用于 CCE Turbo 直通独享型 ELB 的场景。
- 格式：`true` 或 `false`，默认 `false`。

LBHealthCheckFlag
- 含义：是否开启 ELB 健康检查。
- 格式：`on`（默认）或 `off`。

LBHealthCheckConfig
- 含义：在 LBHealthCheckFlag 为 on 时使用的健康检查配置。每项的 `pod_target_port` 必须匹配 `PortProtocols` 中的端口和协议，OKG 会将其转换为分配到的 Service 端口。
- 格式：JSON 数组字符串，例如 `[{"pod_target_port":"TCP:7777","protocol":"tcp"}]`。

UserDefine
- 含义：附加到 Service 的华为云 CCM 注解。OKG 会跳过受保护的注解键。
- 格式：JSON 对象字符串，键和值均为字符串。

#### 插件配置

启用华为云时，在 `kruise-game-manager-config` 中将 `[hwcloud]` 下的 `enable` 设为 `true`，然后重启控制器。升级自定义 `config.toml` 时，请保留 `[hwcloud.elb]` 并配置以下两个 CCE 端口范围。即使只用一种 ELB 插件，控制器也会校验全部三个范围。

```toml
[hwcloud.cce.elb]
min_port = 32768
max_port = 65535
block_ports = []

[hwcloud.cce.multi-elb]
min_port = 32700
max_port = 65535
block_ports = []
```

#### 示例说明

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: game
spec:
  replicas: 1
  gameServerTemplate:
    spec:
      containers:
        - name: game
          image: example.com/game:v1
  network:
    networkType: HwCloud-Multi-ELBs
    networkConf:
      - name: ElbIdNames
        value: "elb-aaa/line-a,elb-bbb/line-b"
      - name: PortProtocols
        value: "7777/UDP"
```

### HwCloud-ELB

#### Plugin name

`HwCloud-ELB`

#### Cloud Provider

HwCloud

#### Plugin description
- HwCloud-ELB 使用华为云负载均衡器（ELB）作为对外服务的承载实体，在此模式下，不同游戏服使用 ELB 的不同端口对外暴露，此时 ELB 只做转发，并未均衡流量。
- 该插件同时支持华为云 EIP（弹性公网IP）访问，提供灵活的公网IP分配和绑定能力。
- 需安装https://github.com/kubernetes-sigs/cloud-provider-huaweicloud。
- 是否支持网络隔离：是。

#### Network parameters


ElbIds
- 含义: elb 的ID, 可填写多个 (必须至少1)
- 填写格式: 例如 "lb-9zeo7prq1m25ctpfrw1m7,lb-bp1qz7h50yd3w58h2f8je"
- 是否支持变更：支持，只追加

PortProtocols
- 含义：pod暴露的端口及协议，支持填写多个端口/协议。
- 格式：port1/protocol1,port2/protocol2,...（协议需大写）
- 是否支持变更：支持。

Fixed
- 含义：是否固定访问IP/端口。若是，即使pod删除重建，网络内外映射关系不会改变
- 填写格式：false / true
- 是否支持变更：支持

AllowNotReadyContainers
- 含义：在容器原地升级时允许不断流的对应容器名称，可填写多个
- 格式：containerName_0, containerName_1,... 例如：sidecar
- 是否支持变更：在原地升级过程中不可变更。

ExternalTrafficPolicyType
- 含义：Service LB 是否只转发给本地实例。若是Local， 创建Local类型Service, 配合cloud-manager只配置对应Node，可以保留客户端源IP地址
- 填写格式: Local/Cluster 默认Cluster
- 是否支持变更：不支持。跟是否固定IP/端口有关系，建议不更改

LB config parameters consistent with huawei cloud ccm https://github.com/kubernetes-sigs/cloud-provider-huaweicloud/blob/master/docs/usage-guide.md

LBHealthCheckFlag
- 含义：是否开启健康检查
- 填写格式: on 或者 off。默认 on
- 是否支持变更：支持

LBHealthCheckOption
- 含义：健康检查的配置信息
- 填写格式: json 字符串。默认空
- 是否支持变更：支持

ElbClass
- 含义：elb 类型
- 填写格式: 独享（dedicated）或者 共享（shared）默认 dedicated
- 是否支持变更：不支持

ElbConnLimit
- 含义：共享型LB的连接限制数
- 填写格式: -1 到 2147483647。默认-1 不限制
- 是否支持变更：不支持

ElbLbAlgorithm
- 含义：RS 的 LB 算法
- 填写格式:  ROUND_ROBIN,LEAST_CONNECTIONS,SOURCE_IP default ROUND_ROBIN
- 是否支持变更： 支持

ElbSessionAffinityFlag
- 含义：是否开启session亲和
- 填写格式: on 或者 off 默认 off
- 是否支持变更：不支持

ElbSessionAffinityOption
- 含义：session亲和的超时配置
- 填写格式: json 字符串
- 是否支持变更：支持

ElbTransparentClientIP
- 含义：是否透传源IP
- 填写格式: true 或者 false 默认 false
- 是否支持变更：支持

ElbXForwardedHost
- 含义：是否重写X-Forwarded-Host头
- 填写格式: true 或者 false 默认 false
- 是否支持变更：支持

ElbIdleTimeout
- 含义：rs 的空闲超时时间，最后会彻底删除
- 填写格式: 0 到 4000，默认不设置使用LB的默认配置
- 是否支持变更：支持

ElbRequestTimeout
- 含义：http，https请求超时时间
- 填写格式: 1 到 300，默认不设置使用LB的默认配置
- 是否支持变更：支持

ElbResponseTimeout
- 含义：http，https响应超时时间
- 填写格式: 1 到 300，默认不设置使用LB的默认配置
- 是否支持变更：支持

#### Plugin configuration

```
[hwcloud]
enable = true
[hwcloud.elb]
max_port = 700
min_port = 500
block_ports = []
```

## 网络隔离

考虑以下场景，如：

- 游戏服发生重大异常，需要避免玩家连入
- 版本更新前，切断玩家网络连接
- 其他临时有关服的需求，待运维处理后再次开服

相对直接将游戏服Pod删除的方式，在接入层进行网络隔离是更简便、轻量的操作，可以保留Pod与GameServer元数据信息，无需重建，提高再开服效率。

### 使用方法

GameServer.Spec 具有 NetworkDisabled 字段。 GameServerSet部署生成的GameServers，其默认的 NetworkDisabled 为 false，意味着游戏服部署时都不会设置网络隔离。

当游戏服具有网络隔离的需求时，可以通过 手动(kubectl/K8s API) / 自定义服务质量 的方式设置 GameServer.Spec.NetworkDisabled 为 true，则开始进行网络隔离；置为false时，再恢复网络。

需要注意的是，网络隔离功能由各个网络插件提供，需要用户在使用网络插件的时候查阅对应插件是否支持网络隔离功能。

## 获取网络信息

GameServer Network Status可以通过两种方式获取

### k8s API
调用K8s API，获取GameServer对象。该方式适用于中心组件，通常在匹配服务获取游戏服网络信息，用于路由选择等。

### DownwardAPI
通过DownwardAPI，将网络信息下沉至业务容器中，供游戏服业务容器使用

该方法的示例如下:

```yaml
apiVersion: game.kruise.io/v1alpha1
kind: GameServerSet
metadata:
  name: gs-slb
  namespace: default
spec:
  replicas: 1
  updateStrategy:
    rollingUpdate:
      podUpdatePolicy: InPlaceIfPossible
  network:
    networkType: AlibabaCloud-SLB
    networkConf:
    - name: SlbIds
      value: "xxx"
    - name: PortProtocols
      value: "xxx"
    - name: Fixed
      value: "true"
  gameServerTemplate:
    spec:
      containers:
        - image: registry.cn-hangzhou.aliyuncs.com/gs-demo/gameserver:network
          name: gameserver
          volumeMounts:
            - name: podinfo
              mountPath: /etc/podinfo
      volumes:
        - name: podinfo
          downwardAPI:
            items:
              - path: "network"
                fieldRef:
                  fieldPath: metadata.annotations['game.kruise.io/network-status']
```

字段说明:
- 在对应container字段中声明 volumeMounts，定义访问路径，此例中为 /etc/podinfo
- 在 gameServerTemplate.spec 里声明downwardAPI，文件名设置为 “network“，并指定使用 “game.kruise.io/network-status” 该annotation。注意annotation的key要使用单引号''，双引号pod将创建失败。

业务pod及容器创建成功后，在对应的/etc/podinfo路径下存在 network 文件，其中记录了序列化后的网络信息，该信息可通过json解码成对应structure，在程序获取相应字段使用。解码的sample如下（golang版本）

```go
package demo
import (
	"encoding/json"
	"github.com/openkruise/kruise-game/apis/v1alpha1"
    "os"
)

func getNetwork()  {
	network, err := os.ReadFile("/etc/podinfo/network")
	if err != nil {
		return
	}
	
	networkStatus := &v1alpha1.NetworkStatus{}

	err = json.Unmarshal(network, networkStatus)
	if err != nil {
		return
	}
	
	// 访问networkStatus各个字段
}

```

在获取网络信息时，可能面临着网络状态未准备好的情况，可以在程序中加入一个循环，持续检测网络状态，直至网络状态为Ready后获取网络信息数据。以下是相应的shell脚本。

```shell
# 初始化JSON字符串为空
json=''

# 循环直到拿到数据
while [ -z "$json" ]; do
    # 从文件中读取JSON字符串
    json=$(cat /etc/podinfo/network)

    # 检查currentNetworkState是否为Ready
    currentNetworkState=$(echo $json | jq -r '.currentNetworkState')
    if [ "$currentNetworkState" != "Ready" ]; then
        echo "currentNetworkState is not Ready, sleeping 1 second..."
        sleep 1
        json=''
    fi
done

# 解析externalAddresses的ip和port
echo "externalAddresses:"
ip=$(echo $json | jq -r '.externalAddresses[0].ip')
port=$(echo $json | jq -r '.externalAddresses[0].ports[0].port')
echo " IP: $ip, Port: $port"
```

## FAQ

Q: 如何更改网络插件配置?

A: 可以通过编辑kruise-game-system命名空间下的configmap对默认参数进行更改。更改后重建kruise-game-manager，使配置生效。建议集群游戏服已使用OKG网络插件的情况下不轻易更改相应配置，应提前做好合理的网络规划。
