# cookbook — правила

Личный кулинарный справочник на русском. Сайт: MkDocs Material → GitHub Pages
(https://alexkozlovdeveloper.github.io/cookbook/), деплой — `.github/workflows/pages.yml` при пуше в `master`.

## Git
- Коммитить и пушить сразу в `master`, без веток и PR. Заголовок коммита с суффиксом `[by Claude]`.

## Контент
- Страницы — в `docs/<раздел>/`: `tea/`, `recipes/{breakfast,soups,main,desserts}/`, `basics/`, `ingredients/`.
  Новый подраздел — папка с `index.md`.
- Рецепт оформлять по `templates/recipe.md`: front matter (`tags`, `time`, `servings`), разделы
  «Ингредиенты», «Шаги», «Заметки и варианты».
- Теги — 4 группы, строчными: кухня, тип блюда, время (`быстро` ≤20 мин / `средне` / `долго`), главный ингредиент.
  Перед новым тегом проверить существующие (`grep -rh -A6 '^tags:' docs`), не плодить синонимы.
- Имена файлов — латиницей, kebab-case (`miso-soup.md`).
- После добавления страницы — добавить ссылку в `index.md` её раздела.
- Фото — в `img/` рядом со страницей, webp, ≤ ~300 КБ.
- Меню строится из папок автоматически, `nav` в mkdocs.yml не задавать.

## Проверка
`mkdocs build --strict` должен проходить (битые ссылки и якоря = ошибка; якоря кириллицей: `#наборы-специй`). Локально:
`python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/mkdocs build --strict`
или через Docker (на этой машине нет pip/venv):
`docker run --rm -u $(id -u):$(id -g) -v "$PWD":/docs squidfunk/mkdocs-material build --strict`
