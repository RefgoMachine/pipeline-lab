# Task 1. Кэш

## Фрагмент итогового `ci.yml` с кэшами

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: app/requirements-dev.txt

- uses: docker/setup-buildx-action@v3

- name: Build image
  uses: docker/build-push-action@v6
  with:
    context: app
    load: true
    push: false
    build-args: APP_VERSION=${{ github.sha }}
    tags: ghcr.io/refgomachine/pipeline-lab:${{ github.sha }}
    cache-from: type=gha
    cache-to: type=gha,mode=max

- name: Push image
  uses: docker/build-push-action@v6
  with:
    context: app
    push: true
    build-args: APP_VERSION=${{ github.sha }}
    tags: |
      ghcr.io/refgomachine/pipeline-lab:${{ github.sha }}
      ghcr.io/refgomachine/pipeline-lab:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

## Время джобы `docker` до/после

- до (первый прогон, кэш ещё пуст): **58 с**
- после (второй прогон, кэш попадает): **53 с**
- шаг `Build image`: **14 с → 8 с** — главный выигрыш от кэша слоёв
- (скриншоты логов приложены)

## Почему второй прогон быстрее

Второй прогон быстрее, потому что кэш из докер слоев уже сохранен, слои пересобирать не нужно.
