# Reader Project (`cpp-crossplatform-reader`)

Кроссплатформенная локальная читалка на **C++20** (CMake 3.22+).

Единый источник правды по концепции и спецификации — документ на Google Drive:
[CONCEPT — Reader Project](https://docs.google.com/document/d/1hq7KX3DTqVunHMPdLayd2DR7Dxgy7-evSuTWNotaqfk/edit).
Локальная копия также хранится в [`docs/CONCEPT.md`](docs/CONCEPT.md).

## Структура репозитория

- `core/` — ядро (`reader_core`, зона ведущего разработчика — Темирлан): модель документа, позиционирование, прогресс, закладки, поиск.
- `parsers/` — парсеры форматов (`reader_parsers`, `.txt`, `.md`, `.fb2`, `.epub`).
- `ui/` — графический интерфейс (`reader_ui`, зона UI-разработчика — напарника) и интеграция с `reader_core`.
- `tests/` — юнит-тесты и смоук-тесты (GoogleTest / Catch2 подключается по мере выбора).
- `docs/` — локальная копия концепции и архитектурные заметки.

## Сборка и запуск тестов

```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

Опции CMake:
- `-DREADER_BUILD_UI=ON|OFF` (по умолчанию `ON`)
- `-DREADER_BUILD_TESTS=ON|OFF` (по умолчанию `ON`)
