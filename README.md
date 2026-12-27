# geofiles-vpn

Автоматическая сборка отфильтрованных `geosite.dat` и `geoip.dat` из опубликованных upstream-релизов Loyalsoldier, генерация конфигурации Happ и deeplink.

## Файлы репозитория

- `.github/workflows/build.yml` — проверка изменений, загрузка закреплённых upstream-версий, фильтрация protobuf, проверки и публикация GitHub Release.
- `happ-config.json` — шаблон конфигурации Happ. Поля `Geoipurl`, `Geositeurl`, `LastUpdated` и `DirectSites` заполняются автоматически.
- `categories.txt` — единственный список категорий для `geosite.dat` и Happ `DirectSites`.
- `build-state.json` — автоматически создаваемое workflow состояние последней успешно опубликованной сборки. Файл коммитится только после успешной публикации Release.

Сгенерированные файлы (`geosite.dat`, `geoip.dat`, контрольные суммы, `happ.json` и `happ.deeplink`) не коммитятся в ветку. Они публикуются только как assets GitHub Release.

## Фильтрация DAT

- `geosite.dat`: категории из `categories.txt`, которые найдены в upstream, плюс обязательная категория `cn`.
- `geoip.dat`: всегда только категории `private` и `cn`.
- Сопоставление названий категорий выполняется без учёта регистра.
- Не найденные в upstream geosite категории пропускаются, а не останавливают сборку.
- `cn` включается в оба DAT-файла, но не используется в правилах маршрутизации Happ.
- Список ненайденных geosite-категорий указывается в описании GitHub Release.

`categories.txt` не должен содержать `cn`. Workflow остановит сборку с ошибкой, если эта категория туда попадёт.

## Happ

Настройки маршрутизации редактируются в `happ-config.json`. Workflow автоматически формирует:

- `Geoipurl` и `Geositeurl` — ссылки на DAT-файлы именно создаваемого Release;
- `LastUpdated` — текущий Unix timestamp в UTC;
- `DirectSites` — массив `geosite:<категория>`, сформированный только из категорий `categories.txt`, фактически найденных и включённых в `geosite.dat`. Опечатки и отсутствующие категории в маршрутизацию не попадают.

`DirectIp` остаётся фиксированным: `geoip:private`. Категория `cn` не добавляется ни в `DirectSites`, ни в `DirectIp`.

Затем создаются `happ.json` и `happ.deeplink` (`happ://routing/onadd/...`). Deeplink содержит тот же JSON, что и `happ.json`.

Для автообновления конфигурации в Happ используется постоянный URL:

`https://github.com/Nishebro/geofiles-vpn/releases/latest/download/happ.json`

Ссылки на DAT внутри `happ.json` закреплены за конкретным Release, поэтому конфигурация и геофайлы всегда относятся к одной сборке.

## Когда создаётся Release

Ежедневный запуск проверяет:

1. Изменился ли latest Release tag `Loyalsoldier/domain-list-custom`.
2. Изменился ли latest Release tag `Loyalsoldier/geoip`.
3. Изменилось ли содержимое `categories.txt`.
4. Изменилось ли содержимое `happ-config.json`.

Если ничего не изменилось, workflow завершится сообщением `No changes detected. Release skipped.` без скачивания DAT и без создания нового Release. Содержимое upstream DAT ежедневно не хешируется: для upstream-изменений отслеживаются именно теги релизов.

Запуск через **Actions → Build geo files → Run workflow** всегда принудительно выполняет сборку, даже если изменений нет.

Для сравнения используются ровно четыре поля `build-state.json`: `geosite_tag`, `geoip_tag`, `categories_sha256` и `happ_config_sha256`. URL upstream-релизов и скачивания формируются из репозитория и тега непосредственно во время запуска и в state-файл не записываются. После успешной публикации Release workflow сохраняет только эти четыре поля. При ошибке сборки или публикации состояние не обновляется, поэтому следующая ежедневная проверка повторит попытку. Изменение самого `build.yml` не является отдельным условием пересборки. Одновременные запуски сериализованы через concurrency.

## Проверки перед публикацией

Workflow останавливается с ошибкой, если:

- отсутствует или пуст любой обязательный входной файл, DAT или checksum;
- фильтрация не дала результата;
- SHA256 не совпадает;
- итоговый JSON не разбирается;
- `DirectSites` не соответствует категориям, фактически найденным в `geosite.dat`;
- `cn` попала в правила маршрутизации Happ;
- deeplink не декодируется или содержит конфигурацию, отличную от `happ.json`;
- ссылки Happ не указывают на DAT-файлы текущего Release;
- любой из шести публикуемых assets отсутствует или пуст.

GitHub Release создаётся только после успешного прохождения проверок.

## Запуск и права

Workflow запускается ежедневно в 22:30 UTC или вручную через **Actions → Build geo files → Run workflow**.

Для публикации релизов и коммита `build-state.json` в настройках репозитория должно быть разрешено **Settings → Actions → General → Workflow permissions → Read and write permissions**.

В каждом Release публикуются:

- `geosite.dat`
- `geoip.dat`
- `geosite.dat.sha256sum`
- `geoip.dat.sha256sum`
- `happ.json`
- `happ.deeplink`
