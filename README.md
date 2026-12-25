# cookbook

Личный кулинарный справочник — сайт: https://alexkozlovdeveloper.github.io/cookbook/

Собирается [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) из markdown в `docs/`;
при пуше в `master` GitHub Actions публикует его на GitHub Pages.

Локальный просмотр (необязательно):

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve   # http://127.0.0.1:8000
```

Или через Docker: `docker run --rm -p 8000:8000 -v "$PWD":/docs squidfunk/mkdocs-material`
