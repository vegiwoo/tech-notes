# Именование интерфейсов (портов)

## Правило

Все интерфейсы (порты) именуются с префиксом **I** (заглавная латинская "I"):

- `IReleaseRepository` — интерфейс репозитория выдач
- `IOrderRepository` — интерфейс репозитория заказов
- `IClientRepository` — интерфейс репозитория клиентов

## Почему

- **Явно отличает интерфейс от реализации.** `IReleaseRepository` — контракт, `ReleaseRepository` — SQLAlchemy-реализация.
- **Согласуется с распространённой практикой** в C# (IRepository), TypeScript (IRepository), Python (менее распространено, но узнаваемо).
- **Упрощает навигацию** в IDE: поиск по "I" + имя сущности сразу даёт интерфейсы.

## Где применяется

- `logistics/app/pib/repositories.py` — интерфейсы репозиториев для слоя приложения
- Любой другой порт (сервис, юнит работы) — тоже с префиксом I

## Антипримеры

❌ `ReleaseRepository` как интерфейс (Protocol) — непонятно, это контракт или реализация.

✅ `IReleaseRepository` — интерфейс, `ReleaseRepository` — реализация в `logistics/db/repositories/`.

## Источники

- Решение Дмитрия 2026-12-11
- C# naming conventions (Microsoft)
- Ports and Adapters (Alistair Cockburn)
