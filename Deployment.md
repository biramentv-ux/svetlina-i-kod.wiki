# 🚀 GitHub Pages и публикуване

[[← Начална страница|Home]] · [[Инсталация|Installation]] · [[Архитектура|Architecture]]

## Текущ публичен адрес

**https://shkola.dyrakarmy.eu/**

На **4 декември 2026 г.** сайтът върна `HTTP 200`. GitHub Actions workflow `Сглобяване и публикуване` приключи успешно за commit **`d7e11486637c54afaf8bcf61ca9170916d7e098f`**.

[Виж изпълнението](https://github.com/biramentv-ux/svetlina-i-kod/actions/runs/47287705454) · [Последните публикувания](https://github.com/biramentv-ux/svetlina-i-kod/actions/workflows/deploy.yml)

## Автоматично публикуване

Файл: `.github/workflows/deploy.yml`. Тригери: push към `main` и ръчно `workflow_dispatch`.

1. Checkout на изходния код.
2. Node.js 22, pnpm, `pnpm install --frozen-lockfile`.
3. `bash scripts/build.sh` → `bundle.html` и `deploy/index.html`.
4. Подготовка на папка `site/` с `index.html`, `404.html` и отделно копиране на наличните `videos/*.mp4`.
5. Публикуване с GitHub Pages Actions.
6. Генериране на CID/CAR за IPFS и опционално pin към собствен Kubo възел, ако са предоставени съответните secrets.

## GitHub Pages настройки

В хранилището: **Settings → Pages → Build and deployment → Source: GitHub Actions**. При конфигуриран потребителски домейн е посочен `shkola.dyrakarmy.eu`.

**Не променяй DNS записи автоматично**, ако сайтът е достъпен и няма доказан проблем. DNS за други проекти е извън обхвата на тази Wiki.

## Проверка след deployment

- Workflow завършил с `success` **за актуалния SHA**.
- GitHub Pages job `pages` е успешен.
- Адресът връща `HTTP 200` по HTTPS.
- В браузъра работят: навигация, курс, урок, езиков превключвател, запис/импорт на напредък.
- Проверка на истински мобилен браузър, когато се прави release acceptance.

Зелен CI означава, че проверените задачи са успешни, **не** доказва самостоятелно пълно покритие на всички браузъри и видео функции.

## IPFS

Workflow може да изчисли CID и да предостави CAR artifact. **Достъпността в IPFS изисква поне един pin-ващ възел**; наличието на CID само по себе си не гарантира постоянен хостинг. Виж `deploy/README.md` за допълнителни варианти за разпространение.

## Връзки

[Код](https://github.com/biramentv-ux/svetlina-i-kod) · [Actions](https://github.com/biramentv-ux/svetlina-i-kod/actions) · [Публикуван сайт](https://shkola.dyrakarmy.eu/)
