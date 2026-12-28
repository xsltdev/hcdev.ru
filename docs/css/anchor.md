---
description: Функция anchor() возвращает длину относительно сторон связанного якорного элемента и используется в свойствах inset.
---

# anchor()

Функция **`anchor()`** используется в значениях свойств inset у элемента с якорным позиционированием и возвращает длину относительно положения сторон связанного якоря.

## Синтаксис

```css
/* Сторона или процент */
top: anchor(bottom);
top: anchor(50%);
top: calc(anchor(bottom) + 10px);
inset-block-end: anchor(start);

/* Сторона именованного якоря */
top: anchor(--my-anchor bottom);
inset-block-end: anchor(--my-anchor start);

/* Сторона именованного якоря с запасным значением */
top: anchor(--my-anchor bottom, 50%);
inset-block-end: anchor(--my-anchor start, 200px);
left: calc(anchor(--my-anchor right, 0%) + 10px);
```

### Значения

Синтаксис: `anchor(<anchor-name> <anchor-side>, <length-percentage>)`.

`<anchor-name>`

: Значение свойства `anchor-name` якоря, относительно которого позиционируется сторона элемента. Это `<dashed-ident>`. Если опущено, используется **якорь по умолчанию**: из свойства `position-anchor` или из HTML-атрибута `anchor`.

`<anchor-side>`

: Сторона якоря или относительное расстояние от стороны `start`. Допустимые значения: `top`, `right`, `bottom`, `left`, `inside`, `outside`, `start`, `end`, `self-start`, `self-end`, `center` и процент.

`length-percentage`

: Запасное значение, если функция `anchor()` иначе была бы недопустима.

### Возвращаемое значение

Значение `length`.

## Описание

Функция допустима только в свойствах inset у элементов с `position: absolute` или `fixed`. Она возвращает расстояние от края содержащего блока, соответствующего свойству inset, до стороны якоря, заданной `<anchor-side>`. Результат можно использовать внутри `calc()`, `clamp()` и других функций, принимающих длину.

Если якоря с указанным именем нет или у элемента нет связанного якоря, используется запасное значение. Если запасного значения нет, свойство inset ведёт себя как `auto`.

!!!note "Примечание"

	Указание `<anchor-name>` внутри `anchor()` не связывает элемент с якорем, а только позиционирует его относительно этого якоря. Связь по-прежнему задают свойство `position-anchor` или HTML-атрибут `anchor`.

Свойства, которые принимают `anchor()`: `top`, `left`, `bottom`, `right`, `inset`, `inset-block-start`, `inset-block-end`, `inset-block`, `inset-inline-start`, `inset-inline-end`, `inset-inline`.

Физические стороны должны совпадать с осью свойства inset: `top: anchor(bottom)` допустимо, `top: anchor(left)` — нет. Логические стороны `start`, `end`, `self-start` и `self-end` можно использовать и с физическими, и с логическими свойствами. Значения `center` и процент допустимы во всех свойствах inset.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#anchor-pos)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.anchor"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>
    <p class="positionedElement">Позиционированный элемент.</p>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --infobox;
    	background: palegoldenrod;
    	font-size: 3em;
    	width: fit-content;
    	border: 1px solid goldenrod;
    }

    .positionedElement {
    	position: absolute;
    	position-anchor: --infobox;
    	margin: 0;
    	top: anchor(top);
    	left: calc(anchor(right) + 10px);
    	bottom: anchor(bottom);
    	background-color: olive;
    	border: 1px solid darkolivegreen;
    }
    ```

Верх и низ позиционированного элемента совпадают с якорем, а левый край смещён на `10px` вправо от правого края якоря.

## Ссылки

-   Функция [`anchor()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/anchor) <sup><small>MDN</small></sup>
-   [`anchor-size()`](anchor-size.md)
-   [`anchor-name`](anchor-name.md)
-   [`position-anchor`](position-anchor.md)
-   [`calc()`](calc.md)
-   [`clamp()`](clamp.md)
-   [`position-area`](position-area.md)
