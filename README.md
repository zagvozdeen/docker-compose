# Простой проект Docker Compose + Nginx + Go

Написал простой проект на Go.

Приложение берет данные из PostgreSQL, отдает по API эндпоинту на index.html.

index.html запрашивает данные с API и отрисовывает

Запустить:

1. `docker compose up -d --build`
2. Перейти на http://127.0.0.1:8080

![Demo](./DEMO.png)