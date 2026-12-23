# Артём Исаев · CV Hub

Дизайн цифровых продуктов и айдентика. Портфолио, резюме и кейсы на базе [CV Hub](https://github.com/KeeGooRoomiE/cv_hub) Александра Гусарова. Лицензия MIT и исходное авторство сохранены.

## Локальный запуск

Node.js 24+. Из папки проекта:

```sh
npm ci
npm run cv:build
npm run dev
```

Контент: `src/content/cv/` и `src/content/showcase/`. Кейс «Фидента»: `public/media/projects/fidenta/`. Черновики и личные контакты в репозиторий не входят. В портфолио представлен только кейс «Фиденты».

Публикация: GitHub Pages → Source → GitHub Actions. Workflow Deploy CV Hub запускается из `main`. Для полного локального экспорта PDF и OG-изображений нужен Chromium для Playwright.
