# Итоги года 2026 — Telegram Mini App

Статическая страница отчёта «Итоги года 2026 — хейтеры вкозанчина» (@vkozanchynchat), адаптированная под Telegram WebView и готовый к деплою на любой HTTPS-хостинг.

Отчёт — 18 слайдов: обложка, 16 номинаций (включая «ПОПРОШАЙКА ГОДА» — топ тех, кто больше всех просил денег) и финальный слайд с героем года. Период: 20.03 — 28.12.2026, 987 451 сообщение.

## Файлы

- `index.html` — отчёт одним файлом: стили, шрифты (base64), скрипты и SVG внутри.
- `telegram-web-app.js` — официальный SDK Telegram (скачан с `https://telegram.org/js/telegram-web-app.js`), лежит рядом: страница не зависит от доступности telegram.org.
- `cover.png` — обложка 640×360 для `@BotFather`.
- `.nojekyll` — чтобы GitHub Pages не трогал файлы.

## Что сделано для TMA

- `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">`
- в `<head>` подключён `./telegram-web-app.js` (официальный SDK, локальная копия)
- в конце `<body>`: `tg.ready()`, `tg.expand()`, `tg.disableVerticalSwipes()`, цвета `setHeaderColor('#07040f')` / `setBackgroundColor('#07040f')` (всё под проверкой `window.Telegram && window.Telegram.WebApp`, в обычном браузере не ломается)
- высота секций: `100dvh` + `var(--tg-viewport-stable-height, 100dvh)`, фолбэк для `--u` без container queries — тоже через `100dvh`
- все пути встроенные/относительные: страница работает и с корня домена, и из подпапки вида `user.github.io/repo/`

## Деплой на GitHub Pages

```bash
git config --global user.name "Имя"
git config --global user.email "you@example.com"
git add . && git commit -m "Итоги года 2026 — TMA"
gh repo create itogi-2026 --public --source=. --push
gh api -X POST repos/<username>/itogi-2026/pages -f source[branch]=main -f source[path]=/
# → https://<username>.github.io/itogi-2026/
```

Альтернативы: `npx vercel --prod`, `npx netlify-cli deploy --prod --dir=.`, `npx wrangler pages deploy . --project-name=itogi-2026`.

## Регистрация в @BotFather

1. `@BotFather` → `/newapp`
2. Выбери бота, к которому цепляется Mini App
3. Название: `Итоги года 2026`
4. Описание: `Итоги года 2026 в чате «хейтеры вкозанчина»: 16 номинаций, 987 451 сообщение, топы активных, троллей, звёзд, ветеранов и главный попрошайка года.`
5. Фото 640×360: загрузи `cover.png`
6. GIF: пропустить
7. Web App URL: `https://<username>.github.io/itogi-2026/` (или твой HTTPS-домен)
8. Short name: `itogi2026`
