# ИПР — лабораторная работа № 3

HTTP-сервис со счётчиком запросов на Python. Docker Compose запускает две реплики приложения (`backend-1` и `backend-2`) и Nginx, который распределяет между ними входящие запросы. Обе реплики хранят значение счётчика в общем файле `data/counter.txt`, поэтому оно сохраняется после остановки контейнеров.

Docker Compose проверяет каждую реплику через `GET /health` и запускает Nginx после успешных проверок. При обновлении счётчика приложение блокирует общий файл `counter.lock` и атомарно заменяет `counter.txt`, чтобы параллельные запросы к разным репликам не теряли обновления.

## Запуск

Понадобятся Git, Docker с Docker Compose v2 и свободный порт `80`. Для проверки API пригодится `curl`.

```bash
git clone https://github.com/KamArt44/ipr_lab3.git
cd ipr_lab3

mkdir -p env/backend-1 env/backend-2
printf 'SERVICE_NAME=backend-1\n' > env/backend-1/.env
printf 'SERVICE_NAME=backend-2\n' > env/backend-2/.env

docker compose up -d --build --wait
docker compose ps
```

После запуска API доступен по адресу `http://localhost`. Значение `SERVICE_NAME` возвращается в поле `service` и показывает, какая реплика обработала запрос.

## HTTP API

| Метод и путь | Действие |
| --- | --- |
| `GET /health` | Проверяет доступность реплики и возвращает поле `status` со значением `ok`. |
| `GET /` | Возвращает текущее значение `counter`. При первом запуске оно равно `0`. |
| `GET /hit`, `POST /hit`, `POST /` | Увеличивает `counter` на `1` и возвращает новое значение. |

## Проверка работы

```bash
curl -fsS -w '\n' http://localhost/health
curl -fsS -w '\n' http://localhost/
curl -fsS -w '\n' -X POST http://localhost/hit
curl -fsS -w '\n' -X POST http://localhost/hit
curl -fsS -w '\n' http://localhost/
```

В ответах на последовательные запросы видны имена обеих реплик. Если начать с пустой папки `data`, два запроса `POST` увеличат общий счётчик до `2`, и последний `GET /` вернёт это значение.

Для остановки выполните `docker compose down`. При следующем запуске значение загрузится из `data/counter.txt`.

## Файлы проекта

| Файл | Назначение |
| --- | --- |
| `app.py` | HTTP API и операции со счётчиком |
| `Dockerfile` | Сборка образа Python-приложения |
| `docker-compose.yaml` | Описание сервисов, общей папки и проверок доступности |
| `nginx.conf` | Настройка проксирования и балансировки запросов |
| `.env.example` | Шаблон переменной окружения `SERVICE_NAME` |
