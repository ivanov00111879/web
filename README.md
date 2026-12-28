# Развертывание веб приложения

## Архитектура стенда
Стенд разворачивается на базе виртуальной машины **Ubuntu 26 (`ubuntu-26`)** под управлением VirtualBox. Внутри ВМ запускаются 5 изолированных Docker-контейнеров, объединенных в общую сеть `app-network`:

* **Nginx** (`nginx:1.15.12-alpine`) — единая точка входа, маршрутизирует трафик по разным портам на соответствующие приложения.
* **Python / Django** (кастомный образ на базе `python:3.8.3` + `gunicorn`) — доступен на порту **8081**.
* **JavaScript / Node.js** (`node:16.13.2-alpine3.15`) — доступен на порту **8082**.
* **PHP / WordPress** (`wordpress:5.1.1-fpm-alpine`) + **MySQL** (`mysql:8.0`) — работает через FastCGI, доступен на порту **8083**.


## Пошаговая инструкция по развертыванию

### используем импортированный бокс ubuntu-26
```
vagrant box add --name ubuntu-26 /путь/к/файлу/ubuntu-26.box
```

### Запуск и автоматическая настройка стенда
Перейдите в корневую директорию репозитория и запустите развертывание:
```
vagrant up
```

**Что происходит на этом этапе:**
1. **Vagrant** создает виртуальную машину `DynamicWeb` на базе образа `ubuntu-26` (2 CPU, 2048 MB RAM) и пробрасывает порты `8081`, `8082`, `8083` с гостевой ОС на `localhost` хост-машины.
2. **Ansible** автоматически подключается к ВМ по SSH и выполняет сценарий `prov.yml`:
   * устанавливает пакеты `docker.io` и `docker-compose-v2`;
   * запускает службу `docker` и добавляет пользователя `vagrant` в группу `docker`;
   * копирует директорию `project/` на виртуальную машину;
   * запускает сборку и старт всех контейнеров в фоновом режиме (`docker compose up -d --build`).

---

## Проверка правильности выполненной работы

После завершения работы `vagrant up` все три веб-приложения доступны с хост-машины по проброшенным портам.

### Проверка через терминал (`curl`)
```
# 1. Проверка Django (порт 8081) — ожидается статус 200 OK
curl -I http://localhost:8081/
ubuntu@HOST:~/web$ curl -I http://localhost:8081/
HTTP/1.1 200 OK
Server: nginx/1.15.12
Date: Mon, 28 Dec 2026 13:48:51 GMT
Content-Type: text/html
Content-Length: 16351
Connection: keep-alive
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: same-origin

# 2. Проверка Node.js (порт 8082) — ожидается ответ "Hello from node js server"
curl http://localhost:8082/
ubuntu@HOST:~/web$ curl -I http://localhost:8082/
HTTP/1.1 200 OK
Server: nginx/1.15.12
Date: Mon, 28 Dec 2026 13:49:52 GMT
Content-Type: text/plain
Connection: keep-alive

# 3. Проверка WordPress (порт 8083) — ожидается редирект 302 Found на страницу установки install.php
curl -I http://localhost:8083/
ubuntu@HOST:~/web$ curl -I http://localhost:8083/
HTTP/1.1 302 Found
Server: nginx/1.15.12
Date: Mon, 28 Dec 2026 13:47:48 GMT
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
X-Powered-By: PHP/7.2.18
Expires: Wed, 11 Jan 1984 05:00:00 GMT
Cache-Control: no-cache, must-revalidate, max-age=0
X-Redirect-By: WordPress
Location: http://localhost:8083/wp-admin/install.php
```
---
