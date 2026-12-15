---
title: "5. Развёртывание управляемых приложений, ВМ и Kubernetes-кластера tenant'а"
linkTitle: "5. Развертывание приложений"
description: "Начните использовать Cozystack: разверните виртуальную машину, управляемое приложение и Kubernetes-кластер tenant'а."
weight: 50
---

## Цели

Это руководство поможет вам подготовить окружение для запуска типичного веб-приложения с распространёнными сервисными
зависимостями — PostgreSQL и Redis — в Cozystack, PaaS-платформе на базе Kubernetes.

Вы научитесь:

-   Развёртывать управляемые приложения в своём tenant'е: базу данных PostgreSQL и кэш Redis.
-   Создавать управляемый Kubernetes-кластер, настраивать DNS и получать доступ к кластеру.
-   Развёртывать контейнеризованное приложение в новом кластере.

Для прохождения этого руководства вам не нужны глубокие знания Kubernetes — большая часть шагов выполняется через веб-интерфейс Cozystack.

Это быстрый способ выполнить первое успешное развёртывание в Cozystack.
После завершения у вас будет рабочее окружение для собственных приложений и надёжная база, на которую можно опираться и показывать команде.

## Предварительные требования

Перед началом:

-   **Кластер Cozystack** уже должен быть [установлен и работать]({{% ref "./install-cozystack" %}}).
    На уровне инфраструктуры ничего устанавливать или настраивать не потребуется —
    это руководство предполагает, что эта часть уже сделана вами или кем-то из вашей команды.
