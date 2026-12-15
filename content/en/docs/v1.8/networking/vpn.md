---
title: "Управляемый сервис VPN"
linkTitle: "VPN"
description: "Управляемый сервис VPN упрощает развёртывание VPN-сервера и управление им, позволяя легко устанавливать защищённые соединения."
weight: 10
aliases:
  - /docs/reference/applications/vpn
  - /docs/v1.8/reference/applications/vpn
---

<!--
Автоматически сгенерированное содержимое. Не редактируйте этот файл напрямую; редактируйте исходные файлы.
metadata: https://github.com/cozystack/website/blob/main/content/en/docs/v1.8/networking/_include/vpn.md
source: https://github.com/cozystack/cozystack/blob/release-1.8/packages/apps/vpn/README.md
-->


Виртуальная частная сеть (VPN) - важнейший инструмент для обеспечения безопасного и приватного обмена данными через интернет.
Управляемый сервис VPN упрощает развёртывание VPN-сервера и управление им, позволяя легко устанавливать защищённые соединения.

- Клиентские приложения VPN: https://shadowsocks5.github.io/en/download/clients.html

## Детали развёртывания

Сервис VPN работает на основе Outline Server - продвинутого и удобного VPN-решения.
Его внутреннее название - «Shadowbox»; он упрощает процесс настройки и совместного использования серверов Shadowsocks.
Он работает, запуская экземпляры Shadowsocks по требованию.
Кроме того, Shadowbox совместим со стандартными клиентами Shadowsocks, что обеспечивает гибкость и удобство использования VPN.

- Документация: https://shadowsocks.org/
- Документация: https://github.com/Jigsaw-Code/outline-server/tree/master/src/shadowbox

## Параметры

### Общие параметры

| Имя                | Описание                                                                                                                             | Тип        | Значение  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------- |
| `replicas`         | Количество реплик VPN-сервера.                                                                                                       | `int`      | `2`       |
| `resources`        | Явная конфигурация CPU и памяти для каждой реплики VPN-сервера. Если не задана, применяется пресет, указанный в `resourcesPreset`.   | `object`   | `{}`      |
| `resources.cpu`    | CPU, доступный каждой реплике.                                                                                                       | `quantity` | `""`      |
| `resources.memory` | Память (RAM), доступная каждой реплике.                                                                                              | `quantity` | `""`      |
| `resourcesPreset`  | Пресет размеров по умолчанию, используемый, когда `resources` не задан.                                                              | `string`   | `t1.nano` |
| `external`         | Разрешить внешний доступ извне кластера.                                                                                             | `bool`     | `false`   |


### Параметры приложения

| Name                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Type                | Value |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | ----- |
| `host`                 | Host used to substitute into generated URLs: a DNS name, an IPv4 address or an IPv6 address.                                                                                                                                                                                                                                                                                                                                                                                                        | `string`            | `""`  |
| `users`                | Users configuration map.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | `map[string]object` | `{}`  |
| `users[name].password` | Password for the user (autogenerated if not provided).                                                                                                                                                                                                                                                                                                                                                                                                                                              | `string`            | `""`  |
| `externalIPs`          | List of externalIPs for service. Optional. If not specified, will use LoadBalancer service by default.                                                                                                                                                                                                                                                                                                                                                                                              | `[]string`          | `[]`  |
| `schedulingClass`      | Name of a SchedulingClass CR (cluster-scoped, group cozystack.io) used in place of the tenant's for this application's pods. A pod gets its class when it is created, so running pods keep theirs until they are recreated. Must be the tenant's own class or one listed in the tenant's `allowedSchedulingClasses`. Setting any other value is refused, and the pods of an application whose class is not, or no longer, in that list get the tenant's class. Empty means inherit from the tenant. | `string`            | `""`  |


## Примеры параметров и справка

### resources и resourcesPreset

`resources` sets explicit CPU and memory configurations for each replica.
Every resource it leaves unset is taken from the preset defined in `resourcesPreset`.

```yaml
resources:
  cpu: 4000m
  memory: 4Gi
```

`resourcesPreset` задаёт именованную конфигурацию CPU и памяти для каждой реплики.
Эта настройка игнорируется, если задано соответствующее значение `resources`.

Presets follow a cloud-style `<series>.<size>` naming convention. Five series cover the full CPU-to-memory ratio range (`t1` 1:0.5, `c1` 1:1, `s1` 1:2, `u1` 1:4, `m1` 1:8) and each series ships eight sizes (`nano` through `4xlarge`). The legacy flat names (`nano`, `micro`, `small`, `medium`, `large`, `xlarge`, `2xlarge`) remain accepted as deprecated aliases and keep their original sizes, which do not follow one series: `nano` through `small` equal the `t1` sizes of the same name, while `medium` equals `c1.small` rather than `c1.medium`.

See [Resource management](https://cozystack.io/docs/v1/guides/resource-management/) for the full size matrix and the legacy-to-instance-type mapping.


### users

```yaml
users:                              
  user1:                            
    password: hackme                
  user2: {} # autogenerated password
```


### externalIPs

```yaml
externalIPs:       
  - "11.22.33.44"
  - "11.22.33.45"
  - "11.22.33.46"
```
