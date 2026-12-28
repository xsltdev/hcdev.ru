---
description: Свойство line-height-step задаёт шаг высоты строчных боксов: высота округляется вверх до ближайшего кратного этому шагу.
---

# line-height-step

Свойство **`line-height-step`** задаёт шаг высоты строчных боксов. Если свойство задано, высота строчного бокса округляется вверх до ближайшего кратного этому шагу. Свойство экспериментальное.

## Синтаксис

```css
/* Значения в пунктах */
line-height-step: 18pt;

/* Общие значения */
line-height-step: inherit;
line-height-step: initial;
line-height-step: revert;
line-height-step: revert-layer;
line-height-step: unset;
```

### Значения

`<length>`

: Заданная длина используется при вычислении шага высоты строчного бокса.

## Спецификации

-   [CSS Rhythmic Sizing](https://drafts.csswg.org/css-rhythm/)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.line-height-step"></bndby-browser-compat>

По данным MDN, свойство пока не поддерживается браузерами.

## Пример

=== "HTML"

    ```html
    <h1>Заголовок на сетке строк</h1>
    <p>
    	Высота строчного бокса в каждом абзаце округляется вверх до шага.
    	Строка заголовка не помещается в один шаг и занимает два, но остаётся
    	по центру этих двух шагов.
    </p>
    ```

=== "CSS"

    ```css
    :root {
    	font-size: 12pt;
    	--my-grid: 18pt;
    	line-height-step: var(--my-grid);
    }
    h1 {
    	font-size: 20pt;
    	margin-top: calc(2 * var(--my-grid));
    }
    ```

## Ссылки

-   Свойство [`line-height-step`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/line-height-step) <sup><small>MDN</small></sup>
-   [`font`](font.md)
-   [`font-size`](font-size.md)
-   [`line-height`](line-height.md)
