# Task 2. Версия из git-тега

## Фрагмент workflow с metadata-action

```yaml
on:
  push:
    branches: [main]
    tags: ['v*']

- name: Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/refgomachine/pipeline-lab
    tags: |
      type=sha,prefix=sha-,format=long
      type=semver,pattern={{version}}
      type=raw,value=latest,enable={{is_default_branch}}

- name: Build image
  uses: docker/build-push-action@v6
  with:
    context: app
    load: true
    push: false
    build-args: APP_VERSION=${{ github.ref_name }}
    tags: ${{ steps.meta.outputs.tags }}
    labels: ${{ steps.meta.outputs.labels }}
    cache-from: type=gha
    cache-to: type=gha,mode=max

- name: Push image
  uses: docker/build-push-action@v6
  with:
    context: app
    push: true
    build-args: APP_VERSION=${{ github.ref_name }}
    tags: ${{ steps.meta.outputs.tags }}
    labels: ${{ steps.meta.outputs.labels }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

Что добавил:
- `type=sha,prefix=sha-,format=long` → тег `sha-<полный хэш>` на каждый коммит;
- `type=semver,pattern={{version}}` → семвер из git-тега (для `v0.1.0` — `0.1.0`);
- `type=raw,value=latest,enable={{is_default_branch}}` → `latest` только на ветке main;
- `APP_VERSION=${{ github.ref_name }}` → название тега или ветки, вместо хэша.

## Вывод `curl localhost:8080` с версией из тега

```
refgomachine@Matrodon:/var/home/refgomachine$ curl localhost:8080
{"service":"demo-app","version":"c3d7aa7c903f0fc304e8f20140b039ad325c6241"}
```
