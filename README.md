Пересдача по облачным технологиям

Как устроено

Клиент приходит на `localhost:80` в Ingress-контроллер (`nginx`). Путь `/` он направляет в `frontend-svc` (2 пода `nginx`), путь `/api` в `backend-svc` (2 пода `Node.js`). Backend берет настройки из ConfigMap `backend-config` и токен из Secret `backend-secret`.

Репозиторий: `backend/` (код и `Dockerfile`), `k8s/` (манифесты), `kind-config.yaml` (конфиг кластера). Как запустить

1. `kind create cluster --name retake --config kind-config.yaml`
2. Установить `ingress-nginx` (controller-`v1.14.0`, провайдер `kind`) и дождаться готовности контроллера.
3. `docker build -t my-backend:1.0 backend/` и `kind load docker-image my-backend:1.0 --name retake`
4. `kubectl apply -f k8s/`
5. Проверить: `curl http://localhost/` и `curl http://localhost/api/hello`


### Создание и проверка кластера
<img width="1566" height="1049" alt="image" src="https://github.com/user-attachments/assets/1bea3479-bd4a-4d30-8146-056af4390afe" />


### Установка и проверка контроллера
<img width="2044" height="1147" alt="image" src="https://github.com/user-attachments/assets/dbae1569-04f6-486d-ad20-db52600cec26" />


### Сбор образа, его проверка и загрузка в kind
<img width="1956" height="1106" alt="image" src="https://github.com/user-attachments/assets/9a018313-41ae-4494-a8d9-00efaea6a52c" />


### Деплой
<img width="1946" height="888" alt="image" src="https://github.com/user-attachments/assets/4de9d647-e322-4fdd-96e4-4bf674fc6f7a" />


### Страница в браузере
<img width="1957" height="1051" alt="image" src="https://github.com/user-attachments/assets/36203588-5fb0-413e-959d-2602af1b31d7" />


### Проверка "ингресс"
<img width="2047" height="1151" alt="image" src="https://github.com/user-attachments/assets/b6b6858d-cd87-4d57-8a86-81d8cfe013ab" />


