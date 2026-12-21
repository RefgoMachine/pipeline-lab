# Task 6. Promotion: staging → release

## Ответ на вопрос: чем promotion отличается от `docker push` сразу в release?

Promotion — это управляемое перемещение/копирование уже проверенного артефакта
между репозиториями внутри Artifactory, без пересборки и без повторной загрузки с
клиента. docker push - прямая загрузка в Artifactory без промежуточного контроля.

Преймущества Promotion:
1. Качество: в release попадает только образ, прошедший проверку;
2. Скорость: образ не пересобирается и не качается заново — promotion
   копирует уже лежащий в Artifactory артефакт;
3. Повторяемость: образ не меняется — в release уходит ровно тот образ, что
   проверяли в тестах;
4. Разделение прав: пушить в тестовый контур может команда, а промоутить в release —
   только ответственный.

## Команда promotion
```
refgomachine@Matrodon:/var/home/refgomachine/main/ВУЗ/Projects/maga_devops_dz/pipeline-lab-students$ jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag 0.1.0 --copy
[Info] Promoted image pipeline-lab to: docker-release-local repository.
```

## Образ в release-репозитории

```
docker-release-local/pipeline-lab/
├── 0.1.0
└── sha256:... (слои)
```

## Обновлённый `deploy/docker-compose.yml`

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.0
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

## Проверка деплоя из release

```
refgomachine@Matrodon:/var/home/refgomachine/main/ВУЗ/Projects/maga_devops_dz/pipeline-lab-students$ curl localhost:8080
{"service":"demo-app","version":"v0.1.0"}

refgomachine@Matrodon:/var/home/refgomachine/main/ВУЗ/Projects/maga_devops_dz/pipeline-lab-students$ curl localhost:8080/health
{"status":"ok"}
```
