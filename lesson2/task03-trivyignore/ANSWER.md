# Task 3. HIGH-находки и .trivyignore

## Шаг 1

`severity: CRITICAL,HIGH` даёт 51 HIGH. Все они — в системных
пакетах базового образа python: util-linux, sqlite3,
systemd, ncurses, dpkg, acl и т.п. со статусом `affected` — исправления ещё
не выпущены. это пакеты чужого базового образа, а не наши.

## Шаг 2

`ignore-unfixed: "true"` отфильтровал все находки без фикса. Осталась одна:

- **CVE-2025-47273** — `setuptools` 70.3.0 (фикс 78.1.1), Path Traversal в PackageIndex.

## Шаг 3

Выбрал `.trivyignore`, потому что:
- setuptools не используется в рантайме (приложение — Flask-сервис);
- уязвимость в PackageIndex — функции загрузки пакетов на этапе сборки;
- фактически установленный setuptools уже новее фикса — находка phantom:
  проверил, `pip install "setuptools>=78.1.1"` её не снимает (trivy всё равно
  видит 70.3.0).

### Содержимое `.trivyignore`

```
CVE-2025-47273
```

### Правка workflow

```yaml
- name: Scan image with Trivy
  uses: aquasecurity/trivy-action@v0.36.0
  with:
    image-ref: ghcr.io/refgomachine/pipeline-lab:sha-${{ github.sha }}
    severity: CRITICAL,HIGH
    ignore-unfixed: "true"
    trivyignores: .trivyignore
    exit-code: "1"
```
