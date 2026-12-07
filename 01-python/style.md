# ruff, mypy и запуск через --extra dev

## Проблема

`uv run ruff check` падал с `error: Failed to spawn: ruff / cause: No such
file or directory`. Причина: ruff и mypy объявлены в
`[project.optional-dependencies] dev`, а `uv run` без указания экстра
ставит только базовые `dependencies` — бинарника в `.venv` просто нет.

## Контекст / версии

- uv, ruff, mypy
- Python 3.13+
- Дата: 2026-12-07

## Решение

Запуск линтеров — **всегда с `--extra dev`**:

```bash
uv run --extra dev ruff check logistics tests --fix
uv run --extra dev mypy logistics
```

Чтобы не набирать флаг каждый раз, синхронизировать окружение один раз:

```bash
uv sync --extra dev
uv run ruff check logistics tests --fix
```

### Правила, на которых спотыкались

| Код | Что | Чинится |
|---|---|---|
| I001 | импорты не отсортированы (`import re` раньше `from pathlib import Path`) | `--fix` |
| UP035 | `typing.Iterator` → `collections.abc.Iterator` | `--fix` |
| F401 | неиспользуемый импорт | `--fix` |
| C408 | `dict(...)` вместо литерала словаря | вручную |

C408 ruff помечает как *unsafe fix* и сам не правит: переписывание литерала
меняет код, а не только форматирование. `--unsafe-fixes` для этого не
используем — два места правятся руками.

### uv.lock и манифест

`uv sync --frozen` в CI требует актуального `uv.lock`. После изменения
`pyproject.toml` лок пересобирается (`uv lock`) и коммитится. Иначе CI
падает на рассинхроне лока и манифеста.

### Когда править

Ошибки линтера **копятся и правятся в конце вехи**, перед слиянием в `main`
(см. [ci.md](../06-infra/ci.md)). Автоправка форматных ошибок — тоже
на финише, отдельным пакетом.

## Почему так

`--extra dev` — единственный способ получить dev-инструменты в `uv run`.
Ожидание, что `uv run` поставит всё, — ловушка: базовые зависимости и
optional-экстры разные миры.

C408 оставлен ручной правкой, потому что `dict(...)` — неявный вызов
конструктора: литерал читается проще, а автоправка здесь меняет семантику
записи, а не только вид кода.

## Антипримеры

❌ `uv run ruff check logistics tests` без `--extra dev`.

```bash
$ uv run ruff check logistics tests --fix
error: Failed to spawn: ruff
  cause: No such file or directory (os error 2)
```

Почему плохо: ruff нет в `.venv`, команда не работает. Рабочий вариант —
`uv run --extra dev ruff check ...`.

❌ `dict(...)` для словарей.

```python
BASE = dict(mp="WB", source_id=10)
```

Почему плохо: ruff ругается (C408), это неявный вызов конструктора, и
читается хуже литерала. Пишем `{"mp": "WB", "source_id": 10}`.

❌ Массовый `--unsafe-fixes` ради C408.

Почему плохо: unsafe-фиксы меняют код, а не только форматирование. Ради
двух словарей рисковать всем раном не стоит — эти два места правятся руками.

❌ `import` из `typing` для ABC-протоколов.

```python
from typing import Iterator
```

Почему плохо: UP035, старые алиасы из `typing` устарели. Берём
`from collections.abc import Iterator`.

## Источники

- Разбор прогона CI `MPBoostLogistics/LogisticsService` run `47822391593`:
  6 ошибок ruff (I001, C408, UP035, F401) в `paths.py`, `test_hash.py`,
  `test_hash_stability.py`, `test_sheets.py` — 2026-12-07
