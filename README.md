# Website of psychologist Yulia Shevchenko

**[psycholog.now](https://psycholog.now)** — the website of a private psychologist who offers online consultations in Russian.
The goal: a client quickly understands what the psychologist works with, how much it costs, and can write in their preferred messenger.

The site is built from scratch, with no site builders or CMS: static HTML plus a custom Node.js admin panel in which the psychologist
edits texts, prices and reviews and writes articles herself — no developer needed.

> This repository contains the **finished site** (what a visitor sees). The page generator and the admin panel live in the private part
> of the project: they handle passwords and client data, so their code is not published here.

---

## What the site offers

- **Home page** with a slider (swipe, infinite loop, autoplay), "What I work with" and "How to start" blocks, and reviews.
- **Services and prices**: service cards with discounts, consultation packages — the price in rubles and, right next to it, approximately in dollars,
  with savings calculated automatically; frequently asked questions.
- **About me**: background, approach, and a carousel of diplomas and certificates with full-screen view.
- **Reviews**: a "Write a review" form with moderation (only approved reviews appear on the site) and reviews from an external platform.
  Both feeds can be browsed by swipe and arrows and are sorted by review date.
- **Articles**: article list and article pages, cover images, author byline, markup for search engines.
- **Documents**: Privacy Policy and Consultation Terms.
- **Dark theme**, responsive layout from 320 px up to wide screens, contact buttons available from any screen.

## Admin panel (private part)

A custom admin panel with no frameworks — the psychologist works in it herself:

- sections: slider, home page, services and packages, contacts, "About me", reviews, articles, documents, statistics;
- **preview** of any change on phone and desktop before publishing, after which the site is rebuilt in a couple of seconds;
- **article editor**: headings, lists, quotes, images with captions, drafts;
- photo upload with automatic WebP compression and resizing for phone and desktop;
- **version history** of texts (last 100) and a one-click full backup download;
- **statistics**: a custom cookie-free visit counter plus Yandex Metrica and Google Analytics in a single section;
- review moderation: new reviews arrive "pending approval" with a marker in the menu.

## Technologies

| Part | What is used |
|---|---|
| Site | HTML, CSS, vanilla JavaScript — no frameworks or bundlers |
| Page generator | Node.js: all texts live in a single JSON file, and the script builds all pages, `sitemap.xml`, `robots.txt` and `llms.txt` from it |
| Admin panel | Node.js without frameworks (built-in `http`), the only dependency is `sharp` for image processing |
| Hosting | ordinary shared hosting with cPanel: Apache + Passenger for the Node application, scheduled backups |

Why this way: a static site is fast, cheap to host and rarely breaks, while the admin panel is needed only by the psychologist —
so there is no database and no CMS; everything is in a single JSON file that is easy to back up and move to another server.

## Speed, SEO and accessibility

- **Lighthouse (mobile):** performance 99, best practices 100, accessibility 96
  (the one issue found — heading order — was fixed before launch).
- Images in WebP with `srcset`, lazy loading, css/js with a version fingerprint in the URL, gzip and long-term caching.
- **SEO:** every page has its own title and description, a single `h1` (including after JS — for slide copies in the carousel
  the heading becomes `h2`), canonical, Open Graph, a sitemap with real modification dates, redirects to https and non-www.
- **Structured data** (Schema.org JSON-LD as one linked "graph"): specialist and services with prices, FAQ,
  articles with author, breadcrumbs, profile.
- **AI search:** `llms.txt` with a summary of the site, explicit access for AI bots in `robots.txt`.
- **Accessibility:** proper roles on the carousel, labels on all buttons and fields, skip-to-content from the keyboard,
  correct heading order.

## Security and privacy

- Strict **Content Security Policy**: only the site's own scripts and explicitly allowed counters run on the pages.
- **Analytics only after consent** on the cookie banner; when consent is withdrawn, counter cookies are deleted.
  Webvisor, advertising features and personalization are disabled.
- Admin panel: the password is stored only as a salted **scrypt** hash, brute-force protection (lockouts by IP and login),
  CSRF tokens and Origin checks, sessions are tied to the password — changing the password logs everyone out.
- Security headers (HSTS, nosniff, Referrer-Policy, X-Frame-Options, Permissions-Policy).
- Keys, client data and source documents never make it into the repository: a git hook checks this before every commit.

## Repository structure

```
index.html, services.html, about.html, contacts.html   — pages (built by the generator)
articles.html, article-*.html                           — article list and articles
privacy.html, terms.html, 404.html                      — documents and a custom 404 page
css/style.css                                           — all styles, light and dark theme
js/main.js                                              — slider, carousels, menu, cookie, counters
js/config.js                                            — public settings (counter IDs)
js/theme-init.js                                        — theme applied before render, no flash
img/                                                    — photos in WebP (+ 640 and 1080 sizes for slides)
.githooks/pre-commit                                    — prevents committing keys and personal files
```

Pages in this repository are **not edited by hand** — they are rebuilt by the generator from the admin panel.
Indexing of this copy is disabled (`noindex`): only the main domain should appear in search.

---

Developed by **Pavel (Drikki)** — frontend developer (React, Next.js, Node.js, TypeScript).

Author: [Pavel (Drikkii)](https://github.com/Drikkii), full-stack JS/TS developer.

---

## Русская версия (Russian version)

# Сайт психолога Юлии Шевченко

**[psycholog.now](https://psycholog.now)** — сайт частного психолога, который консультирует онлайн на русском языке.
Задача — чтобы клиент быстро понял, с чем психолог работает, сколько это стоит, и написал в удобный мессенджер.

Сайт сделан с нуля, без конструкторов и CMS: статический HTML + своя админка на Node.js, в которой психолог сама
меняет тексты, цены, отзывы и пишет статьи — без программиста.

> В этом репозитории — **готовый сайт** (то, что видит посетитель). Генератор страниц и админка — в закрытой части
> проекта: в них работа с паролями и данными клиентов, поэтому их код здесь не публикуется.

---

## Что умеет сайт

- **Главная** со слайдером (свайп, бесконечная лента, автопрокрутка), блоки «С чем я работаю», «Как начать», отзывы.
- **Услуги и цены**: карточки услуг со скидками, пакеты консультаций — цена в рублях и сразу примерно в долларах,
  экономия считается автоматически; частые вопросы.
- **Обо мне**: история, подход, карусель дипломов и сертификатов с полноэкранным просмотром.
- **Отзывы**: форма «Написать отзыв» с модерацией (на сайт попадает только одобренное) и отзывы с внешней площадки.
  Обе ленты листаются свайпом и стрелками и сортируются по дате отзыва.
- **Статьи**: список и страницы статей, обложки, подпись автора, разметка для поисковиков.
- **Документы**: Политика конфиденциальности и Условия консультаций.
- **Тёмная тема**, адаптив от 320 px до широких экранов, кнопки связи с любого экрана.

## Админка (закрытая часть)

Своя админ-панель без фреймворков — психолог работает в ней сама:

- разделы: слайдер, главная, услуги и пакеты, контакты, «Обо мне», отзывы, статьи, документы, статистика;
- **предпросмотр** любого изменения на телефоне и ПК до публикации, затем сайт пересобирается за пару секунд;
- **редактор статей**: заголовки, списки, цитаты, картинки с подписями, черновики;
- загрузка фото с автоматическим сжатием в WebP и нарезкой размеров для телефона и ПК;
- **история версий** текстов (100 последних) и скачивание полного бэкапа одной кнопкой;
- **статистика**: свой счётчик посещений без cookie + Яндекс Метрика и Google Analytics в одном разделе;
- модерация отзывов: новые приходят «на одобрение» с отметкой в меню.

## Технологии

| Часть | Что использовано |
|---|---|
| Сайт | HTML, CSS, ванильный JavaScript — без фреймворков и сборщиков |
| Генератор страниц | Node.js: тексты лежат в одном JSON, скрипт собирает из них все страницы, `sitemap.xml`, `robots.txt`, `llms.txt` |
| Админка | Node.js без фреймворков (встроенный `http`), единственная зависимость — `sharp` для обработки фото |
| Хостинг | обычный shared-хостинг с cPanel: Apache + Passenger для Node-приложения, бэкапы по расписанию |

Почему так: статический сайт быстрый, дешёвый в хостинге и почти не ломается, а админка нужна только психологу —
поэтому никакой базы данных и CMS, всё в одном JSON-файле, который легко бэкапить и переносить на другой сервер.

## Скорость, SEO и доступность

- **Lighthouse (телефон):** производительность 99, рекомендации 100, специальные возможности 96
  (найденное замечание — порядок заголовков — исправлено до запуска).
- Картинки в WebP с `srcset`, ленивая загрузка, css/js с отпечатком версии в адресе, gzip и долгий кеш.
- **SEO:** у каждой страницы свой title и description, один `h1` (в том числе после JS — у копий слайдов в карусели
  заголовок становится `h2`), canonical, Open Graph, sitemap с реальными датами изменения, редиректы на https и без www.
- **Структурированные данные** (Schema.org JSON-LD одной связанной «картой»): специалист и услуги с ценами, FAQ,
  статьи с автором, хлебные крошки, профиль.
- **ИИ-поиск:** `llms.txt` с выжимкой о сайте, явный доступ для ИИ-ботов в `robots.txt`.
- **Доступность:** правильные роли у карусели, подписи у всех кнопок и полей, переход к содержанию с клавиатуры,
  порядок заголовков.

## Безопасность и приватность

- Строгая **Content Security Policy**: на страницах выполняются только свои скрипты и явно разрешённые счётчики.
- **Аналитика только после согласия** на плашке cookie; при отзыве согласия cookie счётчиков удаляются.
  Вебвизор, рекламные функции и персонализация отключены.
- Админка: пароль хранится только как хеш **scrypt** с солью, защита от подбора (блокировки по IP и логину),
  CSRF-токены и проверка Origin, сессии привязаны к паролю — смена пароля выбрасывает всех.
- Заголовки безопасности (HSTS, nosniff, Referrer-Policy, X-Frame-Options, Permissions-Policy).
- В репозиторий не попадают ключи, данные клиентов и исходники документов: это проверяет git-хук перед каждым коммитом.

## Структура репозитория

```
index.html, services.html, about.html, contacts.html   — страницы (собраны генератором)
articles.html, article-*.html                           — список статей и статьи
privacy.html, terms.html, 404.html                      — документы и своя страница 404
css/style.css                                           — все стили, светлая и тёмная тема
js/main.js                                              — слайдер, карусели, меню, cookie, счётчики
js/config.js                                            — публичные настройки (номера счётчиков)
js/theme-init.js                                        — тема до отрисовки, без вспышки
img/                                                    — фото в WebP (+ размеры 640 и 1080 для слайдов)
.githooks/pre-commit                                    — не даёт закоммитить ключи и личные файлы
```

Страницы в этом репозитории **не правятся руками** — их пересобирает генератор из админки.
Индексация этой копии отключена (`noindex`): в поиске должен быть только основной домен.

---

Разработка: **Павел (Drikki)** — фронтенд-разработчик (React, Next.js, Node.js, TypeScript).
