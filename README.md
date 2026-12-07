# Ventoy Media Manager (VMM)

**Ventoy Media Manager** is a bootable drive manager based on Ventoy. The program is designed to find, install, and update ISO/IMG images of operating systems, diagnostic environments, and supported portable applications.

> **Status:** active development. This is an implementation of the project description (see `начальное описание проекта.md`).

## Features (English first)

- Discover potential Ventoy drives
- Register a drive by creating `.ventoy-media.json` (no formatting, no changes to the Ventoy bootloader)
- Catalog of supported distributions with image variants, editions, and architectures
- Install images to a selected drive
- Check and safely update installed images (with SHA256 verification, keeping the old file on error)
- CLI and TUI interfaces on a single core
- Operation history

## Technology stack

- Language: Go
- CLI: Cobra
- TUI: Bubble Tea + Bubbles + Lip Gloss
- License: GPL-3.0-or-later
- Platforms: Linux `amd64`, `arm64`

## Build

```bash
CGO_ENABLED=0 go build \
  -trimpath \
  -ldflags="-s -w" \
  -o ventoy-media ./cmd/ventoy-media
```

## Quick start

```bash
# 1. Find potential Ventoy drives
./ventoy-media devices scan

# 2. Register a drive
./ventoy-media device init <path-to-drive> <name>

# 3. View the catalog
./ventoy-media catalog list

# 4. Install an image
./ventoy-media install debian --variant netinst --device <device-path>

# 5. Check for updates
./ventoy-media check

# 6. Launch TUI
./ventoy-media ui
```

## Documentation

- `начальное описание проекта.md` — project description and preliminary technical specification (in Russian)
- `docs/ARCHITECTURE.md` — architecture (planned)
- `docs/CATALOG.md` — catalog format (planned)
- `docs/DEVICE-MANIFEST.md` — `.ventoy-media.json` format (planned)
- `docs/PROVIDERS.md` — source providers (planned)

## License

GPL-3.0-or-later. See `LICENSE`.

---

# Ventoy Media Manager (VMM) — на русском

**Ventoy Media Manager** — менеджер загрузочных накопителей на базе Ventoy. Программа предназначена для поиска, установки и обновления ISO/IMG-образов операционных систем, диагностических сред и поддерживаемых portable-приложений.

> **Статус:** активная разработка. Это реализация проектного описания (см. `начальное описание проекта.md`).

## Возможности

- Поиск потенциальных Ventoy-накопителей
- Регистрация накопителя через создание `.ventoy-media.json` (без форматирования, без изменения загрузчика Ventoy)
- Каталог поддерживаемых дистрибутивов с вариантами образов, редакциями и архитектурами
- Установка образов на выбранный накопитель
- Проверка и безопасное обновление установленных образов (с проверкой SHA256, сохранением старого файла при ошибке)
- CLI и TUI интерфейсы на одном ядре
- История операций

## Технологический стек

- Язык: Go
- CLI: Cobra
- TUI: Bubble Tea + Bubbles + Lip Gloss
- Лицензия: GPL-3.0-or-later
- Платформы: Linux `amd64`, `arm64`

## Сборка

```bash
CGO_ENABLED=0 go build \
  -trimpath \
  -ldflags="-s -w" \
  -o ventoy-media ./cmd/ventoy-media
```

## Быстрый старт

```bash
# 1. Найти потенциальные Ventoy-накопители
./ventoy-media devices scan

# 2. Зарегистрировать накопитель
./ventoy-media device init <путь_к_накопителю> <имя>

# 3. Посмотреть каталог
./ventoy-media catalog list

# 4. Установить образ
./ventoy-media install debian --variant netinst --device <путь_к_накопителю>

# 5. Проверить обновления
./ventoy-media check

# 6. Запустить TUI
./ventoy-media ui
```

## Документация

- `начальное описание проекта.md` — проектное описание и предварительное ТЗ
- `docs/ARCHITECTURE.md` — архитектура (планируется)
- `docs/CATALOG.md` — формат каталога (планируется)
- `docs/DEVICE-MANIFEST.md` — формат `.ventoy-media.json` (планируется)
- `docs/PROVIDERS.md` — провайдеры источников (планируется)

## Лицензия

GPL-3.0-or-later. См. `LICENSE`.
