---
description: Тег fencedframe встраивает другую HTML-страницу во вложенный контекст просмотра с дополнительными ограничениями приватности
status: deprecated
---

# &lt;fencedframe&gt;

Тег **`<fencedframe>`** представляет вложенный контекст просмотра и встраивает другую HTML-страницу в текущую. По форме и назначению он похож на [`<iframe>`](iframe.md), но сильнее ограничивает обмен данными между встроенной страницей и сайтом-родителем.

Основные отличия:

-   связь между содержимым `<fencedframe>` и страницей-родителем ограничена;
-   фрейм может обращаться к межсайтовым данным только в узком наборе контролируемых сценариев;
-   обычный скрипт не может читать или менять адрес встроенной страницы: содержимое задаётся через специальные API;
-   страница-родитель не имеет доступа к DOM фрейма, а фрейм — к DOM родителя.

!!! error "Не используйте этот элемент"

    MDN относит `<fencedframe>` к устаревшим элементам. Браузеры сворачивают поддержку Privacy Sandbox, для которой элемент создавался. Для обычного встраивания страниц используйте [`<iframe>`](iframe.md).

## Поддержка браузерами

Элемент устарел. В Firefox и Safari его нет; в Chrome поддержка сворачивается. Актуальная таблица: [MDN Browser compatibility](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe#browser_compatibility).

## Синтаксис

```html
<fencedframe title="Описание содержимого"></fencedframe>
```

Закрывающий тег обязателен.

## Атрибуты

`allow`

: Задаёт политику разрешений для фрейма. Обычные возможности вроде камеры и геолокации внутри `<fencedframe>` недоступны.

`width`

: Ширина в CSS-пикселях. По умолчанию `300`.

`height`

: Высота в CSS-пикселях. По умолчанию `150`.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md). Для доступности задайте атрибут `title` с кратким описанием встроенного содержимого.

## Спецификации

-   [Fenced Frame](https://wicg.github.io/fenced-frame/#the-fencedframe-element)

## Описание и примеры

Адрес страницы нельзя задать атрибутом `src`. Использующий API, например Protected Audience или Shared Storage, создаёт объект `FencedFrameConfig`, который затем записывают в свойство `config`:

```html
<fencedframe
    title="Рекламный блок"
></fencedframe>
```

```js
const frameConfig = await navigator.runAdAuction({
    // конфигурация аукциона
    resolveToConfig: true,
});

const frame = document.querySelector('fencedframe');
frame.config = frameConfig;
```

Чтобы получить `FencedFrameConfig`, в `runAdAuction()` нужно передать `resolveToConfig: true`. Иначе промис вернёт URN, который можно использовать только в [`<iframe>`](iframe.md).

Фокус может перейти через границу фрейма по действию пользователя, например по щелчку или клавише Tab. Программный вызов `focus()` через эту границу запрещён.

## См. также

-   [`<iframe>`](iframe.md)
-   [Fenced Frame API](https://developer.mozilla.org/en-US/docs/Web/API/Fenced_frame_API) <sup><small>MDN</small></sup>

## Ссылки

-   Тег [`<fencedframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/fencedframe) <sup><small>MDN</small></sup>
