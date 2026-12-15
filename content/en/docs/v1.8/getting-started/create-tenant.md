---
title: "4. Создание пользовательского tenant'а и настройка доступа"
linkTitle: "4. Создание tenant'а"
description: "Создайте пользовательский tenant — основу RBAC в Cozystack — и получите доступ к нему через дашборд и Cozystack API."
weight: 40
---

## Цели

На этом шаге вы создадите пользовательский tenant — пространство, в котором пользователи смогут развёртывать приложения и виртуальные машины.
Вы также получите учётные данные tenant'а и войдёте как пользователь с доступом к этому tenant'у.

## Предварительные требования

Перед началом:


-   Завершите предыдущие шаги руководства, чтобы получить работающий
    [кластер Cozystack]({{% ref "./install-cozystack" %}}),
    в котором уже настроены хранилище, сеть и управляющий дашборд.
    
-   Убедитесь, что у вас есть доступ к дашборду, как описано на
    [предыдущем шаге руководства]({{% ref "./install-cozystack" %}}).
    
-   Если вы используете OIDC, пользователи и роли уже должны быть настроены.
    Подробности о работе со встроенным OIDC-сервером см. в [руководстве по OIDC]({{% ref "/docs/v1.8/operations/oidc" %}}).

Во время [установки Kubernetes]({{% ref "./install-kubernetes" %}}) для Cozystack
вы должны были получить административный файл `kubeconfig` для нового кластера.
Держите его под рукой — позже он может пригодиться для диагностики.
Однако для повседневной работы лучше создать отдельные пользовательские учётные данные.


## Введение

Tenant'ы — это механизм изоляции в Cozystack.
Они используются для разделения клиентов, команд или окружений.
У каждого tenant'а есть собственный набор приложений и один или несколько вложенных Kubernetes-кластеров.
Пользователи tenant'а имеют полный доступ к своим кластерам.
При необходимости вы можете настроить квоты для каждого tenant'а, чтобы ограничить потребление ресурсов и избежать перерасхода.

To learn more about tenants, read the [Core Concepts]({{% ref "/docs/v1.8/guides/concepts#tenant" %}}) guide.


## Создание tenant'а

Tenant'ы создаются с помощью приложения Cozystack с именем `Tenant`.
После установки в Cozystack уже существует встроенный tenant `tenant-root`.
Этот корневой tenant зарезервирован для администраторов платформы и должен использоваться только для создания дочерних tenant'ов.
Технически установить приложения в `tenant-root` можно,
но для production-окружений это **не рекомендуется**.

{{< tabs name="create_tenant" >}}
{{% tab name="Using Dashboard" %}}

1.  Open the dashboard as a `tenant-root` user.
1.  Ensure the current context is set to `tenant-root`.
    Switch context and reload the page if needed.
1.  Navigate to the **Catalog** tab.
1.  Search for the **Tenant** application and open it.
1.  Review the documentation, then click the **Deploy** button to proceed to the parameters page.
1.  Fill in the tenant `name`.
    It is the only parameter that can't be changed later.
1.  (Optional) Fill in the domain name in `host`.
    This domain name must already exist.
    Ensure that the tenant user has enough control over the domain to configure DNS records.
    If left blank, the domain will default to `<name>.<cozystack-domain>`.
1.  Select the checkboxes to install system-level apps: `monitoring`, `ingress`, and `seaweedfs`.
    Tenant users will **not** be able to install or uninstall these apps — only administrators can.

    Leave `etcd` unselected unless the tenant's own workloads need a shared etcd service.
    Nested Kubernetes clusters do not need it: each cluster runs its own etcd.
1.  By default, no resource quotas are set.
    This means no usage limits.
    You can define quotas to prevent resource overuse.
1.  Click **Deploy <version>** to install the tenant application into the root tenant.

{{% /tab %}}

{{% tab name="Через kubectl" %}}

Создайте манифест HelmRelease для tenant'а. В качестве отправной точки можно взять манифест, созданный через дашборд:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: tenant-team1
  namespace: tenant-root
spec:
  chart:
    spec:
      chart: tenant
      reconcileStrategy: Revision
      sourceRef:
        kind: HelmRepository
        name: cozystack-apps
        namespace: cozy-public
      version: 1.9.1
  interval: 0s
  values:
    etcd: false
    host: team1.example.org
    ingress: true
    monitoring: false
    resourceQuotas: {}
    seaweedfs: false
```

Примените манифест:

```bash
# Используйте kubeconfig корневого tenant'а
export KUBECONFIG=./kubeconfig-tenant-root
# Примените манифест
kubectl -n tenant-root apply -f hr-tenant-team1.yaml
```

{{% /tab %}}
{{< /tabs >}}

{{% alert color="info" %}}
Cilium network policies in Cozystack v1.0+ always isolate sibling tenants from
each other — there is no `isolated` field in either the Dashboard form or
the HelmRelease values. Pods inside a tenant namespace also cannot reach
`kube-apiserver` by default, or the tenant's shared `etcd` service when the
tenant was created with `etcd: true`. To opt a pod into one of those paths, label it
with `policy.cozystack.io/allow-to-apiserver: "true"` or
`policy.cozystack.io/allow-to-etcd: "true"` respectively. See
[Tenant `isolated` flag removed]({{% ref "/docs/v1.8/operations/upgrades#tenant-isolated-flag-removed" %}})
in the upgrade notes for the full table and a worked example.
{{% /alert %}}

Вы можете помогать пользователям tenant'ов с установкой баз данных или вложенных Kubernetes-кластеров.
Администратор может переключать контекст в дашборде и получать доступ к любому tenant'у.
Пользователи tenant'а, в свою очередь, могут работать только со своим tenant'ом и его дочерними tenant'ами.


## Получение kubeconfig tenant'а

Пользователям tenant'а нужен файл kubeconfig для доступа к своему Kubernetes-кластеру.
Способ его получения зависит от того, включён ли OIDC в вашей установке Cozystack.

### Если OIDC включён

Вы можете получить kubeconfig напрямую из дашборда, как описано в
[руководстве по OIDC]({{% ref "/docs/v1.8/operations/oidc/enable_oidc#step-4-retrieve-kubeconfig" %}}).

### Если OIDC выключен

В этом случае администратору нужно получить токен service account из namespace tenant'а.
Секрет с токеном имеет то же имя, что и tenant.

Чтобы получить токен для tenant'а с именем `team1`, выполните:

```bash
kubectl -n tenant-team1 get secret tenant-team1 -o json | jq -r '.data.token | @base64d'
```

Затем подставьте этот токен в шаблон kubeconfig и сохраните файл под именем `kubeconfig-tenant-<name>.yaml`.

Обязательно задайте namespace по умолчанию равным имени tenant'а.
Многие GUI-клиенты будут показывать ошибки доступа, если namespace не указан явно.

Тот же токен можно использовать и для входа пользователя tenant'а в дашборд Cozystack, если OIDC отключён.

### Получение kubeconfig вложенного Kubernetes

Как правило, администраторам **не нужно** получать kubeconfig для вложенных Kubernetes-кластеров.

Такие кластеры устанавливаются самим пользователем tenant'а внутри его namespace.
Пользователи tenant'а полностью контролируют свои вложенные Kubernetes-окружения.

Чтобы получить доступ к вложенному Kubernetes-кластеру, пользователь tenant'а может скачать kubeconfig
прямо со страницы соответствующего приложения в дашборде.
