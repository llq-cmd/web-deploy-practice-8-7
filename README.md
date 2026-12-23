# Практика 8.7 — деплой, SSH, пользователи, rsync и /static

Проект содержит сайт new_year_application (Flask) и workflow GitHub Actions, который выполняет роль удалённого Linux-сервера.

Задачи:
1. Создание пользователя и вход по SSH-ключу.
2. Настройка ~/.ssh/config для входа без указания ключа.
3. Деплой сайта через rsync.
4. Подключение snowstorm.js.
5. Раздача статики через /static.

Как запустить локально:
    cd new_year_application
    pip install flask
    python app.py
Открыть http://127.0.0.1:5000/

GitHub Actions выполняет:
- ssh-keygen и запуск sshd на порту 2222;
- adduser testuser, копирование ключа, ssh -v testuser@127.0.0.1;
- ~/.ssh/config и вход ssh 127.0.0.1;
- deluser testuser;
- adduser deployuser и rsync проекта;
- запуск Flask, проверку / и /static/... с сохранением логов.

Логи выполнения сохраняются в artifact practice-8-7-logs и в Summary запуска.

GitHub Pages:
В настройках репозитория Settings -> Pages -> Deploy from a branch -> main -> /docs -> Save.
После публикации сайт будет доступен по адресу https://<username>.github.io/<repo>/
