---
title: "Миграция с LINSTOR на Blockstor"
linkTitle: "Миграция на Blockstor"
description: "Как перенести плоскость управления хранилищем существующего кластера с LINSTOR на Blockstor без пересоздания томов"
weight: 7
---

Blockstor — совместимая с API LINSTOR плоскость управления хранилищем, которая хранит своё состояние в пользовательских ресурсах Kubernetes. Она работает с тем же драйвером CSI и теми же StorageClass, поэтому существующий кластер можно перевести на Blockstor без пересоздания томов: объекты PersistentVolume, лежащие в их основе zvol или логические тома (LV), а также работающие устройства DRBD остаются на месте. Меняется только плоскость управления ими.

{{% alert color="warning" %}}
Blockstor — **экспериментальный** продукт, и эта процедура выполнялась только на тестовых кластерах. Прежде чем начать, прочитайте страницу целиком, отрепетируйте процедуру на кластере, который не жалко потерять, и выполняйте миграцию в окно обслуживания.
{{% /alert %}}

На этой странице описана часть процедуры, относящаяся к Cozystack. Полный справочник — [руководство по миграции Blockstor](https://github.com/cozystack/blockstor/blob/v0.4.1/docs/linstor-migration.md): в нём перечислено, что переносит и не переносит конвертер, а также приведены все предварительные проверки и сценарии отката. Далее под «руководством» имеется в виду именно этот документ.

## Как работает миграция

Данные не копируются. `linstor-migrate` преобразует базу данных LINSTOR в пользовательские ресурсы Blockstor. Затем Blockstor берёт под управление уже имеющиеся на дисках тома, сохраняя для каждого младший номер устройства DRBD (minor), идентификатор узла и TCP-порт.

Одной настройки `storage.backend: blockstor` для этого недостаточно. Она переведёт piraeus-operator во внешний режим, удалит linstor-controller и перенаправит драйвер CSI ещё до того, как Blockstor возьмёт под управление хотя бы один том. Для кластера с томами LINSTOR используйте `storage.blockstorMigration`: эта настройка разбивает переключение на этапы в порядке, предусмотренном руководством:

| Этап | `storage.blockstorMigration` | Что работает |
| --- | --- | --- |
| Остановка управления и преобразование | не задано, бэкенд `linstor` | LINSTOR; число реплик его контроллера и провижионера CSI уменьшено до нуля |
| Ожидание | `hold` | API-сервер и сателлиты Blockstor; число реплик контроллера остаётся нулевым; CSI по-прежнему обращается к LINSTOR |
| Принятие томов под управление | `adopt` | Контроллер Blockstor берёт тома под управление; CSI по-прежнему обращается к LINSTOR |
| Завершение | параметр удалён | piraeus-operator переключается во внешний режим и перенаправляет CSI на Blockstor |

При значениях `hold` и `adopt` все манифесты объектов piraeus формируются точно так же, как при использовании LINSTOR. piraeus-operator продолжает работать, но ничего не меняет.

## Перед началом

Вам понадобятся:

- Cozystack v1.8.0 или новее. Это первый выпуск с `storage.blockstorMigration`. Он развёртывает Blockstor v0.4.0 или новее; v0.4.0 — первый выпуск Blockstor, поддерживающий всю процедуру.
- `linstor-migrate` из Blockstor v0.4.1, текущего выпуска. Конвертер и руководство не менялись с v0.4.0. Готового исполняемого файла нет, поэтому соберите его с помощью Go 1.25 или новее:

  ```bash
  go install github.com/cozystack/blockstor/cmd/linstor-migrate@v0.4.1
  ```

- Клиент `blockstor` для вашей платформы из [выпуска v0.4.1](https://github.com/cozystack/blockstor/releases/tag/v0.4.1), а также `kubectl` и `jq`. Клиент читает ваш kubeconfig. По умолчанию его команды управления шифрованием ищут объекты Secret Blockstor в `blockstor-system`, поэтому сначала выполните `export BLOCKSTOR_NAMESPACE=cozy-linstor`.
- Исправный кластер: `linstor r l --faulty` не выдаёт результатов, все реплики с диском имеют статус `UpToDate` и все узлы доступны. Реплика в состоянии `Inconsistent` или `SyncTarget` останется в нём и после перехода под управление Blockstor.
- Главная парольная фраза LINSTOR, если хотя бы один том зашифрован с помощью LUKS. В Cozystack она хранится в поле `MASTER_PASSPHRASE` объекта Secret `linstor-passphrase` в пространстве имён `cozy-linstor`. Если главная парольная фраза утеряна, преобразовать тома LUKS этого кластера нельзя.
- Свободное место в пулах хранения. После принятия томов под управление Blockstor, как и LINSTOR, при балансировке добавляет реплики к каждому тому, у которого число реплик с диском меньше заданного в группе ресурсов. Для каждой новой реплики выполняется полная синхронизация. Чтобы отключить это поведение, задайте `BalanceResourcesEnabled: false` в определении ресурса, его группе или на контроллере.

Каждый этап, меняющий объект Package платформы, выполняйте отдельным изменением и никогда не совмещайте его с обновлением Cozystack. При обновлении могут появиться новые версии piraeus-operator или linstor-csi, и работающий оператор начнёт заменять их поды посреди миграции.

После миграции не удаляйте пользовательские ресурсы LINSTOR (`*.internal.linstor.linbit.com`), пока вам может понадобиться откат. Это единственная полная копия базы данных LINSTOR.

## 1. Приостановите управление через LINSTOR

Запишите текущее число реплик контроллера CSI, затем уменьшите число реплик этого контроллера и контроллера LINSTOR до нуля, соблюдая порядок:

```bash
kubectl -n cozy-linstor get deploy linstor-csi-controller -o jsonpath='{.spec.replicas}{"\n"}'
kubectl -n cozy-linstor scale deploy/linstor-csi-controller --replicas=0
kubectl -n cozy-linstor scale deploy/linstor-controller --replicas=0
```

Сателлиты и устройства DRBD продолжают обслуживать операции ввода-вывода; останавливается только плоскость управления. Пока контроллер CSI остановлен, до конца процедуры тома не создаются, не подключаются и не удаляются. Работающие поды сохраняют свои тома, а новые поды, которым нужно подключить том, ждут.

Оставьте piraeus-operator запущенным. В `LinstorCluster` число реплик не задано, поэтому оператор сохранит выставленное вами нулевое число реплик в обоих объектах Deployment.

## 2. Создайте дамп базы данных LINSTOR

Выгрузите каждую таблицу LINSTOR в версии, используемой для хранения в её CRD:

```bash
mkdir dump && cd dump
kubectl get crds -o json \
  | jq -r '.items[] | select(.spec.group == "internal.linstor.linbit.com")
           | "\(.metadata.name) \(.spec.names.plural) \(.spec.versions[] | select(.storage) | .name)"' \
  | while read -r crd plural version; do
      kubectl get "$plural.$version.internal.linstor.linbit.com" -o json > "$crd.json" \
        || { echo "failed to dump $crd" >&2; exit 1; }
    done
jq -r '.items[].apiVersion' *.json | sort | uniq -c
cd ..
```

Версию нужно указать явно: обычный `kubectl get` читает таблицы LINSTOR в старой версии схемы и молча пропускает поля, например порты DRBD отдельных реплик. `linstor-migrate` отклоняет такой дамп. Последняя команда должна показать версию хранения для каждой таблицы, а для `linstorversion` — `internal.linstor.linbit.com/v1`.

Дамп содержит общие секреты DRBD и пароли LUKS, зашифрованные мастер-ключом LINSTOR. Защищайте его так же тщательно, как главную парольную фразу.

## 3. Сохраните текущее состояние DRBD

На каждом сателлите получите из ядра номер порта, который прослушивает каждая реплика. Конвертер сравнит порты LINSTOR с содержимым этого файла и при расхождении оставит порт из ядра, чтобы при принятии под управление не менять порт действующего соединения:

```bash
for pod in $(kubectl -n cozy-linstor get pods -l app.kubernetes.io/component=linstor-satellite \
               -o jsonpath='{.items[*].metadata.name}'); do
  node=$(kubectl -n cozy-linstor get pod "$pod" -o jsonpath='{.spec.nodeName}')
  kubectl -n cozy-linstor exec "$pod" -- drbdsetup show | awk -v node="$node" '
    /^resource / { rd = $2; gsub(/"/, "", rd) }
    /_this_host ipv[46]/ && rd != "" { n = split($3, a, ":"); port = a[n]; sub(/;$/, "", port); print rd, node, port; rd = "" }'
done | sort -u > drbd-ports.txt
```

Формат каждой строки — `<rd> <node> <port>`. Так реплики одного определения ресурса, прослушивающие разные порты, сохранят свои порты. Если имена узлов в LINSTOR и Kubernetes различаются, во втором столбце укажите имя узла в LINSTOR.

Также сохраните полную конфигурацию DRBD каждого узла. Blockstor применяет сформированную конфигурацию сразу после принятия ресурса под управление; после этого сравните её с сохранённой копией:

```bash
for pod in $(kubectl -n cozy-linstor get pods -l app.kubernetes.io/component=linstor-satellite \
               -o jsonpath='{.items[*].metadata.name}'); do
  node=$(kubectl -n cozy-linstor get pod "$pod" -o jsonpath='{.spec.nodeName}')
  kubectl -n cozy-linstor exec "$pod" -- drbdsetup show > "drbd-before-$node.txt"
done
```

На этом этапе команда `zfs snapshot -r` для каждого пула создаёт точку отката, не зависящую ни от одной плоскости управления. Blockstor не отслеживает и не удаляет эти снимки; удалите их сами, когда они больше не понадобятся.

## 4. Преобразуйте дамп

Если в кластере есть тома LUKS, запишите главную парольную фразу LINSTOR в файл на tmpfs без изменения единого байта:

```bash
kubectl -n cozy-linstor get secret linstor-passphrase -o jsonpath='{.data.MASTER_PASSPHRASE}' | base64 -d > /run/linstor-pass
```

Преобразуйте дамп:

```bash
linstor-migrate -in ./dump -drbd-ports ./drbd-ports.txt -out ./blockstor-manifests.yaml \
  -linstor-passphrase-file /run/linstor-pass \
  -keyring-out ./blockstor-keyring.yaml -keyring-namespace cozy-linstor
shred -u /run/linstor-pass
```

Конвертер расшифровывает каждый пароль LUKS с помощью парольной фразы LINSTOR и заново шифрует его новым мастер-ключом Blockstor. Файл `./blockstor-keyring.yaml` содержит объект Secret со связкой ключей, в которой хранится этот ключ. Он защищён той же парольной фразой LINSTOR, поэтому существующий Secret `linstor-passphrase` используется и для разблокировки Blockstor. На узлах ничего делать не нужно: ни добавлять слот для ключа, ни считывать ключ из ядра. Важно указать `-keyring-namespace cozy-linstor`, поскольку по умолчанию используется `blockstor-system`.

Если томов LUKS нет, уберите последние три флага. Без них конвертер отклонит дамп с томами LUKS. Он также отклонит парольную фразу, если у кластера её никогда не было.

Прочитайте целиком отчёт, выведенный в stderr. Каждая строка `warning:` указывает на то, что конвертер не стал делать предположений. Убедитесь, что для каждого определения ресурса с LUKS отчёт подтверждает перенос паролей. Разберите каждую строку `no DRBD port`: реплика, порт которой неизвестен, получит новый порт и переподключится при принятии под управление. В дальнейшем изменить порт реплики Blockstor нельзя. В руководстве перечислено всё, что пропускает конвертер, в том числе определения ресурсов с внешними метаданными DRBD.

Прежде чем продолжить, выполните [предварительные проверки](https://github.com/cozystack/blockstor/blob/v0.4.1/docs/linstor-migration.md#pre-flight-do-all-of-these-before-touching-anything) имён из руководства для преобразованных манифестов. Blockstor находит тома на диске по имени. Если имя тома с единственной репликой не совпадёт, вместо него появится новый пустой диск.

Затем примените объект Secret со связкой ключей. Он должен существовать до первого запуска контроллера Blockstor. Если контроллер найдёт Secret с парольной фразой, но не найдёт связку ключей, он создаст свою, с которой преобразованные тома не откроются.

```bash
kubectl apply -f ./blockstor-keyring.yaml
```

## 5. Ожидание: разверните Blockstor с остановленным контроллером

Задайте бэкенд и первый этап миграции одним изменением:

```bash
kubectl patch packages.cozystack.io cozystack.cozystack-platform --type=merge -p '{
  "spec": {
    "components": {
      "platform": {
        "values": {
          "storage": {
            "backend": "blockstor",
            "acknowledgeBackendChange": "blockstor",
            "blockstorMigration": "hold"
          }
        }
      }
    }
  }
}'
kubectl -n cozy-linstor wait hr/linstor --for=condition=Ready --timeout=15m
```

`acknowledgeBackendChange` подтверждает именно это переключение. Без данного параметра платформа не позволит сменить бэкенд работающего кластера. Когда объект HelmRelease `linstor` перейдёт в состояние `Ready`, API-сервер и сателлиты Blockstor будут работать, а у Deployment контроллера будет состояние 0/0. В piraeus ничего не изменится. Релиз сохраняет нулевое число реплик контроллера, поэтому повторная попытка обновления его не запустит.

## 6. Примените преобразованные манифесты

Сначала убедитесь, что в кластере находится связка ключей, полученная при преобразовании. Значение `keyID` в `keyring.json` объекта Secret должно совпадать с `luksKey.keyID` в манифестах:

```bash
kubectl -n cozy-linstor get secret blockstor-master-key -o jsonpath='{.data.keyring\.json}' | base64 -d | jq -r '.keyID'
grep -m1 'keyID:' ./blockstor-manifests.yaml
```

Команда `blockstor encryption list-passphrases` пока не позволяет это проверить: при нулевом числе реплик контроллера она выводит `encryption: unset`.

Затем примените все манифесты на стороне сервера одной командой:

```bash
kubectl apply --server-side --field-manager=linstor-migrate -f ./blockstor-manifests.yaml
```

Используйте применение на стороне сервера. `ControllerConfig/default` содержит общекластерные настройки DRBD из LINSTOR. Если применить объект на стороне клиента, последующее применение на стороне сервера может перехватить управление этими полями и удалить их. После этого сателлиты переключат все ресурсы на настройки по умолчанию прямо на действующих соединениях. Применяйте все манифесты вместе, чтобы все реплики одного определения ресурса поступили одновременно.

Контроллер всё ещё остановлен, поэтому созданные объекты пока ни на что не повлияли.

## 7. Передайте тома под управление Blockstor

Запустите контроллер Blockstor:

```bash
kubectl patch packages.cozystack.io cozystack.cozystack-platform --type=merge \
  -p '{"spec":{"components":{"platform":{"values":{"storage":{"blockstorMigration":"adopt"}}}}}}'
```

Дождитесь, пока принятие томов под управление завершится, и проверьте следующее:

- `blockstor r l --faulty` не выдаёт результатов;
- каждая реплика с диском имеет статус `UpToDate`, и ни на одной не началась неожиданная повторная синхронизация (`out-of-sync` остаётся равным 0);
- ни у одного объекта `Resource` нет события `AdoptedPeerWithoutResource` типа `Warning`;
- для томов LUKS команда `blockstor encryption list-passphrases` выводит идентификатор ключа, проверенный на шаге 6, и ни у одного объекта `Resource` нет события `LUKSKeyMismatch` или `MasterKeyLocked`;
- вывод `drbdsetup show` на каждом узле совпадает с файлом `drbd-before-<node>.txt`, сохранённым на шаге 3, за исключением изменений, указанных в отчёте конвертера.

Полный список приведён в разделе [проверки](https://github.com/cozystack/blockstor/blob/v0.4.1/docs/linstor-migration.md#verify-before-declaring-done) руководства. Не продолжайте, пока не пройдены все проверки: это последний шаг, с которого ещё можно выполнить откат.

## 8. Завершите миграцию: переключите CSI на Blockstor

Удалите параметр `blockstorMigration`:

```bash
kubectl patch packages.cozystack.io cozystack.cozystack-platform --type=merge \
  -p '{"spec":{"components":{"platform":{"values":{"storage":{"blockstorMigration":null}}}}}}'
```

`LinstorCluster` переключится во внешний режим. piraeus-operator удалит linstor-controller, перенаправит linstor-csi на API-сервер Blockstor и выполнит поэтапную замену подов CSI на узлах. linstor-scheduler и linstor-gui переключатся на Blockstor в рамках того же изменения. Каждый из них может однократно сообщить об ошибке `UpgradeFailed` с текстом `the LinstorCluster has no spec.externalController.url yet` и самостоятельно восстановиться примерно через 30 секунд.

После этого шага документированного способа отката нет.

## 9. Восстановите работу контроллера CSI

piraeus-operator перенаправляет контроллер CSI, но сохраняет нулевое число реплик. Восстановите число реплик, записанное на шаге 1:

```bash
kubectl -n cozy-linstor scale deploy/linstor-csi-controller --replicas=<count from step 1>
```

Создайте тестовый PVC и убедитесь, что он привязался к тому, а существующий PVC по-прежнему монтируется в режиме чтения и записи. С этого момента новые тома существуют только в Blockstor.

## Откат

До шага 7 включительно можно вернуться на LINSTOR:

1. Одним изменением задайте для `storage` значение `{backend: linstor, acknowledgeBackendChange: linstor}` без `blockstorMigration` и дождитесь готовности HelmRelease `linstor`. Он удалит контроллер, API-сервер и сателлиты Blockstor.
2. Установите число реплик `linstor-controller` равным 1.
3. Разблокируйте контроллер командой `linstor encryption enter-passphrase`, передав ей `MASTER_PASSPHRASE` из объекта Secret `linstor-passphrase`. До разблокировки существующие тома LUKS продолжают работать, но создать новый том LUKS нельзя.
4. Восстановите число реплик `linstor-csi-controller` до значения, записанного на шаге 1.

LINSTOR возобновит работу с объектами базы данных, оставшимися в кластере. Данные на дисках не менялись, поэтому для большинства реплик откат затрагивает только плоскость управления. Исключение — реплика LUKS, которую Blockstor уже перевёл на собственное устройство dm-crypt, например после перезагрузки узла. Как освободить такую реплику, описано в разделе [отката](https://github.com/cozystack/blockstor/blob/v0.4.1/docs/linstor-migration.md#rollback) руководства.

Пользовательские ресурсы Blockstor остаются после отката, и при работе через LINSTOR их никто не читает. Не удаляйте их обычной командой `kubectl delete`: сателлит Blockstor удерживает финализатор на каждом объекте `Resource` и `Snapshot`. Если удалить такой объект, при следующем запуске сателлита соответствующий том будет уничтожен, даже если его использует LINSTOR. Чтобы повторить миграцию, начните с шага 1 и создайте новый дамп. В [README пакета linstor](https://github.com/cozystack/cozystack/blob/main/packages/system/linstor/README.md#moving-a-linstor-cluster-to-blockstor) описано, что делать с оставшимися объектами и существующей связкой ключей при повторной попытке.
