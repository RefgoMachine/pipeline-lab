# Task 4. Почините сломанный пайплайн

Три ошибки → три исправления:

1. **YAML-синтаксис**: шаг `- run: ruff check app` был вложен внутрь предыдущего
   `- run: pip install ...` (лишний отступ) — workflow не парсился, джобы не
   появлялись → выровнял отступ на уровень остальных шагов.

2. **Имя образа**: `ghcr.io/${{ github.repository_owner }}/DEMO-APP` содержал
   заглавные буквы (`DEMO-APP`, а `repository_owner` = `RefgoMachine`) — docker
   отвечал `repository name must be lowercase` → заменил на
   `ghcr.io/refgomachine/pipeline-lab` (строчными).

3. **Пуш без логина**: перед `docker/build-push-action` не было входа в GHCR,
   пуш падал с `denied` → добавил шаг `docker/login-action@v3` (`Login to GHCR`)
   перед пушем.

После починки `broken.yml` зелёный, образ запушен в GHCR — и файл удалён
из репозитория, чтобы не дублировал основной `ci.yml`.

## Скриншот зелёного прогона

- `4-1.png`, `4-2.png` — прогон `broken.yml` после починки (джобы `lint-test` и `docker` зелёные).
