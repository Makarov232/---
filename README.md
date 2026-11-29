Пересдача по облачным технологиям

Как устроено

Клиент приходит на `localhost:80` в Ingress-контроллер (`nginx`). Путь `/` он направляет в `frontend-svc` (2 пода `nginx`), путь `/api` в `backend-svc` (2 пода `Node.js`). Backend берет настройки из ConfigMap `backend-config` и токен из Secret `backend-secret`.

Репозиторий: `backend/` (код и `Dockerfile`), `k8s/` (манифесты), `kind-config.yaml` (конфиг кластера). Как запустить

1. `kind create cluster --name retake --config kind-config.yaml`
2. Установить `ingress-nginx` (controller-`v1.14.0`, провайдер `kind`) и дождаться готовности контроллера.
3. `docker build -t my-backend:1.0 backend/` и `kind load docker-image my-backend:1.0 --name retake`
4. `kubectl apply -f k8s/`
5. Проверить: `curl http://localhost/` и `curl http://localhost/api/hello`

Ниже предоставлены скриншоты с этапами выполнения задания

Создание кластера и его проверка
