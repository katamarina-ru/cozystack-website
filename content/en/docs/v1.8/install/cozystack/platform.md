---
title: "Установка Cozystack как платформы"
linkTitle: "Как платформа"
description: "Установите Cozystack как готовую к использованию платформу, где все компоненты управляются автоматически."
weight: 10
---

**Третий шаг** развертывания кластера Cozystack — установка Cozystack в кластер Kubernetes, ранее установленный и настроенный на узлах Talos Linux.
Предварительное условие для этого шага — [установленный кластер Kubernetes]({{% ref "/docs/v1.8/install/kubernetes" %}}).

Если вы устанавливаете Cozystack впервые, рекомендуем начать с [руководства по Cozystack]({{% ref "/docs/v1.8/getting-started" %}}).

Чтобы спланировать production-ready установку, следуйте руководству ниже.
По структуре оно повторяет tutorial, но содержит гораздо больше деталей и объясняет разные варианты установки.

## 1. Установка Cozystack Operator

Установите Cozystack operator с помощью Helm из OCI registry:

```bash
helm upgrade --install cozystack oci://ghcr.io/cozystack/cozystack/cozy-installer \
  --version X.Y.Z \
  --namespace cozy-system \
  --create-namespace
```

Замените `X.Y.Z` на нужную версию Cozystack.
Доступные версии можно найти на [странице релизов Cozystack](https://github.com/cozystack/cozystack/releases).

Эта команда устанавливает operator, CRD и создает ресурс `PackageSource`.

### Установка на ОС без Talos

По умолчанию Cozystack operator настроен на использование функции [KubePrism](https://www.talos.dev/{{< version-pin "talos_minor" >}}/kubernetes-guides/configuration/kubeprism/)
из Talos Linux, которая позволяет обращаться к Kubernetes API через локальный адрес на узле.

Если вы устанавливаете Cozystack не на Talos Linux, укажите variant operator во время установки:

```bash
helm upgrade --install cozystack oci://ghcr.io/cozystack/cozystack/cozy-installer \
  --version X.Y.Z \
  --namespace cozy-system \
  --create-namespace \
  --set cozystackOperator.variant=generic \
  --set cozystack.apiServerHost=<YOUR_API_SERVER_IP> \
  --set cozystack.apiServerPort=6443
```

Замените `<YOUR_API_SERVER_IP>` на внутренний IP-адрес вашего Kubernetes API server (только IP, без протокола и порта).

Полное руководство по развертыванию Cozystack на generic-дистрибутивах Kubernetes см. в разделе [Развертывание Cozystack на Generic Kubernetes]({{% ref "/docs/v1.8/install/kubernetes/generic" %}}).

## 2. Описание и применение Platform Package

После запуска operator следующий шаг — описать Platform Package и применить его.
Platform Package — это ресурс `Package`, который определяет [variant Cozystack]({{% ref "/docs/v1.8/operations/configuration/variants" %}}), [настройки компонентов]({{% ref "/docs/v1.8/operations/configuration/components" %}}),
ключевые сетевые настройки, опубликованные сервисы и другие параметры.

Конфигурацию Cozystack можно обновлять после установки.
Однако некоторые значения, показанные ниже, обязательны для установки.

Ниже минимальный пример **cozystack-platform.yaml**:

```yaml
apiVersion: cozystack.io/v1alpha1
kind: Package
metadata:
  name: cozystack.cozystack-platform
spec:
  variant: isp-full
  components:
    platform:
      values:
        publishing:
          host: "example.org"
          apiServerEndpoint: "https://api.example.org:443"
          exposedServices:
            - dashboard
            - api
        networking:
          podCIDR: "10.244.0.0/16"
          podGateway: "10.244.0.1"
          serviceCIDR: "10.96.0.0/16"
          joinCIDR: "100.64.0.0/16"
```

{{% alert color="info" %}}
Имя Package **должно** быть `cozystack.cozystack-platform`, чтобы совпадать с PackageSource, созданным installer.
Проверить доступные PackageSources можно командой `kubectl get packagesource`.
{{% /alert %}}

### 2.1. Выбор variant

Состав Cozystack определяется variant.
Variant `isp-full` — самый полный: он охватывает все уровни от оборудования до managed applications.
Выбирайте его, если развертываете Cozystack на bare metal или ВМ и хотите использовать все возможности платформы.

Если вы развертываете Cozystack в предоставленном Kubernetes-кластере или хотите развернуть только Kubernetes-кластер без сервисов,
см. [обзор и сравнение variants]({{% ref "/docs/v1.8/operations/configuration/variants" %}}).

### 2.2. Тонкая настройка компонентов

Можно добавить дополнительные компоненты или убрать компоненты, включенные по умолчанию.
См. [справочник components]({{% ref "/docs/v1.8/operations/configuration/components" %}}).

Если вы развертываете платформу на ВМ или выделенных серверах облачного провайдера, скорее всего, нужно отключить MetalLB и
включить специфичный для провайдера load balancer либо использовать другую сетевую конфигурацию.
См. раздел [установка у конкретных провайдеров]({{% ref "/docs/v1.8/install/providers" %}}).
В нем может быть полное руководство для вашего провайдера, которое можно использовать для развертывания production-ready кластера.

### 2.3. Описание сетевой конфигурации

### 2.3. Choose a Storage Backend

Cozystack runs one of two storage control planes. Both are driven by the same CSI driver and expose the same StorageClasses, so the choice does not change how workloads request volumes, only what manages them underneath.

{{< tabs name="storage_backend" sync="storage-backend" >}}
{{% tab name="LINSTOR" %}}
The default, and the backend every existing cluster runs. Nothing needs to be set: omitting `storage` selects it.

```yaml
spec:
  components:
    platform:
      values:
        storage:
          backend: linstor
```
{{% /tab %}}
{{% tab name="Blockstor" %}}
Experimental. A LINSTOR-API-compatible control plane whose state is plain Kubernetes custom resources you can read with `kubectl`. It needs Cozystack v1.8.0 or later.

```yaml
spec:
  components:
    platform:
      values:
        storage:
          backend: blockstor
```
{{% /tab %}}
{{< /tabs >}}

{{% alert color="warning" %}}
Blockstor is **experimental**. Use it on clusters where you can tolerate storage-layer problems, and prefer LINSTOR for production until this notice is removed.
{{% /alert %}}

An unrecognised value fails the render rather than falling back to a default, so a typo cannot quietly deploy the storage control plane you did not ask for.

To move an existing cluster from LINSTOR to Blockstor, see [Migrating from LINSTOR to Blockstor]({{% ref "/docs/v1.8/storage/blockstor-migration" %}}). Do not simply flip this value on a cluster that already holds data: the switch installs a new control plane that knows nothing about the existing volumes. The platform refuses to change the backend of a running cluster unless `storage.acknowledgeBackendChange` names the new one, and a cluster with LINSTOR volumes moves only through `storage.blockstorMigration`, in the order the migration guide gives.

### 2.4. Define Network Configuration

В следующем разделе приведены разумные значения по умолчанию.
Проверьте, что они совпадают с настройками узлов Talos, которые вы использовали на предыдущих шагах.
Если вы использовали Talm для установки Kubernetes, значения должны совпадать.

```yaml
networking:
  podCIDR: "10.244.0.0/16"
  podGateway: "10.244.0.1"
  serviceCIDR: "10.96.0.0/16"
  joinCIDR: "100.64.0.0/16"
```

{{% alert color="info" %}}
Cozystack по умолчанию собирает анонимную статистику использования. Подробнее о том, какие данные собираются и как отказаться от сбора, см. в [документации по Telemetry]({{% ref "/docs/v1.8/operations/configuration/telemetry" %}}).
{{% /alert %}}

### 2.5. Apply Platform Package

Когда конфигурационный файл будет готов, примените его:

```bash
kubectl apply -f cozystack-platform.yaml
```

Во время установки можно отслеживать логи operator:

```bash
kubectl logs -n cozy-system deploy/cozystack-operator -f
```

Подождите некоторое время, затем проверьте состояние установки:

```bash
kubectl get hr -A
```

Дождитесь, пока все releases перейдут в состояние `Ready`:

```console
NAMESPACE                        NAME                        AGE    READY   STATUS
cozy-cert-manager                cert-manager                4m1s   True    Release reconciliation succeeded
cozy-cert-manager                cert-manager-issuers        4m1s   True    Release reconciliation succeeded
cozy-cilium                      cilium                      4m1s   True    Release reconciliation succeeded
cozy-cluster-api                 capi-operator               4m1s   True    Release reconciliation succeeded
cozy-cluster-api                 capi-providers              4m1s   True    Release reconciliation succeeded
cozy-dashboard                   dashboard                   4m1s   True    Release reconciliation succeeded
cozy-grafana-operator            grafana-operator            4m1s   True    Release reconciliation succeeded
cozy-kamaji                      kamaji                      4m1s   True    Release reconciliation succeeded
cozy-kubeovn                     kubeovn                     4m1s   True    Release reconciliation succeeded
cozy-kubevirt-cdi                kubevirt-cdi                4m1s   True    Release reconciliation succeeded
cozy-kubevirt-cdi                kubevirt-cdi-operator       4m1s   True    Release reconciliation succeeded
cozy-kubevirt                    kubevirt                    4m1s   True    Release reconciliation succeeded
cozy-kubevirt                    kubevirt-operator           4m1s   True    Release reconciliation succeeded
cozy-linstor                     linstor                     4m1s   True    Release reconciliation succeeded
cozy-linstor                     piraeus-operator            4m1s   True    Release reconciliation succeeded
cozy-mariadb-operator            mariadb-operator            4m1s   True    Release reconciliation succeeded
cozy-metallb                     metallb                     4m1s   True    Release reconciliation succeeded
cozy-monitoring                  monitoring                  4m1s   True    Release reconciliation succeeded
cozy-postgres-operator           postgres-operator           4m1s   True    Release reconciliation succeeded
cozy-rabbitmq-operator           rabbitmq-operator           4m1s   True    Release reconciliation succeeded
cozy-redis-operator              redis-operator              4m1s   True    Release reconciliation succeeded
cozy-telepresence                telepresence                4m1s   True    Release reconciliation succeeded
cozy-victoria-metrics-operator   victoria-metrics-operator   4m1s   True    Release reconciliation succeeded
tenant-root                      tenant-root                 4m1s   True    Release reconciliation succeeded
```

### Разделение узлов Control Plane и Worker

Обычно Cozystack требует как минимум три worker-узла для запуска workload'ов в HA mode. В компонентах
Cozystack нет tolerations, которые позволили бы им запускаться на узлах control plane.

Однако для тестирования часто используется всего три узла. Либо у вас могут быть только крупные аппаратные узлы, и вы
хотите использовать их одновременно для control-plane и worker workload'ов. В этом случае нужно удалить control-plane taint
с узлов.

Пример удаления control-plane taint с узлов:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

## 3. Configure Storage

Kubernetes needs a storage subsystem to provide persistent volumes to applications, but it doesn't include one of its own.
Cozystack provides [LINSTOR](https://github.com/LINBIT/linstor-server) as a storage subsystem, and [Blockstor](https://github.com/cozystack/blockstor) as an experimental alternative.

In the following steps, we'll access the storage interface, create storage pools, and define storage classes.

На следующих шагах мы получим доступ к интерфейсу LINSTOR, создадим storage pools и определим storage classes.
Both backends speak the same command grammar, so the steps below differ only in which client you run. The backend tabs on this page are linked: pick one in [step 2.3](#23-choose-a-storage-backend) or in any step below, and the rest switch with it.


### 3.1. Проверка устройств хранения

{{< tabs name="devices_client" sync="storage-backend" >}}
{{% tab name="LINSTOR" %}}
The client lives inside the controller pod, so reach it with an alias:

```bash
alias linstor='kubectl exec -n cozy-linstor deploy/linstor-controller -- linstor'
```

List your nodes and check their readiness:

```bash
linstor node list
```

```console
+-------------------------------------------------------+
| Node | NodeType  | Addresses                 | State  |
|=======================================================|
| srv1 | SATELLITE | 192.168.100.11:3367 (SSL) | Online |
| srv2 | SATELLITE | 192.168.100.12:3367 (SSL) | Online |
| srv3 | SATELLITE | 192.168.100.13:3367 (SSL) | Online |
+-------------------------------------------------------+
```

List available empty devices:

```bash
linstor physical-storage list
```

```console
+--------------------------------------------+
| Size         | Rotational | Nodes          |
|============================================|
| 107374182400 | True       | srv3[/dev/sdb] |
|              |            | srv1[/dev/sdb] |
|              |            | srv2[/dev/sdb] |
+--------------------------------------------+
```
{{% /tab %}}
{{% tab name="Blockstor" %}}
`blockstor` is a standalone client that talks to the Kubernetes API directly, so there is no controller pod to exec into and no alias to set: it reads your kubeconfig the way `kubectl` does. Download the binary for your platform from a [Blockstor release](https://github.com/cozystack/blockstor/releases) of the version your Cozystack release deploys. The command grammar is LINSTOR's, short forms included. Under Cozystack, Blockstor runs in `cozy-linstor`, so set `export BLOCKSTOR_NAMESPACE=cozy-linstor` for the commands that read its Secrets, such as `blockstor encryption`.
### 3.2. Создание Storage Pools

1. Создайте storage pools с помощью ZFS или LVM.
Check the client reaches the cluster:

```bash
blockstor controller version
```

List your nodes and check their readiness:

```bash
blockstor node list
```

```console
+-------+-----------+--------------+--------+
| Node  | NodeType  | Addresses    | State  |
+=======+===========+==============+========+
| srv1  | SATELLITE | 10.20.0.11   | ONLINE |
| srv2  | SATELLITE | 10.20.0.12   | ONLINE |
| srv3  | SATELLITE | 10.20.0.13   | ONLINE |
+-------+-----------+--------------+--------+
```

List available empty devices:

```bash
blockstor physical-storage list
```
{{% /tab %}}
{{< /tabs >}}

### 3.2. Create Storage Pools

Create storage pools using ZFS or LVM. The same commands restore a pool after a node reset.

{{< tabs name="pools_client" sync="storage-backend" >}}
{{% tab name="LINSTOR" %}}
**ZFS:**

```bash
linstor ps cdp zfs srv1 /dev/sdb --pool-name data --storage-pool data
linstor ps cdp zfs srv2 /dev/sdb --pool-name data --storage-pool data
linstor ps cdp zfs srv3 /dev/sdb --pool-name data --storage-pool data
```

It is [recommended](https://github.com/LINBIT/linstor-server/issues/463#issuecomment-3401472020) to set `failmode=continue` on ZFS storage pools, so DRBD handles a disk failure rather than ZFS:

```bash
kubectl exec -ti -n cozy-linstor ds/linstor-satellite.srv1 -- zpool set failmode=continue data
kubectl exec -ti -n cozy-linstor ds/linstor-satellite.srv2 -- zpool set failmode=continue data
kubectl exec -ti -n cozy-linstor ds/linstor-satellite.srv3 -- zpool set failmode=continue data
```

**LVM:**

```bash
linstor ps cdp lvm srv1 /dev/sdb --pool-name data --storage-pool data
linstor ps cdp lvm srv2 /dev/sdb --pool-name data --storage-pool data
linstor ps cdp lvm srv3 /dev/sdb --pool-name data --storage-pool data
```

**Restore after a node reset:**

```bash
for node in $(kubectl get nodes --no-headers -o custom-columns=":metadata.name"); do
  echo "linstor storage-pool create zfs $node data data"
done
```

Check the result:

```bash
linstor sp l
```

```console
+-------------------------------------------------------------------------------------------------------+
| StoragePool          | Node | Driver   | PoolName | FreeCapacity | TotalCapacity | CanSnapshots | State |
|=======================================================================================================|
| DfltDisklessStorPool | srv1 | DISKLESS |          |              |               | False        | Ok    |
| data                 | srv1 | ZFS      | data     |    96.41 GiB |     99.50 GiB | True         | Ok    |
+-------------------------------------------------------------------------------------------------------+
```
{{% /tab %}}
{{% tab name="Blockstor" %}}
**ZFS:**

```bash
blockstor ps cdp zfs srv1 /dev/sdb --pool-name data --storage-pool data
blockstor ps cdp zfs srv2 /dev/sdb --pool-name data --storage-pool data
blockstor ps cdp zfs srv3 /dev/sdb --pool-name data --storage-pool data
```

Set `failmode=continue` for the same reason as on LINSTOR. The satellite carries the ZFS tooling:

```bash
kubectl exec -ti -n cozy-linstor <blockstor-satellite-pod> -- zpool set failmode=continue data
```

**LVM:**

```bash
blockstor ps cdp lvm srv1 /dev/sdb --pool-name data --storage-pool data
blockstor ps cdp lvm srv2 /dev/sdb --pool-name data --storage-pool data
blockstor ps cdp lvm srv3 /dev/sdb --pool-name data --storage-pool data
```

**Restore after a node reset:**

```bash
for node in $(kubectl get nodes --no-headers -o custom-columns=":metadata.name"); do
  echo "blockstor storage-pool create zfs $node data data"
done
```

Check the result:

```bash
blockstor sp l
```

```console
+----------------------+-------+----------+----------+--------------+---------------+--------------+-------+
| StoragePool          | Node  | Driver   | PoolName | FreeCapacity | TotalCapacity | CanSnapshots | State |
+======================+=======+==========+==========+==============+===============+==============+=======+
| DfltDisklessStorPool | srv1  | DISKLESS |          |              |               | False        | Ok    |
| data                 | srv1  | ZFS_THIN | data     | 237.80 GiB   | 254 GiB       | True         | Ok    |
+----------------------+-------+----------+----------+--------------+---------------+--------------+-------+
```
{{% /tab %}}
{{< /tabs >}}

### 3.3. Create Storage Classes

Create storage classes, one of which should be the default class.


1.  Create a file with storage class definitions.
    Below is a sane default example providing two classes: `local` (default) and `replicated`.

    **storageclasses.yaml:**

    ```yaml
    ---
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: local
      annotations:
        storageclass.kubernetes.io/is-default-class: "true"
    provisioner: linstor.csi.linbit.com
    parameters:
      linstor.csi.linbit.com/storagePool: "data"
      linstor.csi.linbit.com/layerList: "storage"
      linstor.csi.linbit.com/allowRemoteVolumeAccess: "false"
    volumeBindingMode: WaitForFirstConsumer
    allowVolumeExpansion: true
    ---
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: replicated
    provisioner: linstor.csi.linbit.com
    parameters:
      linstor.csi.linbit.com/storagePool: "data"
      linstor.csi.linbit.com/autoPlace: "3"
      linstor.csi.linbit.com/layerList: "drbd storage"
      linstor.csi.linbit.com/allowRemoteVolumeAccess: "true"
      property.linstor.csi.linbit.com/DrbdOptions/auto-quorum: suspend-io
      property.linstor.csi.linbit.com/DrbdOptions/Resource/on-no-data-accessible: suspend-io
      property.linstor.csi.linbit.com/DrbdOptions/Resource/on-suspended-primary-outdated: force-secondary
      property.linstor.csi.linbit.com/DrbdOptions/Net/rr-conflict: retry-connect
    volumeBindingMode: Immediate
    allowVolumeExpansion: true
    ```

    The `replicated` class requires DRBD: `layerList: "drbd storage"` is served by the DRBD layer inside the LINSTOR satellite, so it works only where the `drbd` kernel module is loadable and each node has its own kernel. On Talos nodes that cannot provide that, such as nodes running as containers on a shared kernel, install the `linstor` package with `drbd.enabled: false` (without it the satellite pod never becomes Ready, LINSTOR registers no nodes at all and every PVC stays Pending) and omit `replicated` from this file. The flag works on Talos only, the chart refuses it on other distributions. There the DRBD module has to be loadable on the host, support for other substrates is tracked in [cozystack/cozystack#4092](https://github.com/cozystack/cozystack/issues/4092). What remains is `local`: storage-only volumes, pinned to the node that provisioned them, kept in a single copy with no replication and no remote access.

1.  Apply the storage class configuration

    ```bash
    kubectl apply -f storageclasses.yaml
    ```

1.  Check that the storage classes were successfully created:

    ```bash
    kubectl get storageclasses
    ```

    Пример вывода:

    ```console
    NAME              PROVISIONER              RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
    local (default)   linstor.csi.linbit.com   Delete          WaitForFirstConsumer   true                   11m
    replicated        linstor.csi.linbit.com   Delete          Immediate              true                   11m
    ```



## 4. Configure Networking

Next, we will configure how the Cozystack cluster can be accessed.
This step has two options depending on your available infrastructure:

### 3.3. Создание Storage Classes
-   For your own bare metal or self-hosted VMs, choose the MetalLB option.
    MetalLB is Cozystack's default load balancer.
-   For VMs and dedicated servers from cloud providers, choose the public IP setup.
    [Most cloud providers don't support MetalLB](https://metallb.universe.tf/installation/clouds/).

    Check out the [provider-specific installation]({{% ref "/docs/v1.8/install/providers" %}}) section.
    It may have instructions for your provider, which you can use to deploy a production-ready cluster.

If the root tenant is to run without its own ingress, set `ingress.rootEnabled: false` in the Platform Package, as the [Platform Package reference]({{% ref "/docs/v1.8/operations/configuration/platform-package" %}}) describes, and leave out `"ingress": true` from every `Tenant/root` patch below: at the end of 4.a or 4.b and in 5.1. With the default `true` and no ingress on the root tenant, SeaweedFS in `tenant-root` waits for an ingress-nginx that never comes up.

### 4.a MetalLB Setup

Cozystack has three types of IP addresses used:

-   Node IPs: persistent and valid only within the cluster.
-   Virtual floating IP: used to access one of the nodes in the cluster and valid only within the cluster.
-   External access IPs: used by LoadBalancers to expose services outside the cluster.

Services with external IPs may be exposed in two modes: L2 and BGP.
L2 mode is a simple one, but requires that nodes belong to a single L2 domain, and does not load-balance well.
BGP has more complicated setup -- you need BGP peers ready to accept announces, but gives the ability to make proper load-balancing, and provides more options for choosing IP address ranges.

Select a range of unused IPs for the services, here will use the `192.168.100.200-192.168.100.250` range.
If you use L2 mode, these IPs should either be from the same network as the nodes, or have all necessary routes to them.

For BGP mode, you will also need BGP peer IP addresses and local and remote AS numbers. Here we will use `192.168.20.254` as peer IP, and AS numbers 65000 and 65001 as local and remote.

Create and apply a file describing an address pool.

**metallb-ip-address-pool.yml**
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: cozystack
  namespace: cozy-metallb
spec:
  addresses:
    # used to expose services outside the cluster
    - 192.168.100.200-192.168.100.250
  autoAssign: true
  avoidBuggyIPs: false
```

```bash
kubectl apply -f metallb-ip-address-pool.yml
```

Create and apply resources needed for an L2 or a BGP advertisement.

{{< tabs name="metallb_announce" >}}
{{% tab name="L2 mode" %}}
L2Advertisement uses the name of the IPAddressPool resource we created previously.

**metallb-l2-advertisement.yml**
```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: cozystack
  namespace: cozy-metallb
spec:
  ipAddressPools:
    - cozystack
```
## 4. Настройка сети
<br/>
Далее настроим доступ к кластеру Cozystack.
На этом шаге есть два варианта в зависимости от доступной инфраструктуры:

Apply changes.

```bash
kubectl apply -f metallb-l2-advertisement.yml
```
{{% /tab %}}
{{% tab name="BGP mode" %}}
First, create a separate BGPPeer resource for **each** peer.

**metallb-bgp-peer.yml**
```yaml
apiVersion: metallb.io/v1beta2
kind: BGPPeer
metadata:
  name: peer1
  namespace: cozy-metallb
spec:
  myASN: 65000
  peerASN: 65001
  peerAddress: 192.168.20.254
```
<br/>

Next, create a single BGPAdvertisement resource.

**metallb-bgp-advertisement.yml**
```yaml
apiVersion: metallb.io/v1beta1
kind: BGPAdvertisement
metadata:
  name: cozystack
  namespace: cozy-metallb
spec:

  ipAddressPools:
  - cozystack
```
<br/>
Apply changes.

```bash
kubectl apply -f metallb-bgp-peer.yml
kubectl apply -f metallb-bgp-advertisement.yml
```
{{% /tab %}}
{{< /tabs >}}
<br/>

Now that MetalLB is configured, enable `ingress` in the `tenant-root`:

```bash
kubectl patch -n tenant-root tenants.apps.cozystack.io root --type=merge -p '
{"spec":{
  "ingress": true
}}'
```

To confirm successful configuration, check the HelmReleases `ingress` and `ingress-nginx-system`:


```bash
kubectl -n tenant-root get hr ingress ingress-nginx-system
```

Example of correct output:
```console
NAME                   AGE   READY   STATUS
ingress                47m   True    Helm upgrade succeeded for release tenant-root/ingress.v3 with chart ingress@1.8.0
ingress-nginx-system   47m   True    Helm upgrade succeeded for release tenant-root/ingress-nginx-system.v2 with chart cozy-ingress-nginx@0.35.1
```


Next, check the state of service `root-ingress-controller`:

```bash
kubectl -n tenant-root get svc root-ingress-controller
```


The service should be deployed as `TYPE: LoadBalancer` and have correct external IP:

```console
NAME                      TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)          AGE
root-ingress-controller   LoadBalancer   10.96.91.83     192.168.100.200   80/TCP,443/TCP   48m

```

### 4.b. Node Public IP Setup

If your cloud provider does not support MetalLB, you can expose ingress controller using external IPs on your nodes.

If public IPs are attached directly to nodes, specify them.
If public IPs are provided with a 1:1 NAT, as some clouds do, use IP addresses of **external** network interfaces.

Here we will use `192.168.100.11`, `192.168.100.12`, and `192.168.100.13`.


First, patch the Platform Package with IPs to expose:

```bash
kubectl patch packages.cozystack.io cozystack.cozystack-platform --type=merge -p '{
  "spec": {

    "components": {
      "platform": {
        "values": {
          "publishing": {
            "externalIPs": [
              "192.168.100.11",
              "192.168.100.12",
              "192.168.100.13"
            ]
          }

        }
      }
    }
  }
}'
```


Затем включите `ingress` для root tenant:

```bash
kubectl patch -n tenant-root tenants.apps.cozystack.io root --type=merge -p '{
  "spec":{
    "ingress": true
  }
}'
```

После этого Ingress будет доступен на указанных IP.
Проверьте это следующим образом:

```bash
kubectl get svc -n tenant-root root-ingress-controller
```

Сервис должен быть развернут как `TYPE: ClusterIP` и иметь полный диапазон external IP:

```console
NAME                     TYPE       CLUSTER-IP   EXTERNAL-IP                                   PORT(S)         AGE
root-ingress-controller  ClusterIP  10.96.91.83  192.168.100.11,192.168.100.12,192.168.100.13  80/TCP,443/TCP  48m
```

## 5. Завершение установки

### 5.1. Настройка сервисов Root Tenant

Enable `ingress` and `monitoring` for the root tenant:

```bash
kubectl patch -n tenant-root tenants.apps.cozystack.io root --type=merge -p '
{"spec":{
  "ingress": true,
  "monitoring": true
}}'
```

With `ingress.rootEnabled: false`, drop `"ingress": true` from this patch.

Tenant Kubernetes clusters do not need `etcd` in any tenant: each cluster runs
[its own etcd]({{% ref "/docs/v1.8/kubernetes/etcd" %}}).

### 5.2. Проверка состояния и состава кластера

Проверьте созданные persistent volumes:

```bash
kubectl get pvc -n tenant-root
```

пример вывода:

```console
NAME                                     STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
grafana-db-1                             Bound    pvc-7b3f4e23-228a-46fd-b820-d033ef4679af   10Gi       RWO            local          <unset>                 2m41s
grafana-db-2                             Bound    pvc-ac9b72a4-f40e-47e8-ad24-f50d843b55e4   10Gi       RWO            local          <unset>                 113s
vmselect-cachedir-vmselect-longterm-0    Bound    pvc-622fa398-2104-459f-8744-565eee0a13f1   2Gi        RWO            local          <unset>                 2m21s
vmselect-cachedir-vmselect-longterm-1    Bound    pvc-fc9349f5-02b2-4e25-8bef-6cbc5cc6d690   2Gi        RWO            local          <unset>                 2m21s
vmselect-cachedir-vmselect-shortterm-0   Bound    pvc-7acc7ff6-6b9b-4676-bd1f-6867ea7165e2   2Gi        RWO            local          <unset>                 2m41s
vmselect-cachedir-vmselect-shortterm-1   Bound    pvc-e514f12b-f1f6-40ff-9838-a6bda3580eb7   2Gi        RWO            local          <unset>                 2m40s
vmstorage-db-vmstorage-longterm-0        Bound    pvc-e8ac7fc3-df0d-4692-aebf-9f66f72f9fef   10Gi       RWO            local          <unset>                 2m21s
vmstorage-db-vmstorage-longterm-1        Bound    pvc-68b5ceaf-3ed1-4e5a-9568-6b95911c7c3a   10Gi       RWO            local          <unset>                 2m21s
vmstorage-db-vmstorage-shortterm-0       Bound    pvc-cee3a2a4-5680-4880-bc2a-85c14dba9380   10Gi       RWO            local          <unset>                 2m41s
vmstorage-db-vmstorage-shortterm-1       Bound    pvc-d55c235d-cada-4c4a-8299-e5fc3f161789   10Gi       RWO            local          <unset>                 2m41s
```

Проверьте, что все pods запущены:

```bash
kubectl get pod -n tenant-root
```

Пример вывода:

```console
NAME                                           READY   STATUS    RESTARTS       AGE
grafana-db-1                                   1/1     Running   0              119s
grafana-db-2                                   1/1     Running   0              13s
grafana-deployment-74b5656d6-5dcvn             1/1     Running   0              90s
grafana-deployment-74b5656d6-q5589             1/1     Running   1 (105s ago)   111s
root-ingress-controller-6ccf55bc6d-pg79l       2/2     Running   0              2m27s
root-ingress-controller-6ccf55bc6d-xbs6x       2/2     Running   0              2m29s
root-ingress-defaultbackend-686bcbbd6c-5zbvp   1/1     Running   0              2m29s
vmalert-vmalert-644986d5c-7hvwk                2/2     Running   0              2m30s
vmalertmanager-alertmanager-0                  2/2     Running   0              2m32s
vmalertmanager-alertmanager-1                  2/2     Running   0              2m31s
vminsert-longterm-75789465f-hc6cz              1/1     Running   0              2m10s
vminsert-longterm-75789465f-m2v4t              1/1     Running   0              2m12s
vminsert-shortterm-78456f8fd9-wlwww            1/1     Running   0              2m29s
vminsert-shortterm-78456f8fd9-xg7cw            1/1     Running   0              2m28s
vmselect-longterm-0                            1/1     Running   0              2m12s
vmselect-longterm-1                            1/1     Running   0              2m12s
vmselect-shortterm-0                           1/1     Running   0              2m31s
vmselect-shortterm-1                           1/1     Running   0              2m30s
vmstorage-longterm-0                           1/1     Running   0              2m12s
vmstorage-longterm-1                           1/1     Running   0              2m12s
vmstorage-shortterm-0                          1/1     Running   0              2m32s
vmstorage-shortterm-1                          1/1     Running   0              2m31s
```

Теперь можно получить public IP ingress controller:

```bash
kubectl get svc -n tenant-root root-ingress-controller
```

пример вывода:

```console
NAME                      TYPE           CLUSTER-IP     EXTERNAL-IP       PORT(S)                      AGE
root-ingress-controller   LoadBalancer   10.96.16.141   192.168.100.200   80:31632/TCP,443:30113/TCP   3m33s
```

### 5.3 Доступ к Cozystack Dashboard

Если вы включили `dashboard` в `publishing.exposedServices` вашего Platform Package, Cozystack Dashboard уже должен быть доступен.

Если исходный Package не включал его, примените patch к Platform Package:

```bash
kubectl patch packages.cozystack.io cozystack.cozystack-platform --type=json \
  -p '[{"op": "add", "path": "/spec/components/platform/values/publishing/exposedServices/-", "value": "dashboard"}]'
```

Откройте `dashboard.example.org`, чтобы получить доступ к системному dashboard, где `example.org` — ваш домен, указанный для `tenant-root`.
Там вы увидите окно входа, которое ожидает authentication token.

Получите authentication token для `tenant-root`:

```bash
kubectl get secret -n tenant-root tenant-root -o go-template='{{ printf "%s\n" (index .data "token" | base64decode) }}'
```

Войдите с помощью token.
Теперь dashboard доступен вам как администратору.

Далее вы сможете:

- Настроить OIDC для аутентификации вместо tokens.
- Создавать user tenants и предоставлять пользователям доступ к ним через tokens или OIDC.

### 5.4 Доступ к метрикам в Grafana

Используйте `grafana.example.org` для доступа к системному мониторингу, где `example.org` — ваш домен, указанный для `tenant-root`.
В этом примере `grafana.example.org` находится по адресу 192.168.100.200.

- login: `admin`
- запросите password:

  ```bash
  kubectl get secret -n tenant-root grafana-admin-password -o go-template='{{ printf "%s\n" (index .data "password" | base64decode) }}'
  ```

## Следующие шаги

- [Настройте OIDC]({{% ref "/docs/v1.8/operations/oidc/" %}}).
- [Создайте user tenant]({{% ref "/docs/v1.8/getting-started/create-tenant" %}}).
nant" %}}).
