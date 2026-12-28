---
description: Свойство overflow-clip-margin задаёт, насколько далеко за границы элемента с overflow: clip может рисоваться содержимое до обрезки.
---

# overflow-clip-margin

Свойство **`overflow-clip-margin`** определяет, насколько далеко за свои границы может рисоваться элемент с `overflow: clip`, прежде чем содержимое будет обрезано. Граница, которую задаёт это свойство, называется краем обрезки переполнения блока.

## Синтаксис

```css
/* Значения <length> */
overflow-clip-margin: 20px;
overflow-clip-margin: 1em;

/* <visual-box> | <length> */
overflow-clip-margin: content-box 5px;

/* Общие значения */
overflow-clip-margin: inherit;
overflow-clip-margin: initial;
overflow-clip-margin: revert;
overflow-clip-margin: revert-layer;
overflow-clip-margin: unset;
```

### Значения

`<visual-box>`

: Край блока, от которого отсчитывается край обрезки переполнения. По умолчанию `padding-box`. Допустимы `content-box`, `padding-box` и `border-box`.

`<length>`

: Неотрицательная длина, на которую край обрезки отодвигается наружу от выбранного края блока.

!!!note "Примечание"

	Если у элемента нет `overflow: clip`, это свойство игнорируется.

## Спецификации

-   [CSS Overflow Module Level 3](https://drafts.csswg.org/css-overflow/#overflow-clip-margin)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.overflow-clip-margin"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box">
    	Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
    	tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
    	quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
    	consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
    	cillum dolore eu fugiat nulla pariatur.
    </div>
    ```

=== "CSS"

    ```css
    .box {
    	border: 3px solid black;
    	width: 250px;
    	height: 100px;
    	overflow: clip;
    	overflow-clip-margin: 20px;
    }
    ```

## Ссылки

-   Свойство [`overflow-clip-margin`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-clip-margin) <sup><small>MDN</small></sup>
-   [`overflow`](overflow.md)
-   [`overflow-x`](overflow-x.md)
-   [`overflow-y`](overflow-y.md)
-   [`text-overflow`](text-overflow.md)
-   [`white-space`](white-space.md)
-   [`clip`](clip.md)
-   [`display`](display.md)
