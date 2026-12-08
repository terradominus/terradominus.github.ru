TERRA DOMINUS: готовый сайт
===========================
Как выложить на Cloudflare Pages (бесплатно):
1. Зарегистрируйтесь на cloudflare.com.
2. Workers и Pages -> Create -> Pages -> Upload assets.
3. Название проекта: terradominus. Перетащите ВСЮ папку terradominus-site (файл index.html должен лежать в корне). Нажмите Deploy.
4. Адрес будет terradominus.pages.dev.

После получения адреса:
- В index.html найдите строку  content="assets/og.jpg"  и замените на полный адрес, например
  content="https://terradominus.pages.dev/assets/og.jpg"
  (без этого ВКонтакте не покажет картинку при публикации ссылки).
- Кнопка "Поддержать": в index.html найдите  const DON_URL="";  и вставьте адрес из src нового
  виджета ЮMoney. Пока строка пустая, показывается запасной экран со ссылкой на сообщество.

Состав: index.html, assets (картинки и иконки), fonts (шрифты), vendor (библиотека карты).
Интернет для работы сайта не нужен, все файлы лежат внутри.
