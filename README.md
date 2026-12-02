# FiR — сайт приложения

Простой сайт приложения FiR для GitHub Pages: о приложении, политика конфиденциальности, условия использования и поддержка — на английском и русском. Без сборки, без внешних шрифтов, скриптов и счётчиков: обычные HTML-файлы и один CSS.

## Как включить сайт (один раз)

1. Откройте https://github.com/Valibek123/fir-site
2. Нажмите **Settings** (вкладка вверху справа, значок шестерёнки).
3. В меню слева выберите **Pages**.
4. В блоке **Build and deployment** → **Source** выберите **Deploy from a branch**.
5. Ниже, в **Branch**, выберите **main**, рядом папку **/ (root)** и нажмите **Save**.
6. Подождите 1–3 минуты и обновите страницу. Вверху появится надпись «Your site is live at …».

Адрес сайта: **https://valibek123.github.io/fir-site/**

Ссылки для приложения и App Store Connect:

| Что | Адрес |
|---|---|
| Сайт (Marketing URL) | https://valibek123.github.io/fir-site/ |
| Политика конфиденциальности (`PRIVACY_URL`, Privacy Policy URL) | https://valibek123.github.io/fir-site/privacy/ |
| Условия использования (`TERMS_URL`) | https://valibek123.github.io/fir-site/terms/ |
| Поддержка (Support URL) | https://valibek123.github.io/fir-site/support/ |
| Русские версии | те же адреса с `/ru/`, например https://valibek123.github.io/fir-site/ru/privacy/ |

## Данные владельца (вписаны 02.12.2026)

| Что | Значение |
|---|---|
| Почта поддержки | fir.app.support@gmail.com |
| Имя разработчика | Yuldashev Valibek |
| Страна | South Korea / Южная Корея |
| Дата вступления в силу | 10 December 2026 / 10.12.2026 |

Осталось заменить позже: кнопку «Coming soon to the App Store» / «Скоро в App Store» (`href="#"` в `index.html` и `ru/index.html`) — когда приложение выйдет, поставить ссылку на страницу в App Store и официальный значок Apple «Download on the App Store» (с сайта Apple Marketing Tools).

Если поменяется почта, имя или страна — их нужно заменить во всех 8 файлах `index.html`. Если меняется текст политики или условий — обновить и дату.

## Файлы

- `index.html`, `privacy/`, `terms/`, `support/` — английские страницы
- `ru/…` — русские страницы
- `assets/style.css` — стиль (тёмная тема, светлая включается автоматически по настройке телефона/компьютера)
- `assets/icon.svg` — значок сайта
- `.nojekyll` — говорит GitHub Pages отдавать файлы как есть

Если что-то в приложении начнёт работать с данными иначе (например, появится реклама или аккаунты), политику и условия нужно обновить вместе с датой.
