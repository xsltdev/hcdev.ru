---
description: Свойство position-try-order выбирает запасной вариант позиции при первой отрисовке якорно позиционированного элемента по доступному месту в заданном направлении.
---

# position-try-order

Свойство **`position-try-order`** позволяет выбрать запасной вариант из `position-try-fallbacks`, который применяется к якорно позиционированному элементу при первой отрисовке, исходя из того, какой вариант даёт больше места вокруг элемента в заданном направлении.

## Синтаксис

```css
/* Ключевые слова */
position-try-order: normal;
position-try-order: most-height;
position-try-order: most-width;
position-try-order: most-block-size;
position-try-order: most-inline-size;

/* Общие значения */
position-try-order: inherit;
position-try-order: initial;
position-try-order: revert;
position-try-order: revert-layer;
position-try-order: unset;
```

### Значения

`normal`

: Значение по умолчанию. При первой отрисовке запасные варианты position-try не пробуются.

`<try-size>`

: Задаёт критерий выбора запасного варианта при первой отрисовке:

-   `most-height` — применяется вариант, который даёт элементу больше всего вертикального места;
-   `most-width` — применяется вариант, который даёт элементу больше всего горизонтального места;
-   `most-block-size` — применяется вариант, который даёт элементу больше всего места в блочном направлении;
-   `most-inline-size` — применяется вариант, который даёт элементу больше всего места в строчном направлении.

## Описание

В отличие от остальных возможностей position-try, `position-try-order` влияет на то, какой запасной вариант применяется при первом показе элемента, а не при прокрутке. Браузер проверяет доступные `position-try-fallbacks` и применяет вариант, который даёт больше места в указанном направлении, перекрывая исходные стили.

Если ни один запасной вариант не даёт больше ширины или высоты, чем исходная позиция, запасной вариант не применяется, как при `position-try-order: normal`.

Свойства `position-try-order` и `position-try-fallbacks` можно задать сокращением `position-try`.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#position-try-order-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-try-order"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>

    <div class="infobox">
    	<p>Это информационный блок.</p>
    </div>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --my-anchor;
    	margin: 90px auto;
    }

    @position-try --custom-bottom {
    	top: anchor(bottom);
    	bottom: unset;
    	margin-top: 10px;
    }

    .infobox {
    	position: fixed;
    	position-anchor: --my-anchor;
    	bottom: anchor(top);
    	margin-bottom: 10px;
    	justify-self: anchor-center;
    	position-try-fallbacks: --custom-bottom;
    	position-try-order: most-height;
    }
    ```

При `position-try-order: most-height` блок располагается под якорем, потому что запасной вариант `--custom-bottom` даёт больше вертикального места, чем исходная позиция над якорем.

## Ссылки

-   Свойство [`position-try-order`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-try-order) <sup><small>MDN</small></sup>
-   [`position-try`](position-try.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)
