---
description: Функция fit-content() ограничивает заданный размер доступным пространством по формуле min(maximum size, max(minimum size, argument)).
---

# fit-content()

Функция **`fit-content()`** ограничивает заданный размер доступным пространством по формуле `min(maximum size, max(minimum size, argument))`.

Она отличается от ключевого слова `fit-content`, которое не принимает аргумент и задаёт размер блока по содержимому в пределах доступного места. В свойствах размера дорожек сетки, например [`grid-template-columns`](grid-template-columns.md), допустима только функция `fit-content()`.

## Синтаксис

```css
/* Значения <length> */
fit-content(200px);
fit-content(5cm);
fit-content(30vw);
fit-content(100ch);

/* Значение <percentage> */
fit-content(40%);
```

### Значения

`<length>`

: Абсолютная длина.

`<percentage>`

: Процент относительно доступного пространства по данной оси. В свойствах сетки для колонок это размер контейнера по строчной оси, для рядов — по блочной. В остальных случаях процент считается относительно доступного строчного или блочного размера блока в зависимости от режима письма.

## Описание

В свойствах сетки максимальный размер задаётся `max-content`, минимальный — `auto`, как у `minmax(auto, max-content)`, но размер дорожки ограничивается аргументом, если он больше минимума `auto`.

Функцию также можно использовать для размера блока в свойствах [`width`](width.md), [`height`](height.md), [`min-width`](min-width.md), [`min-height`](min-height.md), [`max-width`](max-width.md) и [`max-height`](max-height.md). Тогда минимум и максимум относятся к размеру содержимого.

## Спецификации

-   [CSS Grid Layout Module Level 1](https://drafts.csswg.org/css-grid/#valdef-grid-template-columns-fit-content)
-   [CSS Box Sizing Module Level 3](https://drafts.csswg.org/css-sizing-3/#funcdef-fit-content)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.grid-template-columns.fit-content"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div id="container">
    	<div>Элемент шириной по содержимому.</div>
    	<div>
    		Элемент с большим количеством текста. Содержимое шире максимума,
    		поэтому ширина ограничена 300 пикселями.
    	</div>
    	<div>Гибкий элемент</div>
    </div>
    ```

=== "CSS"

    ```css
    #container {
    	display: grid;
    	grid-template-columns: fit-content(300px) fit-content(300px) 1fr;
    	grid-gap: 5px;
    	box-sizing: border-box;
    	height: 200px;
    	width: 100%;
    	background-color: #8cffa0;
    	padding: 10px;
    }

    #container > div {
    	background-color: #8ca0ff;
    	padding: 5px;
    }
    ```

Первые две колонки растут по содержимому, но не шире `300px`. Третья занимает оставшееся место.

## Ссылки

-   Функция [`fit-content()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/fit-content_function) <sup><small>MDN</small></sup>
-   [`minmax()`](minmax.md)
-   [`grid-template-columns`](grid-template-columns.md)
-   [`grid-template-rows`](grid-template-rows.md)
-   [`width`](width.md)
