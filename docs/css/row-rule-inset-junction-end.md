---
description: Экспериментальное свойство row-rule-inset-junction-end смещает конечный край сегментов линий строк в местах пересечения с другими сегментами.
---

# row-rule-inset-junction-end

Экспериментальное свойство **`row-rule-inset-junction-end`** позволяет сместить конечный край сегментов линий строк, которые являются концами пересечения: концами в местах пересечения зазоров, где сегменты линий встречаются.

## Синтаксис

```css
/* Ключевые слова */
row-rule-inset-junction-end: overlap-join;

/* Значения <length-percentage> */
row-rule-inset-junction-end: 0;
row-rule-inset-junction-end: 1em;
row-rule-inset-junction-end: -5px;
row-rule-inset-junction-end: -25%;

/* Общие значения */
row-rule-inset-junction-end: inherit;
row-rule-inset-junction-end: initial;
row-rule-inset-junction-end: revert;
row-rule-inset-junction-end: revert-layer;
row-rule-inset-junction-end: unset;
```

### Значения

`overlap-join`

: Сегмент пересечения продолжается через линию столбца и вычисляется как половина `column-gap` плюс половина используемой `column-rule-width`.

`<length-percentage>`

: Размер смещения. Проценты считаются от конца пересечения, то есть от значения `column-gap`.

## Описание

Свойство смещает концы пересечения в конце сегментов линий строк. Значение по умолчанию — `0`. Положительные значения уменьшают сегмент, отрицательные значения и ключевое слово `overlap-join` увеличивают его.

Линии строк рисуются в зазоре строки как один или несколько сегментов между соседними строками сетки, соседними flex-элементами или flex-линиями в зависимости от `flex-direction`, либо соседними рядами в многоколоночной раскладке, когда `column-height` задан как `<length>`.

Разбивается ли линия строки на сегменты, задаёт [`row-rule-break`](row-rule-break.md). Внутренние разрывы равны размеру `column-gap`. Конец пересечения возникает в конце каждого сегмента строки, который заканчивается в месте пересечения зазоров с другими сегментами линий.

Свойства `row-rule-inset-junction-end` и [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md) можно задать сокращением [`row-rule-inset-junction`](row-rule-inset-junction.md). Вместе с [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md) его можно задать сокращением `row-rule-inset-end`. Свойства `row-rule-inset-junction` и `column-rule-inset-junction` можно задать сокращением [`rule-inset-junction`](rule-inset-junction.md). Все концы сегментов можно задать сокращением `rule-inset`.

Длины смещают сегменты на указанное значение. Проценты считаются от размера `column-gap`. Отрицательные значения создают вынос. Значение `-50%` продолжает конец сегмента на половину соседнего зазора столбца независимо от ширины зазора.

Значение `overlap-join` продолжает конец внутренних сегментов так, чтобы они совпадали с дальним краем пересекаемой линии столбца: половина `column-gap` плюс половина ширины линии столбца.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset-junction-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset-junction-end"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <article>
    	<section>
    		<h2>flex-direction: row</h2>
    		<div class="flexbox">
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    		</div>
    	</section>
    	<section>
    		<h2>flex-direction: column</h2>
    		<div class="flexbox column">
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    			<div></div>
    		</div>
    	</section>
    </article>
    ```

=== "CSS"

    ```css
    .flexbox {
    	display: flex;
    	flex-wrap: balance;
    	flex-line-count: 3;
    	gap: 20px;
    	rule: 5px solid lightblue;
    	row-rule-color: blue;
    	row-rule-inset-junction-end: 16px;
    }

    .column {
    	flex-direction: column;
    }

    .flexbox > div {
    	border: 1px solid green;
    	background-color: lime;
    	flex: 1 1 auto;
    	height: 30px;
    }
    ```

Свойство влияет только на линии строк, разбитые на несколько сегментов. Если линия строки — один сегмент на всю ширину контейнера, у неё два конца у края и нет концов пересечения.

## Ссылки

-   Свойство [`row-rule-inset-junction-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset-junction-end) <sup><small>MDN</small></sup>
-   [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md)
-   [`row-rule-inset-junction`](row-rule-inset-junction.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
