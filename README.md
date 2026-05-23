# Pustota

Минималистичная тема для Hugo. Фиксированный отступ слева, чистая типографика, тёмная тема, без лишнего.

**[Демо →](https://pustota-theme-a5045e.gitlab.io/)**

## Возможности

- Боковой отступ 315px на широких экранах — текст начинается не с края
- Тёмная тема через `prefers-color-scheme: dark`
- Аватар слева от названия блога
- Кастомная пагинация — только стрелки и номера
- Превью постов на страницах тегов с автоматическим summary
- OG-теги и Twitter Card из коробки
- Canonical и Sitemap
- Адаптивный дизайн: 315px → 9% → 4% в зависимости от ширины экрана
- Навигация между постами без подчёркиваний

## Установка

### 1. Скопировать тему в проект

```bash
cp -r pustota-theme /your-hugo-site/themes/pustota
```

Или через git submodule:

```bash
git submodule add https://gitlab.com/your-repo/pustota-theme.git themes/pustota
```

### 2. Настроить hugo.toml

```toml
baseURL = "https://your-site.com/"
title = "Название блога"
theme = "pustota"
enableRobotsTXT = true

[pagination]
  pagerSize = 10

[params]
  author = "Имя Автора"
  description = "Описание блога"

[taxonomies]
  tag = "tags"

[markup]
  [markup.goldmark]
    [markup.goldmark.renderer]
      unsafe = true
```

### 3. Добавить аватар

Положить файл изображения в:

```
static/pictures/userpic/userpic-square@2x.jpg
```

Формат: квадратный JPG или PNG. Отображается как круг 48px.

### 4. Настроить навигацию в шапке

Открыть `themes/pustota/layouts/_default/baseof.html`, найти блок `<nav class="site-nav">` и заменить ссылки на свои:

```html
<nav class="site-nav">
  <a href="{{ "/tags/your-tag/" | relURL }}">Название раздела</a>
</nav>
```

---

## Структура постов

```markdown
---
title: "Заголовок поста"
date: 2024-05-23T10:00:00Z
slug: "url-slug"
tags:
  - "название тега"
draft: false
---

Текст поста.
```

| Поле | Назначение |
|---|---|
| `title` | Заголовок, отображается на сайте |
| `date` | Дата публикации, влияет на сортировку |
| `slug` | URL поста |
| `tags` | Теги, генерируют страницы `/tags/тег/` |
| `draft: true` | Скрывает пост с сайта |

---

## CSS-переменные

Все токены в начале `static/css/style.css`:

```css
:root {
  --noteTitleFontSize: 36px;   /* заголовки постов */
  --noteTextFontSize: 20px;    /* текст поста */
  --smallFontSize: 12px;       /* теги, дата */
  --marginLeft: 315px;         /* отступ слева */
  --marginRight: 9%;           /* отступ справа */
  --avatarSize: 48px;          /* размер аватара */
  --avatarGap: 16px;           /* отступ между аватаром и названием */
  --linkColor: #0060a0;
  --hoverColor: #b03000;
}
```

Тёмная тема переопределяет цвета в блоке `@media (prefers-color-scheme: dark)`.

---

## Форматирование в постах

```markdown
## Раздел        — h2, 26px, обычное начертание
### Подраздел    — h3, жирный

**жирный**
*курсив*

> Цитата

- список

***               — горизонтальный разделитель
```

---

## Деплой на GitLab Pages

`.gitlab-ci.yml` в корне проекта:

```yaml
image: hugomods/hugo:exts

variables:
  HUGO_ENV: production

pages:
  script:
    - hugo --minify
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

---

## Лицензия

MIT
