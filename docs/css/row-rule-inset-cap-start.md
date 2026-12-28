---
description: Экспериментальное свойство row-rule-inset-cap-start смещает начало сегментов линий строк у начального края контейнера и в местах без пересечения с другими сегментами.
---

# row-rule-inset-cap-start

Экспериментальное свойство **`row-rule-inset-cap-start`** позволяет сместить начало сегментов линий строк у края контейнера.

## Синтаксис

```css
/* Ключевые слова */
row-rule-inset-cap-start: overlap-join;

/* Значения <length-percentage> */
row-rule-inset-cap-start: 0;
row-rule-inset-cap-start: 1em;
row-rule-inset-cap-start: -5px;
row-rule-inset-cap-start: -25%;

/* Общие значения */
row-rule-inset-cap-start: inherit;
row-rule-inset-cap-start: initial;
row-rule-inset-cap-start: revert;
row-rule-inset-cap-start: revert-layer;
row-rule-inset-cap-start: unset;
```

### Значения

`overlap-join`

: Вычисляется как `0`.

`<length-percentage>`

: Размер смещения. Проценты считаются от конца у края: это либо `column-gap`, либо `0`.

## Описание

Свойство смещает начало концов сегментов у начального края контейнера и у концов, где нет пересечения с другими сегментами линий. Значение по умолчанию — `0`, что совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Линии строк рисуются в зазоре строки как один или несколько сегментов между соседними строками сетки, соседними flex-элементами или flex-линиями в зависимости от `flex-direction`, либо соседними рядами в многоколоночной раскладке, когда `column-height` задан как `<length>`.

Длины смещают начало внутренних концов и концов у начального края. Отрицательные длины создают вынос: сегменты у края контейнера выходят за начальный край.

Для внутренних концов проценты считаются от размера `column-gap`. Для концов у начального края контейнера проценты считаются от `0`, поэтому всегда дают `0px`.

Свойства `row-rule-inset-cap-start` и [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md) можно задать сокращением [`row-rule-inset-cap`](row-rule-inset-cap.md). Вместе с [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md) его можно задать сокращением `row-rule-inset-start`. Все концы сегментов можно задать сокращением `rule-inset`.

Свойство влияет на начало сегментов, примыкающих к начальному краю контейнера, и сегментов, чья левая сторона примыкает к внутреннему зазору без других сегментов строк или столбцов. Значения `rule-visibility-items` `between` и `around` могут создать дополнительные внутренние концы этого типа.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset-cap-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset-cap-start"></bndby-browser-compat>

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
    	row-rule-inset-cap-start: 16px;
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

## Ссылки

-   Свойство [`row-rule-inset-cap-start`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset-cap-start) <sup><small>MDN</small></sup>
-   [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md)
-   [`row-rule-inset-junction-start`](row-rule-inset-junction-start.md)
-   [`row-rule-inset-cap`](row-rule-inset-cap.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`rule-inset-cap`](rule-inset-cap.md)
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
