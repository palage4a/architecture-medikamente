# Task 2 — Целевая архитектура MVP (Privacy by Design)

Диаграмма `target-architecture.drawio` — целевое (To-Be) состояние архитектуры
MVP «Медикаменте» в модели C4 (уровень контейнеров). Построена на основе As-Is
диаграммы: ручной файловый мир заменён сервисами, добавлены блоки Privacy by
Design и аналитический слой.

## Новые блоки Privacy by Design

| Блок | Назначение | Принцип Privacy by Design |
| --- | --- | --- |
| API Gateway | Единая точка входа, аутентификация, сокрытие внутренних контрактов | Proactive / Default protection — доступ запрещён по умолчанию |
| IAM (RBAC+ABAC) | Идентификация и контроль доступа к доменам данных | Default protection — доступ только по ролям/атрибутам |
| Data Classification & Tagging | Тегирование данных (PII, MEDICAL_SECRET, PAYMENT) | Classification-driven control — политика доступа зависит от тега |
| KMS | Управление ключами шифрования | Security — шифрование at rest всех доменных хранилищ |
| Audit & Monitoring | Журнал доступа и алертинг аномалий | Visibility / auditability — отслеживание нетипичных действий |
| PII / Medical / Payments store | Разделённые шифруемые хранилища по категориям | Data separation / minimization — данные разделены по доменам |

## Аналитический слой

| Блок | Назначение |
| --- | --- |
| De-identification gate | Анонимизация и псевдонимизация данных перед попаданием в озеро |
| Data Lake / DWH | Озеро данных / хранилище для BI, ML, AI |
| BI / ML / AI | Аналитические потребители |

Принцип Privacy by Design: в озеро данных попадают только обезличенные данные;
сырой PII не покидает операционный контур.

## MVP-сервисы

Client Portal, Reception Portal, Booking service, Patient/CRM service,
Notification service. Целевые (помечены `[целевое]`): Payment Gateway,
Lab Integration.

## Сохранённые legacy-системы

1С Бухгалтерия предприятия, 1С Торговля и склад, ККМ, Exchange Mail Server,
Laboratory.
