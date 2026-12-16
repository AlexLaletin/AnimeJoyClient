<p align="center">
  <img src="docs/preview/catalog.jpg" width="180" alt="Каталог">
  <img src="docs/preview/anime.jpg" width="180" alt="Страница аниме">
  <img src="docs/preview/player.jpg" width="470" alt="Встроенный плеер">
</p>

<h1 align="center">AnimeJoy Client</h1>

<p align="center">
  Неофициальный Android-клиент каталога AnimeJoy: быстрый нативный интерфейс на Kotlin и Jetpack Compose,<br>
  рейтинги AniList и Kitsu, облако из 50 жанров, встроенный плеер на Media3 и офлайн-загрузки.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.92-FF2D95" alt="Версия 1.92">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&amp;logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/APK-~4.8%20MB-00D4FF" alt="APK ~4.8 МБ">
  <img src="https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin · Jetpack Compose">
  <img src="https://img.shields.io/badge/Player-Media3-FF2D95" alt="Media3">
</p>

<p align="center">
  <a href="https://alexlaletin.github.io/AnimeJoyClient/"><b>Открыть превью с описанием фич →</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AlexLaletin/AnimeJoyClient/releases/latest"><b>Скачать последний APK →</b></a>
</p>

---

## Возможности

- **Каталог**: сетка постеров с бейджами статуса и счётчиком серий, постраничная навигация, свайпы страниц, скелетоны вместо спиннера. Прошлый список показывается сразу из дискового кэша, свежие данные догружаются в фоне.
- **Рейтинги AniList и Kitsu** прямо на карточках: сверка по всем формам названия и номеру сезона, загрузка в фоне — интерфейс не ждёт сеть, двухшаговый режим AniList экономит квоту, ручной рейтинг AniList.
- **Поиск с историей запросов** и раздел **«Жанры и теги»**: облако из 50 жанров, где размер чипа зависит от популярности, живой фильтр и сетка тайтлов с догрузкой.
- **Страница аниме**: рейтинг, возрастной рейтинг, кликабельные жанры, характеристики полями (сезон, страна, число серий, дата, режиссёр, студия) и описание.
- **Просмотр**: 5 источников (Наш плеер, Kodik, AllVideo, VK, Dzen), выбор качества 1080p / 720p и встроенный плеер на Media3 — скорость 0.75–2×, перемотка ±10 с, ускорение ×2 удержанием, жесты яркости/громкости, масштаб, ориентация, PiP, замок управления, автопропуск заставок, продолжение с последнего места.
- **Избранное и прогресс**: сердечко на странице аниме, отметка просмотренных серий, продолжение с нужной серии.
- **Загрузки офлайн**: скачивание серий и сезонов, своя папка загрузок, управление очередью (пауза/продолжение/удаление).
- **Темы оформления**: Светлая, Тёмная (AMOLED), Пурпурный градиент, Custom (цвета акцента, фона, поверхности, градиента и яркость) и Неон.
- **Скорость**: дисковый кэш каталога, описаний и серий; параллельная загрузка блоков; предзагрузка следующего блока и следующей серии; кэш качеств и озвучек Kodik.
- **Автообновление**: проверка и установка новой версии прямо из приложения.

## Скриншоты

| Каталог | Страница аниме | Эпизоды и источники |
|:---:|:---:|:---:|
| <img src="docs/preview/catalog.jpg" width="260"> | <img src="docs/preview/anime.jpg" width="260"> | <img src="docs/preview/episodes.jpg" width="260"> |

| Поиск и история | Жанры и теги | Жанр «экшен» |
|:---:|:---:|:---:|
| <img src="docs/preview/search.jpg" width="260"> | <img src="docs/preview/genres.jpg" width="260"> | <img src="docs/preview/genre-list.jpg" width="260"> |

| Выбор качества | Избранное | Загрузки |
|:---:|:---:|:---:|
| <img src="docs/preview/quality.jpg" width="260"> | <img src="docs/preview/favorites.jpg" width="260"> | <img src="docs/preview/downloads.jpg" width="260"> |

| Темы | Настройки | Настройки плеера |
|:---:|:---:|:---:|
| <img src="docs/preview/theme.jpg" width="260"> | <img src="docs/preview/settings.jpg" width="260"> | <img src="docs/preview/player-settings.jpg" width="260"> |

<p align="center">
  <img src="docs/preview/player.jpg" width="760" alt="Встроенный плеер">
</p>

## Установка

1. Скачайте [последний APK](https://github.com/AlexLaletin/AnimeJoyClient/releases/latest) (версия 1.92, ~4.8 МБ).
2. Разрешите установку из неизвестных источников и установите файл.
3. Требуется Android 8.0 или новее.

## Технологии

| | |
|---|---|
| Язык и UI | Kotlin, Jetpack Compose (Material 3) |
| Видеоплеер | AndroidX Media3 ExoPlayer + собственный оверлей управления |
| Сеть и парсинг | собственный парсер каталога и страниц аниме, HTTP-клиент на корутинах |
| Рейтинги | AniList GraphQL API, Kitsu API |
| Хранение | дисковый кэш каталога/описаний/эпизодов, DataStore/SharedPreferences для настроек |
| Сборка | Gradle, R8 — итоговый APK ~4.8 МБ |

## Ссылки

- **Превью с описанием возможностей**: https://alexlaletin.github.io/AnimeJoyClient/
- **Релизы и APK**: https://github.com/AlexLaletin/AnimeJoyClient/releases
- **Список изменений 1.92**: точная сверка рейтингов AniList/Kitsu (формы названия, номер сезона), двухшаговый режим AniList с экономией квоты (~2.5×), фоновое обновление устаревшего кэша рейтингов
- **1.91**: раздел «Жанры и теги» в поиске — 50 жанров, кэш на 30 минут, предзагрузка
- **1.90**: меньше подгрузок — дисковый кэш каталога, параллельные страницы, скелетоны, кэш описаний/серий/качеств Kodik, предпрогрев следующей серии

---

<p align="center"><sub>Неофициальный клиент. Весь контент предоставляется сторонними источниками.</sub></p>
