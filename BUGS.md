# BUGS — трекер багов интеграции MegaD

Состояние на **07.12.2026**, проверка против **HA Core 2026.12.0**.
Связанные файлы: [MAP.md](MAP.md) (устройство репозитория), [TASKS.md](TASKS.md) (задачи).

## Как вести

- Один баг — один ID вида `B-001`. ID не переиспользуются и не удаляются.
- При исправлении: статус → `исправлен`, в строке — дата и коммит/PR.
- Если баг не воспроизводится — статус `не воспроизводится`, в заметке — чем проверяли.
- Ссылки на issue апстрима кладём в поле «источник», даже если баг пришёл оттуда.

**Статусы:** `открыт` · `в работе` · `исправлен` · `не воспроизводится` · `отложен`
**Важность:** `blocker` (интеграция не грузится/не работает) · `critical` (ломает функцию) ·
`major` (заметно мешает) · `minor` (краевой случай) · `cosmetic` (косметика/мусор)

---

## 1. Блокеры совместимости

### B-001 — `bind_hass` больше не живёт в `helpers.service` → интеграция не импортируется

| | |
|---|---|
| Статус | **открыт** |
| Важность | **blocker** |
| Где | [custom_components/mega/__init__.py:14](custom_components/mega/__init__.py#L14) |
| Проверено | да, вживую на HA 2026.12.0 (venv) |
| Источник | апстрим-форк: Pshatsillo/mega_hacs #15, #16, #17; andvikt/mega_hacs #183, #179 |

**Симптом.** Весь пакет `custom_components.mega` не импортируется:

```
ImportError: cannot import name 'bind_hass' from 'homeassistant.helpers.service'
```

HA не может загрузить интеграцию: нет ни сущностей, ни конфиг-флоу, в логе — ошибка setup.

**Причина.** Декоратор `bind_hass` переехал в `homeassistant.loader`
(`helpers/service.py` его больше не экспортирует). Импорт на уровне модуля → падение всего пакета.

**Как исправить.** `from homeassistant.loader import bind_hass`, затем импорт-тест:

```bash
python -c "import custom_components.mega"
```

**Заметка.** Это единственный жёсткий блокер, найденный на 2026.12.0: после правки
в скретч-копии импортируются все модули (остаются только deprecation-warnings, см. раздел 3).
Правка в одну строку, но требует записи в [PATCHNOTES.md](PATCHNOTES.md).

---

## 2. Логические баги (по коду)

### B-002 — «зомби-хаб»: сохранение options подменяет живой хаб в HTTP-роутере

| | |
|---|---|
| Статус | **открыт** |
| Важность | **critical** |
| Где | [custom_components/mega/config_flow.py:121](custom_components/mega/config_flow.py#L121), [hub.py:97-104](custom_components/mega/hub.py#L97-L104) |
| Проверено | анализ кода |

**Симптом.** После сохранения настроек интеграции перестают приходить пуши от контроллера
(входы/кнопки «замерзают»), пока запись не будет перезагружена.

**Причина.** `await get_hub(self.hass, cfg)` в options-флоу создаёт **новый** `MegaD`, а его
`__init__` безусловно делает `http.hubs[host] = self` и `allowed_hosts |= {host}`.
Объект выбрасывается, но остаётся в роутере `MegaView`: `value`/`callbacks` у него пустые,
поэтому пуши уходят в никуда.

**Как исправить.** Не создавать хаб в options-флоу (валидировать через существующий
`hass.data[DOMAIN][id]`), либо сделать регистрацию в `http.hubs` явной и отменяемой.

---

### B-003 — утечка update-listener'ов: каждый reload добавляет ещё один

| | |
|---|---|
| Статус | **открыт** |
| Важность | **major** |
| Где | [__init__.py:212](custom_components/mega/__init__.py#L212), [__init__.py:235-255](custom_components/mega/__init__.py#L235-L255) |
| Проверено | анализ кода (`_subs` пишется, но не вызывается; `hub.subs` всегда `None`) |

**Симптом.** После нескольких перезагрузок записи одно изменение настроек вызывает
лавину перезагрузок; растёт потребление памяти.

**Причина.** `_subs[entry.entry_id] = entry.add_update_listener(updater)` вызывается на
каждом `async_setup_entry`, но `async_remove_entry`/`async_unload_entry` слушателя не снимает
(и не вызывает сохранённую функцию отписки). `hub.stop()` вызывает `self.subs()`, но
`self.subs` никто не присваивает.

**Как исправить.** В `async_setup_entry` сохранять `entry.async_on_unload(
entry.add_update_listener(updater))` и убрать `_subs`; либо вызывать отписку в unload.

---

### B-004 — SCL-порт не исключается из I2C-сканирования (недостижимая ветка)

| | |
|---|---|
| Статус | **открыт** |
| Важность | **minor** |
| Где | [hub.py:591-603](custom_components/mega/hub.py#L591-L603) |
| Проверено | анализ кода |

**Симптом.** Порт, настроенный как I2C SCL (`m=2`), попадает в сканирование I2C
и может добавить мусорные датчики.

**Причина.** `if cfg.pty == "4": …` стоит раньше `elif cfg.pty == "4" and cfg.m == "2": continue`,
поэтому `elif` недостижим.

**Как исправить.** Проверку `m == "2"` поставить первой (внутри `if cfg.pty == "4"`),
ветку `elif` убрать.

---

### B-005 — `fill_na` в `Mega1WSensor` сравнивается с несуществующим значением `'fill_na'`

| | |
|---|---|
| Статус | **открыт** |
| Важность | **major** |
| Где | [sensor.py:290-293](custom_components/mega/sensor.py#L290-L293) |
| Проверено | анализ кода |

**Симптом.** При `fill_na: none` (и вообще при любом значении) пропуски в показаниях
1-wire/ADC не отличаются от режима `last` — дыр на графике не появляется.

**Причина.** Допустимые значения — `last` и `none` (`CONFIG_SCHEMA`), а код сравнивает
с `'fill_na'` — условие никогда не истинно.

**Как исправить.** Сравнивать с `'none'`/`'last'` по смыслу: заполнять из `prev_value`
только при `last`, при `none` возвращать `None`.

---

### B-006 — `BaseMegaEntity.customize` мутирует глобальный YAML-конфиг

| | |
|---|---|
| Статус | **открыт** |
| Важность | **major** |
| Где | [entities.py:126-143](custom_components/mega/entities.py#L126-L143) |
| Проверено | анализ кода |

**Симптом.** Кастомизация одной сущности «протекает» на другие; при определённых
конфигурациях — `AttributeError: 'str' object has no attribute 'update'`.

**Причина.** `c = c.get(self.port) or {}` возвращает **тот же dict** из
`hass.data[DOMAIN][CONF_CUSTOM]`, затем `c.update(c_entity_id)` пишет в него.
Плюс `c` может быть не-dict (когда `name` задан маппингом по ключу — DHT/1-wire).

**Как исправить.** Работать с копией (`dict(c)`), проверять тип, не мутировать конфиг.

---

### B-007 — `raise Exception("not authentificated")` вместо `ConfigEntryNotReady`

| | |
|---|---|
| Статус | **открыт** |
| Важность | **major** |
| Где | [__init__.py:202-203](custom_components/mega/__init__.py#L202-L203) |
| Проверено | анализ кода |

**Симптом.** Если мега недоступна в момент старта HA, запись падает в ошибку без retry —
интеграция остаётся мёртвой до ручной перезагрузки.

**Причина.** Голый `Exception` → HA не считает это «временной» ошибкой.

**Как исправить.** `raise ConfigEntryNotReady(...)` из
`homeassistant.exceptions`; заодно завернуть сетевые ошибки `authenticate()`.

---

### B-008 — `http.py`: мёртвый `Response(...)` и возврат `str` из view

| | |
|---|---|
| Статус | **открыт** |
| Важность | **minor** |
| Где | [http.py:148-156](custom_components/mega/http.py#L148-L156) |
| Проверено | анализ кода + сверка с `helpers/http.py:109-128` (HA сам оборачивает `str`) |

**Симптом.** Не баг в работе, но код вводит в заблуждение: строка `Response(...)` создаётся
и выбрасывается, а фактически возвращается `ret` (преобразуется HA в `web.Response(text=...)`).

**Как исправить.** Убрать мёртвый `Response(...)`; либо явно возвращать `web.Response`,
если понадобится управлять статусом/заголовками.

---

### B-009 — `KeyError` в обработчике `IndexError` при пустом списке хабов

| | |
|---|---|
| Статус | **открыт** |
| Важность | **minor** |
| Где | [http.py:79-84](custom_components/mega/http.py#L79-L84) |
| Проверено | анализ кода |

**Симптом.** Запрос на `/mega` с localhost, когда хабы ещё не зарегистрированы:
вместо аккуратного `400` — исключение `KeyError: 'mdid'` в логе (внутри `except IndexError`
читается `request.query["mdid"]`).

**Как исправить.** В сообщении использовать `request.query.get('mdid')`.

---

### B-010 — `self.config_entry = config_entry` у сущности: свойство удалено, значение не читается

| | |
|---|---|
| Статус | **открыт** |
| Важность | **cosmetic** |
| Где | [entities.py:62](custom_components/mega/entities.py#L62) |
| Проверено | анализ кода (в `helpers/entity.py` 2026.12.0 `config_entry` отсутствует) |

**Симптом.** Ничего не ломает, но создаёт ложное впечатление, что сущность связана с записью
через это поле (HA использует `self.platform.config_entry`).

**Как исправить.** Удалить присваивание (поле нигде не читается) либо брать
`self.platform.config_entry`, если понадобится.

---

## 3. Депрекейшены с дедлайнами

| ID | Что | Где | Удаление в HA | Замена | Статус |
|---|---|---|---|---|---|
| B-011 | `config_entries.CONN_CLASS_ASSUMED` | [config_flow.py:67](custom_components/mega/config_flow.py#L67) | **2027.5** | атрибут `CONNECTION_CLASS` не нужен, удалить | открыт |
| B-012 | `const.CONCENTRATION_PARTS_PER_MILLION` | [i2c.py:10](custom_components/mega/i2c.py#L10) | **2027.8** | `UnitOfRatio.PARTS_PER_MILLION` | открыт |
| B-013 | `const.CONCENTRATION_PARTS_PER_CUBIC_METER` | [i2c.py:11](custom_components/mega/i2c.py#L11) | **2027.8** | `"p/m³"`; импорт не используется — удалить | открыт |

Проверено вживую: все три сейчас не падают, но пишут warning
«The deprecated constant … will be removed in HA Core …».

---

## 4. Инфраструктура / CI

### B-014 — `hacs.json` содержит ключи вне схемы HACS

| | |
|---|---|
| Статус | **открыт** |
| Важность | **major** (ломает CI-валидацию) |
| Где | [hacs.json](hacs.json) |
| Проверено | сверка с `HACS_MANIFEST_JSON_SCHEMA` из `hacs/integration` (`extra=PREVENT_EXTRA`) |

**Симптом.** HACS-валидация (`.github/workflows/validate.yaml`) ругается на лишние ключи.

**Причина.** Разрешены: `name`, `homeassistant`, `country`, `persistent_directory`,
`render_readme`, `content_in_root`, `filename`, `hacs`, `hide_default_branch`, `zip_release`.
Сейчас в файле есть `domains` и `iot_class` — их схема не знает.

**Как исправить.** Удалить `domains` и `iot_class`; при желании — убрать
`persistent_directory: "userfiles"` (в коде не используется).

---

### B-015 — `strings.json` ссылается на несуществующие ключи и не покрывает options

| | |
|---|---|
| Статус | **открыт** (нужна проверка hassfest) |
| Важность | **minor** |
| Где | [strings.json](custom_components/mega/strings.json) |
| Проверено | частично: сверка ключей со схемами `config_flow.py` |

**Симптом.** В UI вместо подписей могут показываться сырые ключи; поля options
(`fake_response`, `force_d`, `restore_on_restart`, `protected`, `allow_hosts`,
`update_time`) без переводов.

**Причина.** В `config.step.user.data` есть `mqtt_id`, `port_to_scan`, `invert`, `mqtt_inputs`,
которых нет в `STEP_USER_DATA_SCHEMA`; частью полей options нет в `options.step.init.data`.

**Как исправить.** Привести `strings.json` и `translations/{ru,en,uk}.json` к фактическим схемам,
прогнать hassfest.

---

## 5. Кандидаты из апстрима (ещё не заведены)

Пока не разобраны — это работа задачи **T-002** из [TASKS.md](TASKS.md).
Инвентаризация на 07.12.2026:

- **Pshatsillo/mega_hacs** (прямой родитель): 12 открытых — #3, #5, #8, #9, #10, #11,
  #12, #13, #14, #15, #16, #17. Из них #12 (SUPPORT_COLOR) и #13 (OptionsFlow) уже
  закрыты патчем v1.2.0, но issue в апстриме не закрыты;
  #15/#16/#17 — почти наверняка B-001.
- **andvikt/mega_hacs** (корень): 46 открытых. Приоритетно смотреть баги:
  #136 (bmx280), #119 (invert на расширителе), #98 (восстановление 16R-XT после перезагрузки),
  #165 (`get_rgbw`), #153 (множественные события), #169 (мигают 0-е входы),
  #168 (несвежие данные i2c), #43 (принимаются только press/release).

Каждый подтверждённый случай заводится сюда отдельным ID со ссылкой на исходный issue.
