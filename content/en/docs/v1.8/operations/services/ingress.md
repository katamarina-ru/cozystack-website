---
title: "Справочник Ingress-NGINX Controller"
linkTitle: "Ingress"
---

<!--
Автоматически сгенерированное содержимое. Не редактируйте этот файл напрямую; редактируйте исходные файлы.
metadata: https://github.com/cozystack/website/blob/main/content/en/docs/v1.8/operations/services/_include/ingress.md
source: https://github.com/cozystack/cozystack/blob/release-1.8/packages/extra/ingress/README.md
-->


## Параметры

### Общие параметры
| `schedulingClass`  | Name of a SchedulingClass CR (cluster-scoped, group cozystack.io) used in place of the tenant's for this application's pods. A pod gets its class when it is created, so running pods keep theirs until they are recreated. Must be the tenant's own class or one listed in the tenant's `allowedSchedulingClasses`. Setting any other value is refused, and the pods of an application whose class is not, or no longer, in that list get the tenant's class. Empty means inherit from the tenant.                                                                                            | `string`   | `""`       |
| Имя | Описание | Тип | Значение |
| --- | --- | --- | --- |
| `replicas` | Количество реплик ingress-nginx. | `int` | `2` |
| `whitelist` | Список клиентских сетей. | `[]string` | `[]` |
| `cloudflareProxy` | Восстановление исходных IP посетителей, когда включён Cloudflare proxied. | `bool` | `false` |
| `proxyProtocol` | Включить PROXY-protocol (use-proxy-protocol) на tenant Ingress. Upstream L4 load balancer перед ingress-nginx ОБЯЗАТЕЛЬНО должен уже добавлять заголовки PROXY-protocol v1, иначе весь трафик к этому ingress ломается — включая внутрикластерный и прямой (hairpin) доступ к его публичным hostnames через Service. Взаимоисключающе с cloudflareProxy. Для host (внешнего) ingress вместо этого используйте платформенный переключатель publishing.proxyProtocol; per-app значение там отклоняется, так как оно обошло бы обработку hairpin в ouroboros и защиту от опасного отключения. | `bool` | `false` |
| `resources` | Явная конфигурация CPU и памяти для каждой реплики ingress-nginx. Если не задано, применяется пресет, указанный в `resourcesPreset`. | `object` | `{}` |
| `resources.cpu` | CPU, доступный каждой реплике. | `quantity` | `""` |
| `resources.memory` | Память (RAM), доступная каждой реплике. | `quantity` | `""` |
| `resourcesPreset` | Пресет размера по умолчанию, используемый, когда `resources` не задан. | `string` | `t1.micro` |

