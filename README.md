## Стек
- React (frontend)
- Node.js + Express (backend)
- nginx (reverse proxy + веб сервер)
- Docker + Docker Compose

## Как запустить
docker compose up -d --build

## Что реализовано
- multi-stage build для фронтенда
- nginx как reverse proxy для API и веб сервер для статики
- изоляция сервисов через Docker networks
- передача статики между контейнерами через именованный volume
