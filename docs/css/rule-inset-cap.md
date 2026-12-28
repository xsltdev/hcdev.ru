---
description: Экспериментальное сокращённое свойство rule-inset-cap смещает концы сегментов линий столбцов и строк у краёв контейнера на одно и то же значение.
---

# rule-inset-cap

Экспериментальное сокращённое свойство **`rule-inset-cap`** позволяет сместить концы сегментов линий столбцов и строк у краёв контейнера на одно и то же значение.

Свойство является сокращением для:

-   `column-rule-inset-cap`
-   [`row-rule-inset-cap`](row-rule-inset-cap.md)

## Синтаксис

```css
/* Ключевые слова */
rule-inset-cap: overlap-join;

/* Значение <length-percentage> */
rule-inset-cap: 0;
rule-inset-cap: 1em;
rule-inset-cap: -5px;
rule-inset-cap: -25%;

/* Два значения */
rule-inset-cap: 0 20px;
rule-inset-cap: 1em -5px;
rule-inset-cap: overlap-join -25%;

/* Общие значения */
rule-inset-cap: inherit;
rule-inset-cap: initial;
rule-inset-cap: revert;
rule-inset-cap: revert-layer;
rule-inset-cap: unset;
```

### Значения

`overlap-join`

: Вычисляется как `0`.

`<length-percentage>`

: Размер смещения. Для концов у края контейнера проценты вычисляются как `0`. Для внутренних зазоров проценты считаются от высоты соседнего `row-gap` для концов сегментов столбцов или от ширины соседнего `column-gap` для концов сегментов строк.

## Описание

Сокращение задаёт [`row-rule-inset-cap`](row-rule-inset-cap.md) и `column-rule-inset-cap` одним и тем же значением.

Если указано одно значение, начальные и конечные концы у края получают это значение. Если указаны два значения, начальные концы линий строк и столбцов получают первое значение, а конечные — второе.

Значение по умолчанию — `0`, что для концов у края совпадает с `overlap-join`. Положительные значения уменьшают сегмент, отрицательные увеличивают его.

Свойства `rule-inset-cap` и [`rule-inset-junction`](rule-inset-junction.md) можно задать сокращением `rule-inset`.

!!!note "Примечание"

	Во втором примере MDN ползунки подписаны как `row-rule-inset-cap` и `column-rule-inset-cap`, а JavaScript записывает эти два значения в `rule-inset-cap`. По разделу значений два значения `rule-inset-cap` задают начало и конец, а не строку и столбец.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-inset-cap)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-inset-cap"></bndby-browser-compat>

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
    	column-rule-color: blue;
    	rule-inset-cap: 16px;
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

-   Свойство [`rule-inset-cap`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-inset-cap) <sup><small>MDN</small></sup>
-   [`row-rule-inset-cap`](row-rule-inset-cap.md)
-   [`row-rule-inset`](row-rule-inset.md)
-   [`rule-inset-junction`](rule-inset-junction.md)
-   [`rule-break`](rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