-   **Tenant и учётные данные:** у вас должен быть доступ к своему tenant'у в Cozystack.
    Это может быть либо `kubeconfig`, либо вход в дашборд через OIDC.
    Если доступа нет, обратитесь к своей Ops-команде или воспользуйтесь [руководством по созданию tenant'а]({{% ref "./create-tenant" %}}).
-   **DNS для dev/test:** чтобы открыть развернутое приложение по HTTPS, нужно заранее настроить DNS-запись.
    Предпочтительнее использовать wildcard-запись, так как это удобнее.

> 🛠️ **CLI необязателен.**
> Использовать `kubectl` или `helm` необязательно.
> Все основные шаги, включая создание Kubernetes-кластера и управляемых сервисов, можно полностью выполнить через дашборд Cozystack.
> CLI понадобится только на этапе развёртывания приложения в Kubernetes-кластере.

## 1. Вход в дашборд Cozystack

Откройте дашборд Cozystack в браузере.
Обычно ссылка выглядит так: `https://dashboard.<cozystack_domain>`.

В зависимости от того, как в вашем кластере Cozystack настроена аутентификация, вы увидите один из следующих вариантов:

-   **Экран входа через OIDC** с кнопкой, которая перенаправляет в Keycloak.
-   **Экран входа по токену**, где нужно вручную вставить токен из файла kubeconfig.

Выберите подходящий способ входа:

{{< tabs name="access_dashboard" >}}
{{% tab name="OIDC" %}}
Нажмите кнопку `OIDC Login`.
Вы будете перенаправлены на страницу входа Keycloak.

Введите свои учётные данные и нажмите `Login`.
Если всё настроено корректно, вы войдёте в систему и вернётесь обратно в дашборд.
{{% /tab %}}

{{% tab name="kubeconfig" %}}
В этой форме нет поля `username` — только поле `token`.
Нужный токен можно взять из kubeconfig.

1.  Откройте kubeconfig и скопируйте значение токена (это длинная строка).
    Убедитесь, что копируете его без лишних пробелов и переносов строки.
1.  Вставьте его в форму и нажмите `Submit`.

{{% /tab %}}
{{< /tabs >}}

После входа дашборд автоматически откроется в контексте вашего tenant'а.

Вы можете увидеть уже работающие системные приложения, например `ingress` или `monitoring` — ими управляет администратор кластера.
Как пользователь tenant'а вы не можете устанавливать или изменять их, но ваши собственные приложения будут работать рядом с ними в изолированном tenant-окружении.

## 2. Создание управляемого PostgreSQL

Cozystack позволяет разворачивать управляемые базы данных прямо на уровне оборудования для максимальной производительности.
Каждая база создаётся внутри namespace tenant'а и автоматически доступна из вашего вложенного Kubernetes-кластера.

Если вы знакомы с сервисами вроде AWS RDS или GCP Cloud SQL, опыт будет похожим —
с той разницей, что здесь всё полностью интегрировано в Cozystack и изолировано внутри вашего tenant'а.

> По ходу этого руководства вы сможете выбирать между дашбордом Cozystack (UI) и `kubectl`:
>
> -   **Дашборд Cozystack** — самый быстрый и простой вариант, особенно если вы впервые работаете с Cozystack.
> -   **`kubectl`** даёт более глубокое понимание того, как управляемые сервисы разворачиваются под капотом.
>
> Хотя ни один из этих подходов не отражает типичный production-процесс развёртывания сервисов,
> оба хорошо подходят для обучения и экспериментов, поэтому отлично подходят для этого руководства.

### 2.1 Развёртывание PostgreSQL

{{< tabs name="create_database" >}}
{{% tab name="Дашборд Cozystack" %}}

1.  Откройте дашборд Cozystack и перейдите на вкладку **Catalog**.
1.  Найдите карточку приложения **Postgres** и нажмите на неё, чтобы открыть встроенную документацию.
1.  Нажмите кнопку **Deploy**, чтобы открыть страницу конфигурации развёртывания.
1.  Укажите `instaphoto-postgres` в поле **`name`**. Имя приложения должно быть уникальным внутри tenant'а и **не может быть изменено после развёртывания**.
1.  Просмотрите остальные параметры. Они уже заполнены разумными значениями по умолчанию, поэтому их можно оставить без изменений.
    -    Попробуйте и **Visual editor**, и **YAML editor**. Между ними можно переключаться в любой момент.
    -    В YAML editor есть встроенные комментарии-подсказки.
    -    Не переживайте, если не уверены в части настроек. Большинство из них можно изменить позже.
1.  Снова нажмите **Deploy**. База данных будет установлена в namespace вашего tenant'а.


{{% /tab %}}

{{% tab name="kubectl" %}}
Создайте манифест `postgres.yaml` со следующим содержимым:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: postgres-instaphoto-dev
  namespace: tenant-team1
spec:
  chart:
    spec:
      chart: postgres
      reconcileStrategy: Revision
      sourceRef:
        kind: HelmRepository
        name: cozystack-apps
        namespace: cozy-public
      version: 0.10.0
  interval: 0s
  values:
    databases:
      myapp:
        roles:
          admin:
            - user1
    external: true
    replicas: 2
    resourcesPreset: nano
    size: 5Gi
    users:
      user1: {}
```

Примените манифест командой:

```bash
kubectl apply -f postgres.yaml
```

> 💡 Совет: похожий манифест можно сначала сгенерировать через дашборд, развернув приложение Postgres.
> Затем экспортируйте конфигурацию и отредактируйте её по необходимости.
> Это удобно, если вы хотите воспроизвести или автоматизировать установку.

{{% /tab %}}
{{< /tabs >}}


### 2.2 Получение параметров подключения

Перейдите на вкладку **Applications**, затем найдите и откройте приложение `instaphoto-postgres`.
После установки и готовности приложения параметры подключения появятся в разделе **Application Resources** в дашборде.

-   The **Credentials** tab lists each user you defined. Select **Generate password** next to a user to get its password; it is shown only once, so copy it right away. See [Passwords]({{% ref "/docs/v1.8/applications/passwords#get-a-password" %}}) for the command-line way.
-   The **Services** tab lists the internal service endpoints:
    -   Use `postgres-<name>-ro` to connect to the **read-only replica**.
    -   Use `postgres-<name>-rw` to connect to the **primary (read-write)** instance.

Эти имена сервисов резолвятся изнутри вложенного Kubernetes-кластера и могут использоваться в конфигурации вашего приложения.

Если нужно подключаться к базе данных извне кластера, можно включить внешнюю публикацию, установив параметр `external` в `true`.
Это создаст сервис `postgres-<name>-external-write` с публичным IP-адресом.

> ⚠️ **Включайте внешний доступ только при реальной необходимости.** Публикация баз данных в интернет повышает риски безопасности и в большинстве случаев её следует избегать.

## 3. Создание сервиса кэширования

Начиная с этого момента, для доступа к платформе используйте учётные данные tenant'а.
Для `kubectl` используйте kubeconfig tenant'а, а для входа в дашборд — токен из него.

{{< tabs name="create_redis" >}}
{{% tab name="Дашборд Cozystack" %}}

1.  Откройте дашборд.
1.  Повторите те же шаги, что и для PostgreSQL, но для приложения Redis.
1.  В приложении Redis есть параметр `authEnabled`, который создаёт пользователя по умолчанию. Для нашего приложения этого достаточно.
1.  После настройки параметров нажмите кнопку **Deploy**. Приложение будет установлено в ваш tenant.

{{% /tab %}}
{{% tab name="kubectl" %}}

Создайте файл манифеста `redis.yaml` со следующим содержимым:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: redis-instaphoto
  namespace: tenant-team1
spec:
  chart:
    spec:
      chart: redis
      reconcileStrategy: Revision
      sourceRef:
        kind: HelmRepository
        name: cozystack-apps
        namespace: cozy-public
      version: 0.6.0
  interval: 0s
  values:
    authEnabled: true
    external: false
    replicas: 2
    resources: {}
    resourcesPreset: nano
    size: 1Gi
```

Затем примените его:

```bash
kubectl apply -f redis.yaml
```
{{% /tab %}}
{{< /tabs >}}

Через некоторое время приложение Redis будет установлено в tenant `team1`.
Сгенерированный пароль можно посмотреть в дашборде.

{{< tabs name="redis_password" >}}
{{% tab name="Дашборд Cozystack" %}}

1.  Откройте дашборд от имени пользователя `tenant-team1`.
1.  В левом меню нажмите вкладку **Applications**.
1.  Найдите приложение `redis-instaphoto` и откройте его.
1.  Пароль отображается в разделе **Secrets**, где есть кнопки для копирования и показа значения.

{{% /tab %}}
{{% tab name="kubectl" %}}

```bash
# Используйте kubeconfig tenant'а
export KUBECONFIG=./kubeconfig-tenant-team1
# Получите пароль
kubectl -n tenant-team1 get secret redis-instaphoto-auth
```

{{% /tab %}}
{{< /tabs >}}

## 4. Развёртывание вложенного Kubernetes-кластера

Вложенный Kubernetes-кластер создаётся так же, как база данных и кэш.
Однако здесь есть несколько важных дополнительных моментов:

-   **Verify your quota.**<br/>
    Ensure your tenant has enough CPU, RAM, and disk resources to create and run a cluster.
    Besides its nodes, each cluster runs its own etcd in your tenant: by default three members, each with limits of 1 CPU and 512Mi RAM and a 4Gi volume.
    See [etcd of a tenant Kubernetes cluster]({{% ref "/docs/v1.8/kubernetes/etcd" %}}).
-   **Choose an appropriate instance preset.**<br/>
    Avoid selecting presets that are too small. A Kubernetes node consumes approximately 2.5 GB of RAM just for system components.
    For example, if you select a 4 GB RAM preset, only about 1.5 GB will be available for your actual workloads.
    4 GB is sufficient for testing, but in general, it’s better to provision **fewer nodes with more RAM** than many nodes with minimal RAM.
-   **Enable `ingress` and `cert-manager` if needed.**<br/>
    If you're deploying web applications, you will likely need ingress and certificate management.
    Both can be enabled with a checkbox when configuring the nested Kubernetes application in Cozystack.

Когда вложенный Kubernetes-кластер будет готов, его kubeconfig-файлы появятся на вкладке **Secrets** на странице приложения в дашборде.
Будут доступны несколько вариантов:

-   **`admin.conf`** — стандартный kubeconfig для доступа к новому кластеру.
    С его помощью можно создавать дополнительных пользователей Kubernetes.
-   **`admin.svc`** — тот же токен, что и в `admin.conf`, но адрес API server указывает на внутреннее имя сервиса.
    Используйте его для приложений, которым нужен доступ к API изнутри кластера.
-   **`super-admin.conf`** — аналог `admin.conf`, но с расширенными административными правами.
    Предназначен для диагностики и задач обслуживания кластера.
-   **`super-admin.svc`** — то же, что и `super-admin.conf`, но с внутренним адресом API server.

## 5. Обновление DNS и доступ к кластеру

После развёртывания вложенный Kubernetes-кластер автоматически получит один из floating IP-адресов основного кластера.

Узнать назначенное DNS-имя и IP-адрес можно двумя способами:
- Откройте страницу приложения кластера в дашборде.
- Проверьте статус ingress через `kubectl`.

После того как вы узнаете правильные DNS-имя и IP-адрес, обновите DNS-настройки так, чтобы ваш домен или поддомен указывал на этот IP.

После обновления и распространения DNS-записей вы сможете подключиться к вложенному Kubernetes-кластеру с помощью скачанного kubeconfig.

Пример настройки и использования:

1.  Сохраните содержимое `admin.conf` в файл, например `~/.kube/kubeconfig-team1.example.org`:

    ```console
    $ cat ~/.kube/kubeconfig-team1.example.org
    apiVersion: v1
    clusters:
    - cluster:
        certificate-authority-data: LS0tL
        ...
    ```

1.  Укажите этот файл в переменной окружения `KUBECONFIG` и убедитесь, что узлы готовы:

    ```console
    $ export KUBECONFIG=~/.kube/kubeconfig-team1.example.org
    $ kubectl get nodes
    NAME                             STATUS   ROLES           AGE   VERSION
    kubernetes-dev-md0-vn8dh-jjbm9   Ready    ingress-nginx   29m   v1.80.11
    kubernetes-dev-md0-vn8dh-xhsvl   Ready    ingress-nginx   25m   v1.80.11
    ```

## 6. Развёртывание приложения с помощью Helm

Начиная с этого момента, работа с вашим кластером ничем не отличается от работы с обычным Kubernetes-окружением.

Для развёртывания Kubernetes-native приложений можно использовать `kubectl`, `helm` или ваш CI/CD pipeline.

Чтобы развернуть приложение:

1.  Обновите значения Helm chart, указав корректные учётные данные для базы данных и кэша.
1.  Выполните обычную команду Helm для развёртывания, например:

    ```bash
    helm upgrade --install <release-name> <chart-path> -f values.yaml
    ```

Имена сервисов, например базы данных и кэша, не требуют DNS-суффиксов.
В пределах одного namespace к ним можно обращаться напрямую по имени сервиса.
