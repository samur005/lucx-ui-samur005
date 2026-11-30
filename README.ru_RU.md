<!-- LUCX-HOOK: Russian fork landing. Keep in sync with docs/FORK.md. -->
# LucX-UI — форк samur005

Репозиторий: [samur005/lucx-ui-samur005](https://github.com/samur005/lucx-ui-samur005)  
Апстрим: [AlexeyLCP/lucx-ui](https://github.com/AlexeyLCP/lucx-ui)

Это форк панели LucX поверх апстрима `v3.12.0-lucx.386` с нашими доработками. Общая документация панели — в корневом [README.md](README.md). Ниже — как ставить **этот** форк и чем он отличается.

## Установка и обновление (готовые бинарники)

На сервере **не нужны** Go, Node и компиляция. `install.sh` / `x-ui update` / кнопка Update в панели качают готовый `x-ui-linux-<arch>.tar.gz` из [GitHub Releases](https://github.com/samur005/lucx-ui-samur005/releases/latest) этого репозитория.

```bash
bash <(curl -fL https://raw.githubusercontent.com/samur005/lucx-ui-samur005/main/install.sh)
```

Обновление уже установленной панели:

```bash
x-ui update
```

или та же команда `install.sh`. Конкретный тег, например:

```bash
bash <(curl -fL https://raw.githubusercontent.com/samur005/lucx-ui-samur005/main/install.sh) v3.12.0-lucx.386
```

Скрипты `install.sh`, `update.sh` и `x-ui.sh` в ветке `main` указывают на `samur005/lucx-ui-samur005`. Не используйте стоковый инсталлятор `AlexeyLCP/lucx-ui` — он поставит апстрим **без** фич форка.

Меню обслуживания (бэкапы, статус, клиенты):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/samur005/lucx-ui-samur005/main/scripts/lucx.sh)
```

## Что добавлено в форке

1. **QWDTT master→node** — клиенты share-only сайдкаров уезжают на ноду вместе с инбаундом; на ноде пишется `passwords.json` и делается SIGHUP сайдкара.
2. **Native генератор vk_hash для qWDTT** — cookies VK в панели → живой звонок → заполнение `VkHashes` (Туннели → qWDTT → **«Генератор vk_hash»**). Запасные пути: `LUCX_VK_HASH` и опциональный внешний WDTT (`LUCX_WDTT_*`). Код: `internal/lucx/vkcreator/`, API `/panel/api/tunnel/vk/*`.
3. **Шаблоны inbound** — кнопка **«Шаблоны»** в модалке создания/редактирования inbound с пресетами VLESS (XHTTP/gRPC/WS/HTTPUpgrade/KCP + Reality/TLS).
4. **Android APK**, меню `scripts/lucx.sh`, `scripts/install-fork.sh` (сборка из исходников — запасной путь).

**Подробная инструкция:** → **[docs/FORK.md](docs/FORK.md)**  
English summary: [docs/FORK.en.md](docs/FORK.en.md)

## Документация по vk-hash

- [docs/VKHASH.md](docs/VKHASH.md) — подробно  
- [docs/vkhash-autogen.md](docs/vkhash-autogen.md) — кратко  
- [CREDITS.md](CREDITS.md) — provenance WDTT  

[English README](docs/readme/README.en_US.md) · [Русский README](README.md)
<!-- END LUCX-HOOK -->
