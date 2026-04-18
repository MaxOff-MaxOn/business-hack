# Архитектура — Baltiyskiy Bereg AI Assistant

**Автор:** Maxim Dautov ([MaxOff-MaxOn](https://github.com/MaxOff-MaxOn))

## Обзор

Сервис-деск ассистент для «Балтийский Берег»: FastAPI backend, internal RAG/`ai-agent`, Postgres operational DB, read-only MSSQL upstream (IntraService dump), Qdrant, web UI и Telegram-бот.

```
MSSQL (service desk) ──sync──► Postgres ◄── backend (FastAPI)
                                  │              │
                                  │              ├── ai-agent (RAG / YandexGPT)
                                  │              │         ▲
                                  │              │         └── Qdrant
                                  │              │
                     frontend ─────┘              └── telegram-bot
```

## Сервисы

| Сервис | Порт / роль |
|---|---|
| `backend` | публичный admin + client API |
| `ai-agent` | internal inference: health / respond |
| `postgres` | operational storage |
| `mssql` | upstream IntraService dump |
| `qdrant` | векторный индекс |
| `telegram-bot` | polling worker через public client API |
| `frontend` | TanStack Router / admin + client UI |

## Backend

- слойность: `routers` → `services` → `repositories` → SQLAlchemy models;
- JWT для admin/client;
- sync проекций тикетов/KB из MSSQL;
- единый public client API для web и Telegram (`channel=web|telegram`).

## AI-agent / RAG

1. Нормализация запроса сотрудника.
2. Поиск похожих решённых тикетов и KB-статей.
3. Сборка ответа с источниками / эскалацией при низкой уверенности.
4. Опционально OCR для image-heavy KB (Yandex Vision).

Цель качества: лучше эскалировать, чем ответить неверно (порог автоматизации — бизнес-метрика кейса).

## Frontend

- landing + auth + dashboard + appeals;
- OpenAPI-схема генерируется из backend (`uv run python -m backend.export_openapi`).

## Конфигурация

См. корневой `.env.example`: Postgres, JWT/admin bootstrap, YandexGPT, Telegram, URL `ai-agent`.
