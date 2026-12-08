# Kittygram

![CI/CD](https://github.com/sttteampunk/kittygram_final/actions/workflows/main.yml/badge.svg)

Kittygram — это веб-приложение для публикации фотографий котиков, создания их профилей и учёта достижений.

Приложение работает в Docker-контейнерах и использует GitHub Actions для автоматического тестирования и публикации образов на Docker Hub.

## Возможности

- Регистрация и аутентификация пользователей.
- Создание, редактирование и удаление профилей котиков.
- Загрузка фотографий.
- Учёт достижений котиков.
- Постоянное хранение базы данных и медиафайлов.
- Панель администратора Django.
- Автоматическое тестирование и публикация Docker-образов.

## Стек технологий

- Python 3.9
- Django 3.2.3
- Django REST Framework 3.12.4
- Djoser
- Gunicorn 23.0.0
- PostgreSQL 13
- React 17
- Node.js 18
- Nginx 1.22.1
- Docker и Docker Compose
- GitHub Actions
- Ruff

## Локальное развёртывание

Клонируйте репозиторий:

```bash
git clone [https://github.com/sttteampunk/kittygram_final.git](https://github.com/sttteampunk/kittygram_final.git)
cd kittygram_final
```

Создайте файл с переменными окружения:

```bash
cp .env.example .env
```

Настройте переменные в `.env`:

| Переменная | Описание |
|---|---|
| POSTGRES_DB | Имя базы данных PostgreSQL |
| POSTGRES_USER | Имя пользователя PostgreSQL |
| POSTGRES_PASSWORD | Пароль пользователя PostgreSQL |
| DB_NAME | Имя базы данных, используемое Django |
| SECRET_KEY | Секретный ключ подписи Django |
| DEBUG | Режим отладки Django |
| ALLOWED_HOSTS | Разрешённые хосты через запятую |

Значения `POSTGRES_DB` и `DB_NAME` должны совпадать.

Сгенерируйте надёжные значения для `SECRET_KEY` и `POSTGRES_PASSWORD`:

```bash
openssl rand -hex 32
```

Выполните эту команду отдельно для каждого секрета.

Никогда не добавляйте файл `.env` в коммиты Git.

Соберите и запустите контейнеры:

```bash
docker compose up -d --build
```

Проверьте готовность PostgreSQL:

```bash
docker compose exec db sh -c 'pg_isready -h 127.0.0.1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

Когда PostgreSQL начнёт принимать подключения, примените миграции:

```bash
docker compose exec backend python manage.py migrate
```

Соберите статические файлы:

```bash
docker compose exec backend python manage.py collectstatic --noinput
```

При необходимости создайте учётную запись администратора:

```bash
docker compose exec backend python manage.py createsuperuser
```

Приложение будет доступно по адресам:

- Фронтенд: http://localhost:9000/
- Админ-панель: http://localhost:9000/admin/
- REST API: http://localhost:9000/api/

## Тома Docker

| Том | Назначение |
|---|---|
| pg_data | Постоянное хранилище базы данных PostgreSQL |
| static | Статические файлы фронтенда и бэкенда |
| media | Загруженные пользователями фотографии |

Остановите приложение:

```bash
docker compose down
```

Не используйте флаг `-v`, если не планируете удалять базу данных и загруженные файлы.

## Тестирование

Бэкенд:

```bash
docker compose exec backend python manage.py test cats
```

Фронтенд:

```bash
docker compose run --rm --no-deps -e CI=true frontend npm test -- --watch=false
```

Линтинг:

```bash
uvx ruff@0.17.6 check backend/
```

## CI/CD

GitHub Actions автоматически запускает тесты бэкенда, тесты фронтенда и проверку Ruff при пуше в любую ветку.

После успешного прохождения тестов в ветке `main` или `master` workflow собирает и публикует образы приложения на Docker Hub.

Необходимые секреты GitHub Actions:

- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN

## Образы на Docker Hub

- https://hub.docker.com/r/sttteampunk/kittygram_backend
- https://hub.docker.com/r/sttteampunk/kittygram_frontend
- https://hub.docker.com/r/sttteampunk/kittygram_gateway

## Развёртывание из опубликованных образов

Настройте `.env` по инструкции выше и дополнительно укажите:

```dotenv
DOCKERHUB_USERNAME=sttteampunk
```

Скачайте и запустите опубликованные образы:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

После готовности PostgreSQL примените миграции и соберите статические файлы:

```bash
docker compose -f docker-compose.production.yml exec backend python manage.py migrate
docker compose -f docker-compose.production.yml exec backend python manage.py collectstatic --noinput
```

## Статус проекта

- Локальная контейнеризация: завершена.
- Тесты бэкенда и фронтенда: проходят.
- Автоматический линтинг: проходит.
- Публикация на Docker Hub: работает.
- Деплой на удалённый сервер: отложен.
- Уведомления в Telegram: ожидают настройки.

В проекте сохранены исходные учебные версии зависимостей для совместимости с заданием. Среди них есть устаревшие пакеты, которые следует обновить перед выкладкой в публичный продакшен.
