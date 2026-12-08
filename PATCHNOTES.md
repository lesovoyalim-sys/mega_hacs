# PATCHNOTES — отличия от апстрима

Этот репозиторий — рабочий форк [`Pshatsillo/mega_hacs`](https://github.com/Pshatsillo/mega_hacs)
(который, в свою очередь, происходит от [`andvikt/mega_hacs`](https://github.com/andvikt/mega_hacs)).
Апстрим не обновлялся с декабря 2024, а оригинал — с марта 2024.

Форк поддерживается под Home Assistant **2024.12 → 2026.x**. Правки минимальные и точечные:
ломается только то, что Home Assistant действительно удалил.

## v1.2.0 (07.12.2026)

### 1. `light.py` — убран импорт `SUPPORT_COLOR`

```diff
 from homeassistant.components.light import (
     PLATFORM_SCHEMA as LIGHT_SCHEMA,
     LightEntity,
-    SUPPORT_COLOR,
     ColorMode,
     LightEntityFeature,
 )
```

**Почему:** константа `SUPPORT_COLOR` удалена из `homeassistant/components/light/const.py`
(проверено по исходникам Core 2026.12.0). Импорт на уровне модуля → `ImportError` →
интеграция не загружается целиком, весь свет и розетки MegaD отваливаются.

**Замечание:** сама `SUPPORT_COLOR` в коде не использовалась — она уже была заменена на
`supported_color_modes` / `color_mode` (см. `MegaLight`, `MegaRGBW` в этом же файле).

### 2. `config_flow.py` — современный OptionsFlow

```diff
 def async_get_options_flow(config_entry):
-    return OptionsFlowHandler(config_entry)
+    return OptionsFlowHandler()


 class OptionsFlowHandler(config_entries.OptionsFlow):
-    def __init__(self, config_entry: ConfigEntry):
-        self.config_entry = config_entry
     async def async_step_init(self, user_input=None):
```

**Почему:** с 2024.11 `config_entry` в `OptionsFlow` — это свойство базового класса.
В 2024.12 у него ещё есть сеттер (работает, но с предупреждением о deprecated), а в 2026.12
сеттера **нет** — присваивание в `__init__` даёт `AttributeError`, и диалог настроек
интеграции открыть нельзя. Теперь `self.config_entry` берётся из свойства HA, что работает
на обеих версиях.

### 3. `config_flow.py` — `VERSION = 26` → `27`

**Почему:** записи в реестре созданы бетой `v1.1.8b12`, у которой `VERSION = 27`.
Если оставить 26, Home Assistant при каждом старте считает схему устаревшей и запускает
`async_migrate_entry()`: лезет на контроллер по сети и перезаписывает `data` записи
конфигурацией устройства. Нам это не нужно — схема полей не менялась, миграция лишь
понизила бы номер. С `27` миграция не запускается, данные записи остаются нетронутыми.

### 4. Метаданные

- `manifest.json`: версия `v1.2.0`, `documentation` и `issue_tracker` → этот репозиторий,
  `codeowners` → `@lesovoyalim-sys`.
- `hacs.json`: добавлен `"homeassistant": "2024.12.0"` — минимальная версия, на которой
  проверен компонент.

## Что НЕ трогали

- Логику опроса MegaD, парсинг `/sec/`, I²C, сервоприводы, RGBW.
- Формат записи конфигурации и `unique_id` сущностей — иначе Home Assistant пересоздал бы
  сущности и все автоматизации, дашборды и история потеряли бы связи.
- Зависимости: `beautifulsoup4`, `lxml`.

## Как проверялось

1. Импорты сверены с исходниками Core 2026.12.0 (`helpers/entity.py`, `components/light`,
   `components/sensor`, `config_entries.py`, `const.py`).
2. Компонент установлен на боевой инстанс (Core 2024.12.3) — 117 сущностей MegaD
   поднялись, свет управляется из HA и с клавиш.
3. Отдельно проверено, что `OptionsFlow` работает и на 2024.12 (там свойство ещё с сеттером).

## v1.2.1 (08.12.2026)

### `__init__.py` — убран `bind_hass`

```diff
-from homeassistant.helpers.service import bind_hass
...
-@bind_hass
 async def _get_port(hass: HomeAssistant, call: ServiceCall):
...
-@bind_hass
 async def _run_cmd(hass: HomeAssistant, call: ServiceCall):
```

**Почему:** `homeassistant.helpers.service.bind_hass` удалён в Core **2026.12**. Импорт на уровне
модуля → `ImportError` → `Setup failed for custom integration 'mega'`, весь свет и розетки
становятся недоступны.

**Почему это безопасно:** декоратор был избыточен. Сервисы регистрируются как
`hass.services.async_register(DOMAIN, 'get_port', partial(_get_port, hass), ...)` —
`hass` уже подставляется через `functools.partial`, а `bind_hass` лишь дублировал эту подстановку.

## Что предстоит проверить при обновлении Core

При каждом шаге лестницы Core (2025.1 → 2025.6 → 2025.8 → 2025.12 → 2026.6 → 2026.12)
проверять лог на предупреждения от `custom_components.mega` и сверять используемые
константы с исходниками соответствующей версии.
