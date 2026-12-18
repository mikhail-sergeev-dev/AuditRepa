# AuditRepa

Учебный микросервисный проект: gRPC-сервис принимает события аудита, формирует JSON и отправляет его на внешний HTTP-эндпоинт. REST API-шлюз на Flask даёт веб-форму для отправки события и возвращает накопленный список ответов.

## Состав

- `AuditModule/` — gRPC-сервис на порту `50052`. Читает `config/data_conf.json` и `config/server_conf.json`.
- `api_getway/` — Flask-приложение с формой и GET-эндпоинтом `/audit`. Ходит в gRPC по адресу из `config/config.json`.
- `*.proto` — контракт gRPC-сервиса.

## Запуск через Docker

Сначала поднимите gRPC-сервис:

```bash
cd AuditModule
docker build -t audit-module .
docker run --rm -p 50052:50052 audit-module
```

Затем в другом терминале — шлюз:

```bash
cd api_getway
docker build -t audit-gateway .
docker run --rm -p 5000:5000 audit-gateway
```

Форма доступна на `http://localhost:5000`, список ответов — на `http://localhost:5000/audit`.

## Запуск без Docker

Нужен Python 3.12+. Зависимости:

```bash
pip install flask grpcio grpcio-tools protobuf requests
```

Запускать модули нужно из их каталогов: сначала `python main.py` в `AuditModule`, затем `python app.py` в `api_getway`. Настройка адресов и портов находится в JSON-файлах в `config/`.

## Ограничения

Это учебный проект для демонстрации связки gRPC + REST + Docker. В нём нет тестов, аутентификации и промышленной обработки ошибок; для реального сервиса аудита нужны доработки.
