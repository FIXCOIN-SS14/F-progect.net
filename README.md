# Три вики на одном сайте

Как теперь устроен репозиторий:

```
index.html          ← новая стартовая страница с тремя квадратиками
f-arts/
  index.html        ← текущая вики F-arts (плюс кнопка «←» в углу)
  style.css
  app.js
  data.js
  pages.js
  photos.js
  glitch.js
ori-protogen/       ← появится позже
ss14/               ← появится позже
```

Папки `ori-protogen/` и `ss14/` пока можно не создавать: плитки на них
не ссылаются, пока в конфиге стоит `active: false`.

---

## Как разложить файлы

### Вариант 1 — через git (проще всего)

Скачай репозиторий, положи рядом два файла из этой папки и выполни:

```bash
git clone https://github.com/FIXCOIN-SS14/wiki.F-arts.net.git
cd wiki.F-arts.net

mkdir f-arts
git mv index.html style.css app.js data.js pages.js photos.js glitch.js f-arts/

# теперь скопируй сюда файлы:
#   index.html        → в корень репозитория
#   f-arts/index.html → в папку f-arts/ (заменить)

git add -A
git commit -m "Три вики: стартовая страница с плитками, F-arts в подпапке"
git push
```

### Вариант 2 — прямо на github.com, без установки git

1. Открой любой из семи файлов (`style.css`, `app.js`, …) → карандаш →
   в поле имени файла допиши папку: `f-arts/style.css` → Commit.
   Повтори для `app.js`, `data.js`, `pages.js`, `photos.js`, `glitch.js`
   и **в последнюю очередь** для `index.html` (он станет `f-arts/index.html`).
2. Замени содержимое `f-arts/index.html` на файл `f-arts/index.html` из этой папки
   (там добавлена кнопка «←» для возврата на стартовую).
3. Add file → Upload files → загрузи новый `index.html` в корень.

---

## Где менять названия плиток

В корневом `index.html` найди блок `const WIKIS` — это единственное место,
которое нужно править:

```js
const WIKIS = [
  { name: "F-arts",       href: "f-arts/",       active: true,  cap: "миры и персонажи" },
  { name: "Ori Protogen", href: "ori-protogen/", active: false, cap: "" },
  { name: "SS14",         href: "ss14/",         active: false, cap: "" }
];
```

- `name` — надпись на плитке, любая.
- `href` — папка с вики.
- `active` — когда вики готова, поменяй `false` на `true`: плитка перестанет
  быть серой, уберётся пометка «скоро» и появится ссылка.
- `cap` — мелкая подпись под названием, `""` — без неё.

Порядок плиток = порядок строк в этом списке.

---

## Мелочи

- Старые ссылки вида `wiki.f-arts.net/#/worlds` не сломаются: стартовая
  страница сама перекидывает их на `f-arts/#/worlds`.
- В самой вики F-arts появилась круглая кнопка «←» слева в верхней панели —
  возврат на стартовую. Если она мешает, убери строку
  `<a class="btn-back" …>←</a>` в `f-arts/index.html`.
- Тема только тёмная: `color-scheme: dark` прописан жёстко, светлых стилей нет.
- Стиль стартовой намеренно не похож на вики: острые углы, тонкие линии,
  шрифты Golos Text + JetBrains Mono, единственный акцент — жёлто-зелёный
  `#c9f24d`. Цвета правятся в `:root` в начале `index.html`.
- При наведении активная плитка заливается светлым — это и есть «кнопка».
