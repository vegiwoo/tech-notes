# Границы слоёв: кто за что отвечает

## Проблема

В `LogisticsService` есть три места, где может осесть одна и та же логика: `db/repositories/`, `domain/` и `mapping/`. Без зафиксированного правила самая «вкусная» часть проекта — правила расчёта КБ — расползётся по трём папкам, и через месяц найти, где считается «Дорогостой» или применяется окно сопоставления, будет невозможно.

## Контекст / версии

- Проект: `MPBoostLogistics/LogisticsService`, пакет `logistics`
- Структура: `api / auth / db / domain / loader / mapping / reports / web / workers`
- Python 3.13, FastAPI 0.115, SQLAlchemy 2.0 (async)
- Дата: 2026-12-04

## Решение

Одно правило на весь проект, три зоны ответственности.

### 1. `db/repositories/` — только persistence

Знает про SQLAlchemy, сессии, таблицы, запросы. **Не знает** про правила расчёта, про окна сопоставления, про «дорого/не дорого», про статусы выдачи в бизнес-смысле.

- Метод репозитория возвращает факты из БД: `list_issued_for_date(date)`, `get_order(order_id)`.
- Репозиторий **не** решает, что считать валидной парой заказа и выдачи. Он отдаёт сырьё.
- Репозиторий **не** импортирует `fastapi`, `requests`, `openpyxl`.
- Исключения БД наружу не пробрасываются: переводятся в доменные (`logistics/domain/errors.py`).

### 2. `domain/` — только правила

Чистая логика: расчёт КБ, правила 1–5, «Дорогостой», окна, хэши, модели предметной области. **Не знает** про SQL, про HTTP, про Excel, про FastAPI.

- Функции чистые или почти чистые: на вход — данные, на выходе — решение. Нет I/O внутри.
- Никаких `async def` без реального I/O: async оставляем только там, где ждём БД или сеть.
- `domain` не импортирует `db`, `api`, `loader`, `reports`. Если понадобилась БД — это сигнал, что логика misplaced.
- Типы — из `domain/models.py` (pydantic-модели или dataclass), не ORM-модели.

### 3. `mapping/resolver.py` — только сопоставление строк

Знает про то, **какая строка Excel соответствует какому полю и какому заказу**: разбор заголовков, нормализация строк, телефоны → 4 цифры, даты, «3764 руб.» → число.

- Не решает, что делать с найденной парой. Ответ на вопрос «сошлось или нет» — это `domain/reconciliation.py`.
- Не ходит в БД. Ему дают строки — он возвращает сопоставления.
- Не считает КБ и не принимает бизнес-решений.

### Структура (фрагмент)

```
logistics/
├── domain/              # правила: kb.py, mapping_rules.py, reconciliation.py, hash.py
│   └── НЕ зависит ни от чего нижнего
├── db/
│   ├── base.py          # engine, sessionmaker, Base
│   ├── models.py        # ORM-модели
│   └── repositories/    # только persistence: clients.py, orders.py, issues.py, items.py, mapping.py
├── mapping/
│   ├── resolver.py      # строка → поле/заказ
│   └── windows.py       # окна сопоставления (временные)
├── loader/              # читает источники: sheets.py, clients.py, orders.py, values.py
├── reports/             # выгрузки: registry.py, gaps.py, price_diffs.py
├── api/                 # HTTP-роуты: admin.py, clients.py, issues.py, reports.py
├── auth/                # policy.py (роли→разрешения), service.py (OAuth, сессии)
├── workers/             # фоновые задачи: parse.py, tasks.py
└── web/                 # шаблоны и статика
```

Правило зависимостей: стрелки только **вниз** по списку. `domain` — дно, `api`/`workers` — верх.

### Что делать, если правило нарушено

- В репозитории появилась проверка «дорого/не дорого» → вынести в `domain/`, репозиторийу передать критерий параметром.
- В `domain` появился `session.execute(...)` → это не домен, это `db/`.
- В `resolver.py` появилось «если не сошлось — отчёт» → это `domain/reconciliation.py` или `reports/`.

## Почему так

Три папки с похожим названием (`db/repositories/mapping.py` и `mapping/`) — ловушка: имена пересекаются, а зоны ответственности разные. Правило фиксируется словами, потому что кодом это не выразить: запрет на импорт между папками без линтера-плагина проверяется только ревью и обсуждением.

Разделение выбрано по назначению, а не по техническим слоям («модели / контроллеры / вьюхи»), потому что доменное ядро здесь реально есть: правила расчёта КБ и сопоставления должны тестироваться без FastAPI и без Postgres.

## Антипримеры

❌ Неправильно: репозиторий считает бизнес-правила

```python
# db/repositories/orders.py
async def get_paired_orders(self, date):
    rows = await self.session.execute(...)
    # "Дорогостой" — правило проекта, а не persistence
    return [r for r in rows if r.price > 3000 and r.kind == "Дорогостой"]
```

Почему плохо: правило «Дорогостой» растворилось в SQL-запросе, его нельзя переиспользовать в отчётах и нельзя покрыть тестом без БД.

✅ Правильно: репозиторий отдаёт факты, домен решает

```python
# db/repositories/orders.py
async def get_orders_for_date(self, date) -> list[OrderRow]:
    ...  # SELECT без бизнес-фильтров

# domain/kb.py
def is_expensive(order: OrderRow) -> bool:
    return order.price > EXPENSIVE_THRESHOLD
```

Почему так: домен чистый, тестируется без БД; репозиторий — тонкий.

---

❌ Неправильно: домен знает про сессию

```python
# domain/reconciliation.py
async def reconcile(self, session):
    rows = await session.execute(text("SELECT ..."))
```

Почему плохо: домен нельзя протестировать без БД, а значит, каждое изменение правила требует поднятия Postgres.

✅ Правильно: домен принимает данные

```python
# domain/reconciliation.py
def reconcile(orders: list[OrderRow], issued: list[IssuedRow]) -> ReconciliationResult:
    ...
```

Почему так: правило тестируется чистым юнитом, БД — только на границе в `db/` и `loader/`.

---

❌ Неправильно: resolver принимает решения

```python
# mapping/resolver.py
def resolve(rows):
    ...
    if not matched:
        return "Расхождение в ценах"  # это решение, а не сопоставление
```

Почему плохо: сопоставление строк смешивается с бизнес-вердиктом, `resolver` перестаёт быть переиспользуемым и тянет в себя логику отчётов.

✅ Правильно: resolver сопоставляет, решение — в domain

```python
# mapping/resolver.py
def resolve(rows) -> list[Match]: ...

# domain/reconciliation.py
def reconcile(matches: list[Match]) -> ReconciliationResult:
    ...  # «сошлось / расхождение» — здесь
```

Почему так: у каждой зоны одна причина для изменения.

---

❌ Неправильно: `mapping/` импортирует `db/`

```python
# mapping/resolver.py
from logistics.db.repositories.orders import OrdersRepository
```

Почему плохо: `mapping` становится зависимым от инфраструктуры — его нельзя использовать в отчётах и офлайн-скриптах, а цикл `db → mapping → db` делает слои неразрешимыми.

✅ Правильно: `mapping` работает с плоскими структурами

```python
# mapping/resolver.py
from logistics.domain.models import SourceRow
```

Почему так: вход — данные, выход — сопоставления; база — ни при чём.

## Источники

- `MPBoostLogistics/LogisticsService` — ветка `dev`, дерево файлов, 2026-12-04
- `tech-notes/00-canon/README.md` — правило «правило без запрещённого примера — не правило», 2026-12-04
- `03-di-and-architecture/README.md` — порты-адаптеры, 2026-12-04