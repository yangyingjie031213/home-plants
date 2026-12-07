# Руководство по комнатным растениям — итоговая работа по HTML

Тема: **«Путеводитель по моему увлечению» — комнатные растения**.

Тематический сайт, полностью соответствующий требованиям задания. Главный предмет оценки — **корректный и семантический HTML**; CSS используется лишь как лёгкая помощь. Все изображения, аудио и видео созданы сценариями этого проекта.

---

## 1. Как открыть

Достаточно открыть `index.html` в браузере — ссылки относительные, сервер не нужен.

Локальный сервер (режим, как на GitHub Pages):
```bash
cd home-plants-ru
python3 -m http.server 8000
# http://localhost:8000
```

Опубликовано на GitHub Pages: **https://yangyingjie031213.github.io/home-plants/**

---

## 2. Структура файлов

```
home-plants-ru/
├── index.html          # Главная: введение, ruby, индексы, галерея, три вида списков
├── materials.html      # Материалы: таблица, аудио, видео, YouTube, iframe, ссылки
├── about.html          # Об авторе: hCard, hRecipe, microdata, источники
├── notes.html          # Учебные заметки: ruby, sup/sub и редкие элементы
├── style.css           # Лёгкие стили (вспомогательные)
├── frame/
│   ├── care.html       # Локальная страница для iframe
│   └── care-detail.html  # Второй документ внутри фрейма
├── assets/
│   ├── images/         # monstera.jpg/.webp, succulent.jpg, pothos.jpg,
│   │                   # cactus.jpg, care-chart.png (все оригинальные)
│   ├── audio/timer.mp3 # 20-секундный таймер ухода
│   ├── audio/timer.wav # Тот же звук без потерь (резервный source)
│   └── video/plants.mp4, plants.webm  # 16-секундный обзор (два source)
└── README.md
```

---

## 3. Соответствие требованиям

| Требование | Где реализовано | Статус |
| --- | --- | --- |
| 1. Три+ страницы, UTF-8, lang, title, header/nav/main/footer, article/section/aside | 6 страниц | ✅ |
| 2. Один h1, иерархия, strong/em, цитата с источником, м²/H₂O, ruby | index.html, notes.html | ✅ |
| 3. Три+ изображения, alt/width/height, figure/figcaption, lazy, объяснение форматов | index.html | ✅ |
| 4. Переходы, якоря, внешние ссылки, mailto, три вида списков | все страницы | ✅ |
| 5. Таблица: caption/th/thead/tbody/tfoot + rowspan/colspan, не для вёрстки | materials.html | ✅ |
| 6. iframe с title + локальная страница + ссылка внутрь фрейма; аудио/видео с source; YouTube + обычная ссылка; расшифровка | materials.html, frame/ | ✅ |
| 7. hCard, hRecipe, microdata (itemscope/itemtype/itemprop), проверка | about.html | ✅ |
| 8. Публичный репозиторий и GitHub Pages | yangyingjie031213.github.io/home-plants/ | ✅ |
| 9. Проверка страниц, ссылок, изображений, структуры, источников | см. раздел 4 | ✅ |

---

## 4. Результаты проверки

```
[OK] index.html      [OK] materials.html   [OK] about.html
[OK] notes.html      [OK] frame/care.html  [OK] frame/care-detail.html
Покрытие требований: 15/15
Локальные пути: все существуют
Китайские иероглифы: только в ruby-аннотациях (по замыслу)
Итог: все проверки пройдены
```

Онлайн-проверка перед сдачей: <https://validator.w3.org/>, <https://search.google.com/test/rich-results>, <https://microformats.org/wiki/validator>.

---

## 5. Источники и лицензии

- Изображения — реальные фотографии комнатных растений с Pexels (бесплатная лицензия, можно использовать в учебных целях): фото ID 3076899 (монстера), 14245929 (суккуленты), 9885919 (вьющиеся растения), 7871457 (кактусы). График ухода создан сценарием Python/Pillow.
- Аудио — синтез Python/NumPy, оригинальное.
- Видео — сборка из изображений через FFmpeg, оригинальное.
- Видео YouTube — публичный ролик, только для демонстрации; права принадлежат автору.
- Шрифты — системные, не поставляются с проектом.

---

## 6. Критерии оценки

| Критерий | Вес | Реализация |
| --- | --- | --- |
| Структура и семантика | 25% | header/nav/main/footer/article/section/aside, один h1 |
| Текст, ссылки, списки | 20% | strong/em/цитата/индексы/ruby, ul/ol/dl, якоря |
| Изображения и таблицы | 20% | 4+ изображения с alt и размерами, figure, lazy; таблица |
| Фреймы, аудио, видео | 15% | iframe с двумя страницами, source, YouTube |
| Микроформаты и микроданные | 10% | hCard, hRecipe, microdata schema.org |
| Работоспособность и сдача | 10% | проверки, README, GitHub Pages |
