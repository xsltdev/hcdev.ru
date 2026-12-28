---
description: Свойство position-area располагает якорно позиционированный элемент относительно краёв связанного якоря на клетках неявной сетки 3×3.
---

# position-area

Свойство **`position-area`** позволяет расположить якорно позиционированный элемент относительно краёв связанного якоря, поместив его на одну или несколько клеток неявной сетки 3×3, где якорь занимает центральную клетку.

`position-area` даёт удобную альтернативу привязке и позиционированию через свойства inset и функцию `anchor()`. Если у элемента нет якорного элемента по умолчанию или он не является абсолютно позиционированным, свойство не действует.

!!!note "Примечание"

	Изначально это свойство называлось и поддерживалось в браузерах Chromium как `inset-area` с теми же значениями. Оба имени некоторое время поддерживаются для обратной совместимости.

## Синтаксис

```css
/* Значение по умолчанию */
position-area: none;

/* Два ключевых слова <position-area> для одной клетки */
position-area: top left;
position-area: start end;
position-area: block-start center;
position-area: inline-start block-end;
position-area: x-start y-end;
position-area: center self-y-end;

/* Два ключевых слова <position-area>, охватывающие две клетки */
position-area: top span-left;
position-area: center span-start;
position-area: inline-start span-block-end;
position-area: y-start span-x-end;

/* Два ключевых слова <position-area>, охватывающие три клетки */
position-area: top span-all;
position-area: block-end span-all;
position-area: self-x-start span-all;

/* Одно ключевое слово <position-area> с подразумеваемым вторым */
position-area: top; /* равно top span-all */
position-area: inline-start; /* равно inline-start span-all */
position-area: center; /* равно center center */
position-area: span-all; /* равно span-all span-all */
position-area: end; /* равно end end */

/* Общие значения */
position-area: inherit;
position-area: initial;
position-area: revert;
position-area: revert-layer;
position-area: unset;
```

### Значения

Значение свойства — два ключевых слова `<position-area>` или ключевое слово `none`. Если указано только одно ключевое слово `<position-area>`, второе подразумевается.

`<position-area>`

: Задаёт область сетки position-area, в которую помещается позиционированный элемент.

`none`

: Область позиционирования не задана.

## Описание

Свойство `position-area` — альтернатива функции `anchor()` для позиционирования относительно якорей. Сетка position-area состоит из трёх строк и трёх столбцов, якорь занимает центральную клетку.

-   Три строки задаются физическими значениями `top`, `center` и `bottom`, логическими `block-start`, `center` и `block-end` или координатными `y-start`, `center` и `y-end`.
-   Три столбца задаются физическими значениями `left`, `center` и `right`, логическими `inline-start`, `center` и `inline-end` или координатными `x-start`, `center` и `x-end`.

Размеры центральной клетки определяются содержащим блоком якоря, а внешний край сетки — содержащим блоком позиционированного элемента. Содержащий блок позиционированного элемента устанавливается равным выбранной области сетки.

Например, `top left` (логический эквивалент `start start`) помещает элемент в верхнюю левую клетку. Значение `top span-left` помещает элемент в центр верхней строки и растягивает его на центральную и левую клетки этой строки. Значение `bottom span-all` помещает элемент в центр нижней строки и растягивает его на все три клетки.

Когда задано значение `<position-area>`, поведение по умолчанию некоторых свойств меняется. Значение `normal` у свойств самовыравнивания (`align-items`, `align-self`, `justify-items`, `justify-self`) ведёт себя как `start`, `end` или `anchor-center`: если область занимает центр оси, выравнивание по умолчанию — `anchor-center`, иначе оно противоположно указанной области. Свойства inset задают смещения от position-area, а значения inset, равные `auto`, ведут себя как `0`.

При позиционировании popover через `position-area` используемое значение `auto` у свойств inset и `margin` становится `0`, если `position-area` не равно `none`. Поэтому стили popover по умолчанию не конфликтуют с позицией, заданной через `position-area`. Для функции `anchor()` это не так.

## Спецификации

-   [CSS Anchor Positioning](https://drafts.csswg.org/css-anchor-position/#position-area)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-area"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>

    <p class="positionedElement">Этот текст можно править.</p>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --infobox;
    	background: palegoldenrod;
    	font-size: 3em;
    	width: fit-content;
    	border: 1px solid goldenrod;
    	margin: 100px auto;
    }

    p {
    	position: absolute;
    	position-anchor: --infobox;
    	position-area: top center;
    	margin: 0;
    	background-color: darkkhaki;
    	border: 1px solid darkolivegreen;
    }
    ```

## Ссылки

-   Свойство [`position-area`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-area) <sup><small>MDN</small></sup>
-   [`position-anchor`](position-anchor.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)
-   [`position`](position.md)
