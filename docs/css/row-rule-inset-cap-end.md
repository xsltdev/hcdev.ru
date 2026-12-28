---
description: Экспериментальное свойство row-rule-inset-cap-end смещает конец сегментов линий строк у конечного края контейнера и в местах без пересечения с другими сегментами.
---

# row-rule-inset-cap-end

Экспериментальное свойство **`row-rule-inset-cap-end`** позволяет сместить конец сегментов линий строк у края контейнера.

## Синтаксис

```css
/* Ключевые слова */
row-rule-inset-cap-end: overlap-join;

/* Значения <length-percentage> */
row-rule-inset-cap-end: 0;
row-rule-inset-cap-end: 1rem;
row-rule-inset-cap-end: -15px;
row-rule-inset-cap-end: -50%;

/* Общие значения */
row-rule-inset-cap-end: inherit;
row-rule-inset-cap-end: initial;
row-rule-inset-cap-end: revert;
row-rule-inset-cap-end: revert-layer;
row-rule-inset-cap-end: unset;
```

### Значения

`overlap-join`

: Вычисляется как `0`.

`<length-percentage>`

: Размер смещения. Проценты считаются от конца у края: это либо ширина `column-gap`, либо `0`.

## Описание

Свойство смещает конечный край концов сегментов у конечного края контейнера и у концов, где нет пересечения с другими сегментами линий. Значение по умолчанию — `0`, что совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Линии строк рисуются в зазоре строки как один или несколько сегментов между соседними строками сетки, соседними flex-элементами или flex-линиями в зависимости от `flex-direction`, либо соседними рядами в многоколоночной раскладке, если `column-height` задан как `<length>`.

Разбивается ли линия строки на сегменты, задаёт [`row-rule-break`](row-rule-break.md). Внутренние разрывы равны размеру `column-gap`.

Длины смещают внутренние концы и концы у конечного края. Отрицательные длины создают вынос: сегменты у края контейнера выходят за конечный край.

Для внутренних концов проценты считаются от размера `column-gap`. Для концов у конечного края проценты считаются от `0`, поэтому проценты никогда не смещают концы у конечного края контейнера.

Свойства `row-rule-inset-cap-end` и [`row-rule-inset-cap-start`](row-rule-inset-cap-start.md) можно задать сокращением [`row-rule-inset-cap`](row-rule-inset-cap.md). Вместе с [`row-rule-inset-junction-end`](row-rule-inset-junction-end.md) его можно задать сокращением `row-rule-inset-end`. Все концы сегментов можно задать сокращением `rule-inset`.

В зависимости от режима письма свойство может смещать правый или левый край сегментов у внутренних зазоров без других сегментов либо у конечного края контейнера. Свойства `rule-visibility-items` влияют на то, какие сегменты считаются конечными концами у края.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset-cap-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset-cap-end"></bndby-browser-compat>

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
    	row-rule-inset-cap-end: 16px;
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

-   Свойство [`row-rule-inset-cap-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset-cap-end) <sup><small>MDN</small></sup>
-   [`row-rule-inset`](row-rule-inset.md)
-   [`row-rule-inset-cap`](row-rule-inset-cap.md)
-   [`row-rule-inset-cap-start`](row-rule-inset-cap-start.md)
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
