# Task 5. Smoke-тест в пайплайне

## Фрагмент workflow — джоба `smoke`

```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Run container
        run: |
          docker run -d --name smoke -p 8000:8000 \
            ghcr.io/refgomachine/pipeline-lab:sha-${{ github.sha }}

      - name: Smoke test
        run: |
          for i in $(seq 1 10); do
            if curl -sf http://localhost:8000/health; then
              echo "  <- health OK"
              break
            fi
            if [ "$i" -eq 10 ]; then
              echo "::error::health check failed after 10 attempts"
              exit 1
            fi
            sleep 2
          done
          echo "--- version check ---"
          curl -sf http://localhost:8000 | grep -Fq "${{ github.ref_name }}" \
            && echo "version OK: ${{ github.ref_name }}"
```

Как работает:
- `needs: docker` — ждёт джобу пуша образа;
- логинится в GHCR и поднимает контейнер из только что запушенного образа
  (тег `sha-<хэш коммита>`);
- ждёт `/health` с 10 попытками по 2 секунды, падает (`exit 1`), если так и не
  ответил;
- проверяет, что `/` содержит ожидаемую версию (`github.ref_name`).

## Скриншоты

- упавший прогон (health сломан на 500): _приложить_
- финальный зелёный прогон: _приложить_
