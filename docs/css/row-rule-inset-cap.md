---
description: Экспериментальное сокращённое свойство row-rule-inset-cap смещает концы сегментов линий строк у левого и правого краёв контейнера и в местах без пересечения с другими сегментами.
---

# row-rule-inset-cap

Экспериментальное сокращённое свойство **`row-rule-inset-cap`** позволяет сместить концы сегментов линий строк у левого и правого краёв контейнера, а также концы, которые не пересекаются с другими сегментами столбцов или строк.

Свойство является сокращением для:

-   [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md)
-   [`row-rule-inset-cap-start`](row-rule-inset-cap-start.md)

## Синтаксис

```css
/* Ключевые слова */
row-rule-inset-cap: overlap-join;

/* Значения <length-percentage> */
row-rule-inset-cap: 0;
row-rule-inset-cap: 1em;
row-rule-inset-cap: -5px;
row-rule-inset-cap: -25%;

/* Два значения */
row-rule-inset-cap: overlap-join 1em;
row-rule-inset-cap: -5px -25%;

/* Общие значения */
row-rule-inset-cap: inherit;
row-rule-inset-cap: initial;
row-rule-inset-cap: revert;
row-rule-inset-cap: revert-layer;
row-rule-inset-cap: unset;
```

### Значения

`overlap-join`

: Вычисляется как `0`.

`<length-percentage>`

: Размер смещения. Проценты считаются от ширины пересекаемого зазора: для концов в местах пересечения это ширина `column-gap`, для концов у края контейнера — `0`.

## Описание

Сокращение задаёт `row-rule-inset-cap-start` и `row-rule-inset-cap-end`. Если указано одно значение, оба свойства получают это значение. Если указаны два значения, `-start` получает первое, а `-end` — второе. Значение по умолчанию — `0`, что для концов у края совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Линии строк рисуются в зазоре строки как один или несколько сегментов между соседними строками сетки, соседними flex-элементами или flex-линиями в зависимости от `flex-direction`, либо соседними рядами в многоколоночной раскладке, когда `column-height` задан как `<length>`.

Разбивается ли линия строки на сегменты, задаёт [`row-rule-break`](row-rule-break.md). Внутренние разрывы обычно равны размеру `column-gap`.

Длины смещают сегменты на указанное значение. Отрицательные длины создают вынос: сегменты у левого и правого краёв контейнера выходят за край контейнера.

Для внутренних сегментов проценты считаются от размера `column-gap`. Значение `-50%` продолжает сегмент до середины зазора, `-100%` — через весь зазор. Для сегментов у края контейнера проценты считаются от `0`, поэтому на эти концы проценты не влияют.

Свойства `row-rule-inset-cap` и [`row-rule-inset-junction`](row-rule-inset-junction.md) можно задать сокращением [`row-rule-inset`](row-rule-inset.md). Свойства `row-rule-inset-cap` и `column-rule-inset-cap` можно задать сокращением [`rule-inset-cap`](rule-inset-cap.md). Все концы сегментов можно задать сокращением `rule-inset`.

Конец сегмента у края — любой конец, который не является концом пересечения. Сюда входят концы у краёв содержимого контейнера и концы в месте пересечения зазоров, где нет других сегментов столбцов или строк.

Свойства `rule-visibility-items` влияют на то, какие внутренние концы считаются концами у края: значения `between` и `around` могут создать дополнительные внутренние концы этого типа.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-inset-cap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-inset-cap"></bndby-browser-compat>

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
    	row-rule-inset-cap: 16px;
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

Сегменты строк меняют длину только у концов, которые не пересекаются с другими сегментами строк или столбцов.

## Ссылки

-   Свойство [`row-rule-inset-cap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-inset-cap) <sup><small>MDN</small></sup>
-   [`row-rule-inset-cap-end`](row-rule-inset-cap-end.md)
-   [`row-rule-inset-cap-start`](row-rule-inset-cap-start.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`rule-inset-cap`](rule-inset-cap.md)
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
