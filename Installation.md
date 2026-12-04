# 💻 Инсталиране и локална среда

[[← Начална страница|Home]] · [[Разработка|Development-Guide]] · [[Публикуване|Deployment]]

## Изисквания

- **Node.js 22**.
- **pnpm**, според `packageManager` в `package.json` (в момента pnpm 10.28.0).
- **Git** за клониране.
- **Bash** и **Python 3** за `scripts/build.sh`, включително на Windows (Git Bash или WSL).
- Достатъчно дисково пространство за Node зависимости, генерирани ресурси и видео.

## Клониране

```bash
git clone https://github.com/biramentv-ux/svetlina-i-kod.git
cd svetlina-i-kod
corepack enable
pnpm install --frozen-lockfile
```

За разработка:

```bash
pnpm dev
```

За финално сглобяване:

```bash
pnpm build
```

`pnpm build` изпълнява `scripts/build.sh`, който генерира шрифтове, уроци и видеометаданни, пакетира с Parcel и вгражда необходимите ресурси с `html-inline`.

## Получени файлове

| Път | Назначение |
|---|---|
| `bundle.html` | Самостоятелна офлайн версия |
| `deploy/index.html` | Копие за публикуване |
| `dist/` | Междинни build файлове |

Видеофайловете се публикуват **отделно**; не разчитай, че всеки урок с видео ще се възпроизвежда без мрежа.

## Проверки

```bash
node scripts/check-i18n.mjs
pnpm build
```

За автоматизираната компилация и издаване използвай [[Публикуване|Deployment]].

## Отстраняване на проблеми

- Ако `pnpm` липсва: провери `corepack` и PATH за Node.js.
- Ако `bash` или `python3` липсват на Windows: стартирай в Git Bash или WSL.
- Ако `bundle.html` не се генерира: провери грешките от `scripts/build.sh` и генерираните файлове, вместо да редактираш `deploy/index.html` ръчно.
- За по-стари библиотеки използвай lockfile, а не произволни автоматични обновявания на зависимости.
