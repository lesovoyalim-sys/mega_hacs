# Карта репозитория `mega_hacs`

Рабочая карта для разработки интеграции **MegaD** для Home Assistant.
Составлена 07.12.2026 против **HA Core 2026.12.0** (актуальный релиз).
Если что-то в коде поменялось — правь и этот файл.

> **Статус на 2026.12.0 (проверено):** интеграция **не импортируется** —
> `from homeassistant.helpers.service import bind_hass` → `ImportError`
> (декоратор переехал в `homeassistant.loader`). Одна правка — и импорт проходит.
> Подробности и остальные замечания — в разделе 6 и 7.

---

## 1. Что это за проект

- Кастомная интеграция HA (HACS), домен `mega`, железо [MegaD-2561 / MegaD-328](https://www.ab-log.ru).
- Цепочка форков: `andvikt/mega_hacs` → `Pshatsillo/mega_hacs` → **этот репозиторий**
  (`github.com/lesovoyalim-sys/mega_hacs`).
- Апстрим заморожен с декабря 2024; здесь поддерживается совместимость с новыми Core.
- Язык кода — Python, стиль «как в апстриме» (минимум рефакторинга, чтобы не ломать
  `unique_id` и записи конфигурации).
- Документация — MkDocs (`mkdocs.yml` + `docs/`), публикуется на GitHub Pages из `master`.
- CI: `.github/workflows/hassfest.yaml` (валидация структуры), `validate.yaml` (HACS),
  `main.yml` (сборка документации).
- Тестов **нет**. Линтера/форматтера в репозитории нет.

Железо/логика в двух словах: контроллер — HTTP-устройство. HA **опрашивает** его порты
(`GET /sec/?pt=N&cmd=get`) и одновременно **принимает** от него HTTP-пуши на `/mega`
(`pt=…&m=…&v=…`), когда вход сработал.

---

## 2. Структура репозитория

```
.
├── custom_components/mega/          ← весь код интеграции (только это идёт в HACS)
│   ├── __init__.py       (319)  точка входа: YAML-схема, сервисы, setup/unload/migrate
│   ├── hub.py            (759)  MegaD — «мозг»: HTTP-клиент, очередь, опрос, reconfigure
│   ├── entities.py       (532)  базовые классы сущностей (CoordinatorEntity + RestoreEntity)
│   ├── light.py          (368)  MegaLight (диммер/реле), MegaRGBW (RGB(W), WS281x)
│   ├── switch.py          (68)  MegaSwitch — тот же MegaOutPort, другой domain
│   ├── binary_sensor.py  (101)  MegaBinarySensor — входы/кнопки, события
│   ├── sensor.py         (336)  Mega1WSensor, MegaI2C, фильтрация значений
│   ├── http.py           (172)  MegaView — приём пушей от контроллера на /mega
│   ├── config_flow.py    (151)  UI-настройка + OptionsFlow
│   ├── config_parser.py   (68)  парсинг HTML-страницы порта меги (типы портов)
│   ├── i2c.py            (156)  парсинг страницы I2C Scan, каталог i2c-датчиков
│   ├── tools.py          (128)  make_ints, int_ignore, PriorityLock, map_reorder_rgb
│   ├── const.py           (90)  константы, PLATFORMS, REMOVE_CONFIG, RGB_COMBINATIONS
│   ├── exceptions.py      (16)  CannotConnect / InvalidAuth / DuplicateId / NoPort
│   ├── manifest.json            domain, version, requirements (bs4, lxml)
│   ├── strings.json             тексты конфиг-флоу (ru/en/uk — в translations/)
│   ├── services.yaml            описания сервисов mega.save / get_port / run_cmd
│   └── translations/{ru,en,uk}.json
├── docs/                        MkDocs: index, settings, http, yaml, i2c, smooth,
│                                blueprints, events, services, debug
├── PATCHNOTES.md                журнал отличий от апстрима (что и почему правили)
├── BUGS.md                      трекер багов (B-001…), статусы и важность
├── TASKS.md                     трекер задач (T-001…), очередь и бэклог
├── hacs.json                    манифест HACS, min HA 2024.12.0
├── .bumpversion.cfg             версия в manifest.json ("version": "v1.2.0")
├── mkdocs.yml                   навигация документации
├── install.sh                   установка копированием из git
└── readme.md                    короткая шапка + ссылка на docs
```

**Карта документации** (полезна, т.к. описывает пользовательский контракт):

| Файл | О чём |
|---|---|
| `docs/settings.md` | как добавить мегу, `srv`/`script` на контроллере |
| `docs/http.md` | обратная связь, шаблоны ответа, «имитация ответа» |
| `docs/yaml.md` | **полный справочник** YAML-кастомизаций (`name`, `invert`, `range`, `smooth`, `filter_*`, `led`, …) |
| `docs/i2c.md` | список поддерживаемых i2c-датчиков (сверять с `i2c.py::i2c_classes`) |
| `docs/smooth.md` | аппаратное/программное диммирование |
| `docs/events.md` | события `mega.binary` / `mega.sensor` |
| `docs/services.md` | сервисы |
| `docs/debug.md` | как включить debug-лог |
| `docs/blueprints.md` | шаблоны автоматизаций |

---

## 3. Архитектура и потоки данных

```
                    ┌──────────────────────────── Home Assistant ────────────────────────────┐
   YAML (config) ──►│ async_setup()  → hass.data[DOMAIN] = {__custom, __http, __all}          │
                    │                → MegaView('/mega') + сервисы save/get_port/run_cmd     │
   UI config entry ►│ async_setup_entry()                                                    │
                    │   get_hub() → MegaD(...)   ← data + options                            │
                    │   _add_mega(): get_fw(), authenticate(), mqtt_id                       │
                    │   hub.start() (no-op)                                                  │
                    │   async_forward_entry_setups(PLATFORMS) ──► light/switch/binary/sensor  │
                    │   hub.updater.async_refresh()  (первый опрос)                          │
                    └───────▲──────────────────────────────┬─────────────────────────────────┘
                            │                              │
             push HTTP GET  │                              │ poll каждые scan_interval
             /mega?pt=…&m=  │                              ▼
                    ┌───────┴───────┐              ┌───────────────┐
                    │  MegaView     │              │ MegaD.request │──HTTP──► MegaD
                    │  http.py      │              │  hub.py       │◄──text──
                    └───────┬───────┘              └───────┬───────┘
                            │ callbacks[hub_id][port]      │
                            ▼                              ▼
                    ┌──────────────────────────────────────────────┐
                    │ mega.values — единый кэш состояний (dict)    │
                    │  int-порт → {'value': …} | str-порт "33e1"   │
                    │  i2c → ключ-кортеж params                    │
                    └───────┬───────────────────────┬──────────────┘
                            │                       │
                  MegaPushEntity.__update    native_value / brightness / is_on
                  → async_write_ha_state     (ленивое чтение из values)
                  → события mega.binary
```

### 3.1 Точка входа — `__init__.py`

- `CONFIG_SCHEMA` (стр. 118) — только YAML-кастомизации; HA валидирует и **применяет
  дефолты** до вызова `async_setup`, поэтому `default=1` у `smooth` и т.п. реально работают.
- `async_setup` (157): складывает YAML в `hass.data[DOMAIN][CONF_CUSTOM]`, создаёт
  `MegaView`, регистрирует 3 сервиса. Работает всегда, даже без записей.
- `async_setup_entry` (209): `_add_mega` → `hub.start()` → платформы → первый опрос.
- `updater` (221): любое обновление записи → `async_reload(entry_id)`.
- `async_remove_entry` (235) / `async_unload_entry = async_remove_entry` (255):
  **один и тот же код** на удаление и на выгрузку. Чистит `hass.data`, снимает платформы,
  останавливает hub.
- `async_migrate_entry` (258): идёт на контроллер, перезаписывает `data` результатом
  `get_config()`. `ConfigFlow.VERSION = 27` — миграция не должна запускаться
  (записи созданы бетой 27); трогать VERSION без причины нельзя (см. PATCHNOTES п.3).
- Внутренние реестры: `_hubs`, `_subs`, `_POLL_TASKS` — фактически мёртвые/частично
  используемые (см. раздел 7).

### 3.2 Hub — `hub.py::MegaD`

Единственная точка общения с контроллером. Ключевое:

| Метод | Назначение |
|---|---|
| `request(**)` (296) | собирает URL из kwargs (`pt=1&cmd=get`), 3 попытки, 5 c таймаут, под `PriorityLock` |
| `parse_response` (329) | `"a:1;b:2"` → `{'value': {...}}`, `ON/OFF` → `{'value': 'ON'}`, иначе → `{'value': ret}` |
| `get_port` (350) | запрос порта + запись в `values`; для `cmd=list` сначала шлёт `conv` и ждёт |
| `get_all_ports` (375) | `cmd=all` → `values[0..N]` |
| `poll` (252) | i2c → extenders → all ports → 1-wire (`list`) → ds2413; `updater` дергает по таймеру |
| `customize` (199) | **ленивое** чтение YAML-кастомизации хаба (`hass.data[DOMAIN][__custom][id]`) |
| `get_config` (508) | главный «сканер»: обходит порты 0..nports, парсит HTML, собирает `data` записи |
| `reload` (662) | `get_config` + `async_update_entry` (+ опционально `async_reload`) |
| `smooth_dim` (688) | плавное диммирование нескольких портов одной командой (HW/SW/WS) |
| `get_mqtt_id` (278) | скрейпит `?cf=2`, ищет `input[name=mdid]`; это **не MQTT**, а id для роутинга пушей |
| `authenticate` (441) | `GET /sec` → «Unauthorized» в теле |

`MegaD.updater` — `DataUpdateCoordinator` с `update_method=self.poll`,
`update_interval = scan_interval секунд`, либо `None` при `scan_interval == 0`
(тогда обновления только по пушам + `get_port`-сервис).

### 3.3 `values` — единый кэш

`hub.values` — обычный dict, ключи разного типа:

| Тип порта | Ключ | Значение |
|---|---|---|
| реле/шим/вход | `int` | результат `parse_response`: `{'value': '1'}` / `{'value': {'m':1,'click':0}}` |
| порт расширителя | `str` `"33e1"` | `'ON'/'OFF'` или число (шим) |
| ds2413 | `int` (порт) | `{'value': {addr: "0/1", …}}` |
| i2c | **кортеж** `tuple(params.items())` | строка из контроллера |

Любая запись в `values` — «источник правды» для свойств сущностей (`is_on`,
`brightness`, `native_value`), поэтому при ручном опросе (`mega.get_port`) состояние
обновляется само.

### 3.4 Обратный канал — `http.py::MegaView`

- URL `/mega`, `requires_auth = False`, доступ по `allowed_hosts` (127.0.0.1/::1 + хосты хабов).
- Роутинг: `X-Real-IP` (proxy_pass) → `request.remote` → `mdid` из query → первый хаб.
- `st=1` — контроллер перезагрузился: `later_restore()` через 0.2 c → `restore_states()`
  (если включено) и `hub.reload()` (пересканировать порты).
- Обычное событие: пишет `values[port]`, дергает `callbacks[hub_id][port]`,
  рендерит `response_template`/`def_response`, возвращает ответ контроллеру.
- `fake_response = True` (по умолчанию): вместо ответа HA **сама** отправляет команду
  обратно контроллеру (обход разбиения ответа на пакеты; см. `docs/http.md`).
- Расширители: сообщения с ключами `ext…` мапятся на `"<pt>e<N>"`, `m` инвертируется.

### 3.5 Сущности — `entities.py`

```
CoordinatorEntity + RestoreEntity
└── BaseMegaEntity          unique_id/name/customize/device_info/available
    └── MegaPushEntity      подписка на push, события mega.binary (click/m/long)
        └── MegaOutPort     is_on/brightness/range/invert/smooth, команды в мегу
            ├── MegaLight   (+ LightEntity)  ONOFF | BRIGHTNESS
            └── MegaSwitch  (+ SwitchEntity)
BinarySensorEntity + MegaPushEntity → MegaBinarySensor
MegaPushEntity + SensorEntity       → FilterBadValues → MegaI2C / Mega1WSensor
LightEntity + BaseMegaEntity        → MegaRGBW (RGB/RGBW, WS281x)
```

Важные свойства:
- `unique_id` (68): `mega_{mega.id}_{port}` + `_{id_suffix}`; у `Mega1WSensor`
  ещё `_{key}`. **Менять формулу нельзя** — потеряются сущности/история/автоматизации.
- `name` (166): YAML `name` → иначе `{id}_{порт}` (или `{id}_p{порт}`).
- `customize` (126): YAML-кастомизация порта + переопределение по `entity_id`
  (`mega.entities:`), с учётом `addr_a/_b` у ds2413.
- `available` = `mega.online` (по времени последнего опроса).
- `device_info` (145): одно устройство на мегу, `identifiers={(DOMAIN, "mega<id>")}`,
  `configuration_url` на веб-интерфейс контроллера.
- `async_added_to_hass` (180) восстанавливает последнее состояние (`RestoreEntity`).

### 3.6 Жизненный цикл

1. Добавление в UI → `ConfigFlow.async_step_user` → `hub.get_config()` → `async_create_entry`.
2. Старт HA → `async_setup_entry` → платформы читают `config_entry.data`
   (`light` / `binary_sensor` / `sensor` / `i2c`) и создают сущности.
3. Работа: опрос по таймеру + пуши; команды — сразу в `hub.request(..., priority=-1)`
   (переключатели вне очереди, чтобы свет реагировал мгновенно).
4. Правка настроек → `OptionsFlow` → `async_update_entry` → `updater()` → `async_reload`.
5. Перезагрузка меги → `st=1` → `hub.reload()` (обновление `data` записи) → `async_reload`.
6. Удаление записи → `async_remove_entry`.

---

## 4. Модель данных

### 4.1 `ConfigEntry.data` (то, что видит `async_setup_entry`)

Пишется `MegaD.get_config()` + `STEP_USER_DATA_SCHEMA`:

| Ключ | Тип | Смысл |
|---|---|---|
| `id`, `host`, `password` | str | из UI |
| `mqtt_id` | str | `mdid` из прошивки (роутинг пушей) |
| `new_naming` | bool | `True` у новых записей: порты `f"{port:02}"`, расширители `f"{pt:02d}e{n:02d}"` |
| `scan_interval` | int | секунды; `0` = без автоопроса |
| `nports` | int | сколько портов сканировать (по умолчанию 37) |
| `poll_outs`, `update_all`, `fake_response`, `force_d`, `restore_on_restart`, `protected`, `allow_hosts`, `update_time` | bool/str | поведение |
| `light` | `{port: [{...}]}` | реле/шим/ds2413/расширители |
| `binary_sensor` | `{port: [{}]}` | цифровые входы |
| `sensor` | `{port: [{key, unit_of_measurement, device_class, id_suffix, http_cmd}]}` | 1-wire/ADC/DHT |
| `i2c` | `{port: [{id_suffix, device_class, params, unit_of_measurement}]}` | i2c-датчики |
| `extenders` | `[port]` | порты, где сидят расширители |
| `ext_in` | `{inta: port}` | вход прерывания расширителя → порт |
| `ext_acts` | `{"33e1": "action"}` | `act` портов расширителя |
| `i2c_sensors` | `[{params…}]` | что опрашивать на i2c |
| `smooth` | `[port]` | порты с аппаратным smooth |

`REMOVE_CONFIG` (`const.py:78`) — ключи, удаляемые перед полной перезаписью `data`
в `hub.reload()`. Если добавляешь новый раздел в `get_config` — добавь его и сюда.

### 4.2 Адресация портов

| Что | Как выглядит |
|---|---|
| обычный порт | `int` 0..37 |
| порт расширителя | `"33e1"` (старое) / `"33e01"` (`new_naming`) |
| ds2413 | тот же `int` порта + `addr` + `index` (0/1), `id_suffix = "<addr>_a"/"_b"` |
| i2c | `int` порта + `id_suffix = "<dev>_<suffix>"`, `params` — query-параметры запроса |
| 1-wire | `int` порта + `key` = тип (`temp`/`hum`) или адрес датчика |

### 4.3 `unique_id` — **не менять**

`mega_{id}_{port}[_{id_suffix}]`, RGBW — `mega_{id}_{led_name}`.
Смена формулы = новые сущности, потеря истории и связей в дашбордах/автоматизациях.
Это же правило записано в `PATCHNOTES.md`.

### 4.4 YAML-кастомизации (`CONF_CUSTOM`)

Путь: `hass.data[DOMAIN]["__custom"]`, вид:

```yaml
mega:
  entities:                     # кастомизация по entity_id (рекомендуемый способ)
    sensor.kitchen_temp:
      filter_high: 40
  megaid1:                      # по порту
    led: { led1: {ports: [10,12,15], smooth: 2} }
    10: {domain: switch, invert: true}
    def_response: "{% if m==2 %}1:0{% endif %}"
    allow_hosts: [192.168.1.20]
```

Читается лениво (`MegaD.customize`, `BaseMegaEntity.customize`) — правки YAML
применяются без перезагрузки записи (кроме тех, что влияют на создание сущностей:
`skip`, `domain`, `name`).

---

## 5. Функциональность → где лежит

| Фича | Файл / точка входа |
|---|---|
| Добавление меги, options | `config_flow.py` (`ConfigFlow`, `OptionsFlowHandler`) |
| Автообнаружение портов | `hub.py::get_config` + `config_parser.py::parse_config` |
| Типы портов (HTML меги) | `config_parser.py`: `DIGITAL_IN`, `RELAY_OUT`, `PWM_OUT`, `DS2413`, `MCP230`, `PCA9685`, `OWIRE_BUS` |
| I2C Scan | `i2c.py::parse_scan_page`, каталог `i2c_classes` |
| Опрос | `hub.py::poll` (+ `get_all_ports`, `_update_i2c`, `_update_extender`, `_get_ds2413`) |
| Приём пушей | `http.py::MegaView.get` |
| Шаблоны ответа | `http.py` (`templates`, `def_response`, `force_d`) |
| События нажатий | `entities.py::MegaPushEntity.__update` (`mega.binary`) |
| Плавное диммирование | `entities.py::MegaOutPort` (`smooth_dim`, `_set_dim_brightness`) + `hub.py::smooth_dim` |
| RGB/RGBW и WS281x | `light.py::MegaRGBW`, `tools.py::map_reorder_rgb` |
| RGB из трёх диммеров | YAML `led.ports` + `MegaRGBW` |
| DS2413 | `hub.py::get_config`, `entities.py` (`index`, `cmd_port`), `docs` |
| Расширители 16I/16R/16PWM | `hub.py::get_config` (`MCP230`/`PCA9685`), `http.py` (`ext*`) |
| Фильтрация выбросов | `sensor.py::FilterBadValues` + YAML `filter_*` |
| Hex→float, шаблоны конверсии | `sensor.py` (`CONF_HEX_TO_FLOAT`, `CONV_TEMPLATE`) |
| Восстановление после ребута | `http.py::later_restore` → `hub.restore_states` |
| Сервисы | `__init__.py` (`save`, `get_port`, `run_cmd`) + `services.yaml` |
| Реконфигурация по кнопке | `OptionsFlow` с `reload=True` → `hub.reload()` |

---

## 6. Совместимость с Home Assistant Core

Целевая версия на сегодня — **2026.12.0** (`hacs.json` пока объявляет минимум 2024.12.0,
реально проверять надо на обоих концах).

### Проверено вживую (venv с HA 2026.12.0, `python -c "import custom_components.mega"`)

| Что | Результат |
|---|---|
| `from homeassistant.helpers.service import bind_hass` | ❌ **ImportError** — переехало в `homeassistant.loader.bind_hass`; блокирует загрузку интеграции |
| `config_entries.CONN_CLASS_ASSUMED` | ⚠️ работает через deprecated-alias, удаление **2027.5** |
| `const.CONCENTRATION_PARTS_PER_MILLION` | ⚠️ deprecated → `UnitOfRatio.PARTS_PER_MILLION`, удаление **2027.8** |
| `const.CONCENTRATION_PARTS_PER_CUBIC_METER` | ⚠️ deprecated → `"p/m³"`, удаление **2027.8** (импорт не используется) |
| `light.PLATFORM_SCHEMA`, `LightEntityFeature`, `ColorMode` | ✅ есть |
| `Entity.supported_features`, `state_attributes`, `async_write_ha_state` | ✅ есть |
| `StateMachine.async_set` (`hub._warn_offline`) | ✅ есть |
| `DataUpdateCoordinator(...)`, `CoordinatorEntity`, `RestoreEntity` | ✅ сигнатуры совместимы |
| `HomeAssistantView` + `hass.http.register_view` | ✅ есть (`helpers/http.py`, `components/http/server.py`) |
| `DeviceInfo(model_id=…)`, `async_forward_entry_setups` | ✅ есть |
| `OptionsFlow` без `__init__` (`self.config_entry` — свойство) | ✅ (это уже поправлено в 1.2.0) |

### Точки, которые надо перепроверять при каждом апдейте Core

- `homeassistant.components.light`: `SUPPORT_*` уже удалены — не возвращать.
- `homeassistant.config_entries`: `CONN_CLASS_*`, `OptionsFlow.config_entry`, хуки.
- `homeassistant.helpers.service` / `loader` (`bind_hass`, `async_call`).
- `homeassistant.const`: константы единиц (сейчас массово переезжают в `UnitOf*`).
- `DataUpdateCoordinator` (`config_entry=` стоит передавать явно; без него берётся
  из контекста `current_entry`, а вне setup-контекста его нет).
- `Entity`-свойства: `name`, `unique_id`, `supported_features`, `state_attributes`,
  `device_info` — постепенно заменяются на `_attr_*`/`entity_description`.
- `async_unload_platforms` vs `async_forward_entry_unload`.

Быстрый способ проверить себя: скачать wheel нужной версии и импортировать модуль
(см. раздел 8).

---

## 7. Известные проблемы и риски

> Ниже — анализ; **оперативный учёт** этих проблем ведётся в [BUGS.md](BUGS.md)
> (статусы, важность, кто/когда исправит), план работ — в [TASKS.md](TASKS.md).

### 7.1 Блокеры/баги, проверенные при разборе кода

1. **`__init__.py:14` — `bind_hass`.** Единственный жёсткий блокер на 2026.12.0.
   Лечится `from homeassistant.loader import bind_hass`.
2. **`config_flow.py:121` — «зомби-хаб».** `await get_hub(self.hass, cfg)` создаёт
   **новый** `MegaD`, который в `MegaD.__init__` перезаписывает
   `http.hubs[host] = self`. Дальше судьба зависит от того, заметит ли HA изменение
   записи: если `data` реально поменялись — сработает listener и запись перезагрузится
   (зомби живёт до конца reload); если `data` те же (`async_update_entry` не уведомляет
   слушателей) — пуши контроллера навсегда уходят в выброшенный объект, и живые
   обновления входов ломаются до ручной перезагрузки записи.
3. **Утечка update-listener'ов.** `entry.add_update_listener(updater)` вызывается
   в каждом `async_setup_entry`, а `async_remove_entry`/`async_unload_entry` его не
   снимает (`_subs` только пишется, `hub.subs` всегда `None`). После N reload'ов
   одно обновление записи вызывает N reload'ов.
4. **`hub.py:601` — недостижимая ветка.** `if cfg.pty == "4": …` идёт раньше
   `elif cfg.pty == "4" and cfg.m == "2": continue`, поэтому порты, которые хотели
   исключить из I2C-сканирования (SCL), всё равно сканируются.
5. **`sensor.py:290` — `self.fill_na == 'fill_na'`.** Допустимые значения — `last`/`none`,
   сравнение никогда не истинно: в `Mega1WSensor` режим `none` не работает.
6. **`entities.py:133–141` — мутация глобального конфига.** `c.update(c_entity_id)`
   пишет в dict, который лежит в `hass.data[DOMAIN][CONF_CUSTOM]`; плюс `c` может быть
   не-dict (когда `name` задан маппингом по ключу) → `AttributeError`.
7. **`__init__.py:202` — `raise Exception("not authentificated")`.** Нужен
   `ConfigEntryNotReady`, иначе HA не сделает retry при недоступной меге.
8. **`http.py:149`** — создаётся `Response(...)` и выбрасывается; фактически view
   возвращает `str` (HA оборачивает сам). Мёртвый код, легко запутаться.
9. **`http.py:75–84`** — в обработчике `IndexError` читается `request.query["mdid"]`
   без проверки → `KeyError` внутри except.
10. **`entities.py:62`** — `self.config_entry = config_entry`; такого свойства у `Entity`
    больше нет (есть у `EntityPlatform`), и значение нигде не читается. Безвредно,
    но при будущих правках легко принять за рабочую связь с записью.

### 7.2 Хрупкие места (сломается при рефакторинге/апдейте)

- `tools.py::PriorityLock` наследует `asyncio.Lock` и лезет в приватные
  `_locked`/`_waiters`/`_loop`; на Python 3.14 работает, но это не гарантия.
- `config_parser.py` и `i2c.py` парсят **HTML** веб-интерфейса меги:
  `select[name=…]`, `a[text="I2C Scan"]`, `href` с `i2c_dev`. Смена прошивки/локали — сломает.
- `get_config` пишет в `defaultdict` и полагается на строковые ключи портов
  (`"33e1"`), которые потом сравниваются с `int` в других местах (`ports`, `values`).
- `MegaRGBW.__init__` делает `self.customize[CONF_SMOOTH]` (KeyError, если LED-конфиг
  пришёл не через `CONFIG_SCHEMA`).
- Смешение `light`-сущностей и реле/шимов в одном списке `config_entry.data["light"]`
  (`switch.py` фильтрует по `customize[domain]`).
- `hub.reload()` вызывается из HTTP-вью (контекст запроса) и пишет запись —
  возможна реэнтерабельность с `updater()`.
- В `async_remove_entry` используется `async_forward_entry_unload` вместо
  `async_unload_platforms` (HA рекомендует второе).

### 7.3 Мёртвый код / мусор

- `entities.py`: `_events_on`, `_task_set_ev_on`, `set_events_off` (импортируется в hub, не работает).
- `binary_sensor.py`: `_click()` (пустой, с недописанным `await self.customize.get`).
- `hub.py`: `_process_msg`, `_notify`, `notifiers`, `last_port`, `binary_sensors` (MQTT-наследие).
- `hub.py`: `get_all_ports(only_out=…)` игнорирует `only_out`; `_update_i2c` — `if pt is not None: pass`.
- `__init__.py`: `_POLL_TASKS`, `_hubs`, `_subs` (частично/не используются).
- `const.py`: `CONF_PORT_TO_SCAN`, `CONF_MQTT_INPUTS`, `CONF_RELOAD` (последний используется).
- `sensor.py`: дублирующее свойство `device_class` (строки 174 и 206).
- `strings.json`: ключи `mqtt_id`, `port_to_scan`, `invert`, `mqtt_inputs` — не из схемы;
  часть полей options без переводов.
- `custom_components/mega/.idea/workspace.xml` — мусор IDE (в `.gitignore`, но лежит).

### 7.4 Мелочи для будущего

- `MegaD._warn_offline` пишет состояние `mega.<id>` через `hass.states.async_set` —
  это не сущность, в реестре её нет; лучше `binary_sensor`/`sensor` «online».
- `MegaView` возвращает `ret` строкой; в `fake_response`-режиме реальный ответ
  контроллеру не нужен — логику стоит упростить и убрать `Response(...)`.
- `light.py::MegaLight` объявляет `supported_features` → `LightEntityFeature`;
  в новых Core `supported_features` всё чаще заменяется `_attr_supported_features`.
- `hacs.json`: `domains` и `iot_class` — **лишние ключи**; схема HACS
  (`HACS_MANIFEST_JSON_SCHEMA`, `extra=PREVENT_EXTRA`) их не разрешает и пропускает только
  `name`, `homeassistant`, `country`, `persistent_directory`, `render_readme`,
  `content_in_root`, `filename`, `hacs`, `hide_default_branch`, `zip_release`.
  `persistent_directory: "userfiles"` валиден, но нигде в коде не используется.
  Из-за лишних ключей HACS-валидация (`.github/workflows/validate.yaml`) скорее всего
  падает — стоит проверить при следующем пуше.

---

## 8. Как проверять локально

В репозитории нет окружения. Ниже — рабочий рецепт (проверен в этой сессии).

```bash
# 1. venv под ту версию Core, с которой сверяемся
python3 -m venv .venv
. .venv/bin/activate
pip install "homeassistant==2026.12.0" beautifulsoup4 lxml

# 2. самый быстрый тест: импорт всех модулей (ловит удалённые константы/импорты)
python -c "import custom_components.mega" 2>&1 | tail -5

# 3. откуда растёт версия
python -c "import importlib.metadata as m; print(m.version('homeassistant'))"
```

Полезно держать под рукой исходники Core — по ним видно, что удалено:
<https://github.com/home-assistant/core/tree/master/homeassistant>

Что делать, когда импорт проходит:
- `hassfest` (структура: manifest, translations, services) — гоняется в CI;
  локально удобнее через `pip install homeassistant` + `python -m script.hassfest`
  из клона Core, либо просто положиться на GitHub Action.
- `pytest-homeassistant-custom-component` — для функциональных тестов.
  Важно: релизы плагина отстают от Core (на 07.12.2026 последний ставит HA 2026.10.4),
  поэтому тестовое venv — **отдельное** от «эталонного» 2026.12.
- Живой инстанс (как в PATCHNOTES): 117 сущностей, свет из HA и с клавиш,
  проверить лог на `custom_components.mega`.
- Идеальный мини-тест на будущее: поднять `aiohttp`-заглушку меги, отдать ею
  `?cmd=get`, HTML порта и `/mega`-пуш, и прогнать setup_entry.

---

## 9. Шпаргалка «куда лезть»

| Задача | Куда смотреть |
|---|---|
| «Порт не появился / не тот тип» | `hub.get_config` → `config_parser.parse_config` (ветки по `pty`/`m`/`d`) |
| «Датчик не появился» | `i2c.i2c_classes`, `i2c.parse_scan_page`, `sensor._constructors` |
| «Значение не обновляется» | `hub.poll` / `hub.get_port` / `values[port]`; проверить `scan_interval` |
| «Не приходят нажатия» | `http.MegaView.get` (allowed_hosts, mdid, X-Real-IP), `state=1` на контроллере |
| «Двойной/долгий клик не работает» | `entities.MegaPushEntity.__update` (поля `m`, `click`), `docs/events.md` |
| «Свет не плавный» | `entities.MegaOutPort.smooth_dim`, `hub.smooth_dim`, флаг `smooth` у порта |
| «Яркость не та» | `entities.MegaOutPort._calc_brightness` / `_cal_reverse_brightness`, `range`, `dimmer_scale` |
| «Цвета перепутаны у WS281x» | `light.MegaRGBW.get_rgbw`, `tools.map_reorder_rgb`, YAML `order` |
| «После ребута меги всё слетело» | `http.later_restore` → `hub.reload`, `restore_on_restart` |
| «Ответ меге не тот» | `http.py` (`templates`, `def_response`, `fake_response`, `force_d`) |
| «Настройки не применяются» | `config_flow.OptionsFlowHandler` (`reload`) → `hub.reload` → `REMOVE_CONFIG` |
| «Обновить объекты после правок на меге» | `mega.reload` через options (`reload=True`), `docs/settings.md` |
| «Миграция записи» | `config_flow.ConfigFlow.VERSION` + `async_migrate_entry` (осторожно!) |

---

## 10. Термины

| Термин | Значение |
|---|---|
| **мега / hub** | контроллер MegaD; в коде — `MegaD` из `hub.py` |
| **порт** | физический порт 0..N; тип определяется по HTML-странице порта |
| **`pty`** | тип порта на меге (`0` вход, `1` выход, `3` 1-wire, `2`/`4` i2c/ADC…) |
| **`m`** | подрежим порта (0 реле, 1 ШИМ, 2 ds2413, …) |
| **extender** | плата расширения (16I/16R/16PWM), порты вида `33e1` |
| **ds2413** | 1-wire реле на 2 канала (`addr` + `index` A/B) |
| **`act`** | действие на контроллере, выполняемое по ответу `d` |
| **`d`-ответ** | ответ сервера «выполни act» (см. `docs/http.md`) |
| **smooth** | плавное изменение яркости: аппаратное (на меге) или программное (в HA) |
| **values** | единый кэш состояний в хабе |
| **push** | HTTP-запрос от контроллера на `/mega` при срабатывании входа |
| **new_naming** | новый формат имён портов расширителей (`33e01`) у записей, созданных после v1.1.8 |

---

## 11. Правила, которые нельзя нарушать

1. Не менять формулу `unique_id` и `device_info.identifiers` — иначе HA пересоздаст
   сущности (потеря истории, дашбордов, автоматизаций).
2. Не менять без нужды `ConfigFlow.VERSION` (сейчас 27) — иначе запустится
   `async_migrate_entry`, который лезет на контроллер и перезаписывает `data`.
3. Не менять формат ключей `ConfigEntry.data` (`light`, `binary_sensor`, `sensor`,
   `i2c`, `extenders`, `ext_in`, `ext_acts`, `i2c_sensors`, `smooth`) — это контракт
   между `get_config`, платформами и уже сохранёнными записями.
4. Все правки по совместимости фиксировать в `PATCHNOTES.md` (что, почему, как проверено).
5. При любом апдейте Core: сначала импорт-тест (раздел 8), потом лог живого инстанса.
