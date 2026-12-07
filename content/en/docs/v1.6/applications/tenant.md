---
title: "Справочник по приложению Tenant"
linkTitle: "Tenant"
weight: 50
aliases:
  - /docs/reference/applications/tenant
  - /docs/v1.6/reference/applications/tenant
---

<!--
Автоматически сгенерированное содержимое. Не редактируйте этот файл напрямую; редактируйте исходные файлы.
metadata: https://github.com/cozystack/website/blob/main/content/en/docs/v1.6/applications/_include/tenant.md
source: https://github.com/cozystack/cozystack/blob/release-1.6/packages/apps/tenant/README.md
-->


Тенант — это основная единица безопасности на платформе. Ближайшая аналогия — пространства имён ядра Linux.

Тенанты могут создаваться рекурсивно и подчиняются следующим правилам:

### Именование тенантов

Имена тенантов должны быть буквенно-цифровыми:

-   Только строчные буквы (`a-z`) и цифры (`0-9`)
-   Должны начинаться со строчной буквы
-   Дефисы (`-`) **не допускаются**, в отличие от других сервисов
-   Максимальная длина зависит от конфигурации кластера (префикс Helm-релиза и корневой домен)

Это ограничение существует для поддержания согласованного именования в тенантах, вложенных тенантах и развёрнутых в них сервисах.
Тенант нельзя назвать `foo-bar`, потому что разбор внутренних имён ресурсов вроде `tenant-foo-bar` был бы неоднозначным.

Например:

-   Корневой тенант называется `root`, но внутри он обозначается как `tenant-root`.
-   Вложенный тенант может называться `foo`, что даст `tenant-foo` в именах сервисов и URL.

### Уникальные домены

Каждый тенант имеет собственный домен.
По умолчанию (если не указано иное) он наследует домен своего родителя с префиксом из своего имени.
Например, если у родителя был домен `example.org`, то `tenant-foo` по умолчанию получит домен `foo.example.org`.

Кластеры Kubernetes, созданные в пространстве имён этого тенанта, получат домены вида: `kubernetes-cluster.foo.example.org`

Пример:
```text       
tenant-root (example.org)
└── tenant-foo (foo.example.org)
    └── kubernetes-cluster1 (kubernetes-cluster1.foo.example.org)
```

### Вложенность тенантов и переиспользование родительских сервисов

Тенанты могут быть вложенными.
Администратор тенанта может создавать вложенные тенанты с помощью приложения «Tenant» из каталога.

Тенанты более высокого уровня могут просматривать приложения всех своих дочерних тенантов и управлять ими.
Если тенант не запускает собственные кластерные сервисы, он может использовать сервисы своего родителя.

Например, вы создаёте:
-   Тенант `tenant-u1` с набором сервисов, таких как `etcd`, `ingress`, `monitoring`.
-   Тенант `tenant-u2`, вложенный в `tenant-u1`.

Посмотрим, что произойдёт, когда вы запустите Kubernetes и Postgres в пространстве имён `tenant-u2`.

Поскольку у `tenant-u2` нет собственных кластерных сервисов, таких как `etcd`, `ingress` и `monitoring`,
приложения, работающие в `tenant-u2`, будут использовать кластерные сервисы родительского тенанта.

Это, в свою очередь, означает:

-    Данные кластера Kubernetes будут храниться в `etcd` тенанта `tenant-u1`.
-    Доступ к кластеру будет осуществляться через общий `ingress` тенанта `tenant-u1`.
-    По сути, все метрики будут собираться в `monitoring` тенанта `tenant-u1`, и только этот тенант будет иметь к ним доступ.

Пример:
```
tenant-u1
├── etcd
├── ingress
├── monitoring
└── tenant-u2
    ├── kubernetes-cluster1
    └── postgres-db1
```

### Network isolation

Tenant network isolation is enforced with Cilium network policies. On the `isp-hosted` and `isp-hosted-slim` platform variants the CNI belongs to the host, so these policies are created only if the host serves the Cilium policy API when the tenant is installed or updated. On a host without Cilium, tenants get no network isolation from Cozystack, and isolating them is up to the host. If Cilium appears on the host later, the policies are created on the tenant's next chart or values change, not automatically.

## Параметры

### Общие параметры

| Имя | Описание | Тип | Значение |
| --- | --- | --- | --- |
| `host` | Имя хоста, используемое для доступа к сервисам тенанта (по умолчанию используется имя тенанта как поддомен хоста родительского тенанта). | `string` | `""` |
| `etcd` | Развернуть собственный кластер Etcd. | `bool` | `false` |
| `monitoring` | Развернуть собственный стек мониторинга. | `bool` | `false` |
| `ingress` | Развернуть собственный Ingress-контроллер. | `bool` | `false` |
| `gateway` | Развернуть собственный шлюз Gateway API (на основе контроллера Cilium Gateway API). Если не задано (по умолчанию), чарт автоматически включает Gateway для тенантов, чей апекс-домен наследуется от родителя (т.е. `host` пуст), и оставляет его выключенным для тенантов с пользовательским ненаследуемым апекс-доменом. Установите явно `true` или `false`, чтобы переопределить это автоматическое поведение. Примечание: оставьте ключ отсутствующим (не пишите `gateway: null`) — чарт различает «не задано» по отсутствию ключа, а не по значению null, чтобы соответствовать JSON-схеме, сгенерированной из этого комментария. | `bool` | `false` |
| `seaweedfs` | Развернуть собственный SeaweedFS. | `bool` | `false` |
| `schedulingClass` | Имя ресурса SchedulingClass CR для применения ограничений планирования к рабочим нагрузкам этого тенанта. | `string` | `""` |
| `resourceQuotas` | Определить квоты ресурсов для тенанта. | `map[string]quantity` | `{}` |


## Конфигурация

### Квоты ресурсов

Параметр `resourceQuotas` позволяет ограничить ресурсы, доступные тенанту. Поддерживаемые ключи:

<<<<<<< HEAD
**Вычислительные ресурсы** (преобразуются в `requests.X` и `limits.X`):
- `cpu` — Суммарное число ядер CPU (например, `"4"` или `"500m"`)
- `memory` — Суммарный объём памяти (например, `"4Gi"` или `"512Mi"`)
- `ephemeral-storage` — Лимит эфемерного хранилища (например, `"10Gi"`)
- `storage` — Суммарный объём постоянного хранилища (например, `"100Gi"`)
=======
**Compute resources** (converted to `requests.X` and `limits.X`):
- `cpu` - Total CPU cores (e.g., `"4"` or `"500m"`)
- `memory` - Total memory (e.g., `"4Gi"` or `"512Mi"`)
- `ephemeral-storage` - Ephemeral storage limit (e.g., `"10Gi"`)
- `storage` - Total persistent storage (e.g., `"100Gi"`)
- `hugepages-2Mi`, `hugepages-1Gi` - Total huge pages of that size (e.g., `"4Gi"`), converted to `requests.hugepages-<size>` only, as Kubernetes has no limits quota for huge pages
>>>>>>> pr64

**Квоты на количество объектов** (передаются как есть):
- `pods` — Максимальное число подов
- `services` — Максимальное число сервисов
- `services.loadbalancers` — Максимальное число сервисов типа LoadBalancer
- `services.nodeports` — Максимальное число сервисов типа NodePort
- `configmaps` — Максимальное число ConfigMap
- `secrets` — Максимальное число Secret
- `persistentvolumeclaims` — Максимальное число PVC

**Пример:**
```yaml
resourceQuotas:
  cpu: 4
  memory: 4Gi
  storage: 10Gi
  services.loadbalancers: "3"
  pods: "50"
```
