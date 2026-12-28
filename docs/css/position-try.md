---
description: Сокращённое свойство position-try задаёт порядок и список запасных позиций для якорно позиционированного элемента.
---

# position-try

Сокращённое свойство **`position-try`** соответствует свойствам `position-try-order` и `position-try-fallbacks`.

Свойство является сокращением для:

-   [`position-try-order`](position-try-order.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)

## Синтаксис

```css
/* Только position-try-fallbacks */
position-try: normal flip-block;
position-try: top;
position-try: --custom-try-option;
position-try: flip-block flip-inline;
position-try: top, right, bottom;
position-try: --custom-try-option1, --custom-try-option2;
position-try:
	normal flip-block,
	right,
	--custom-try-option;

/* position-try-order и position-try-fallbacks */
position-try: normal none;
position-try:
	most-width --custom-try-option1,
	--custom-try-option2;
position-try:
	most-height flip-block,
	right,
	--custom-try-option;

/* Общие значения */
position-try: inherit;
position-try: initial;
position-try: revert;
position-try: revert-layer;
position-try: unset;
```

### Значения

`position-try-order`

: Ключевое слово, задающее порядок приоритета запасных вариантов position-try. Если опущено, используется `normal`.

`position-try-fallbacks`

: Ключевое слово `none` или список через запятую из значений `<position-area>`, вариантов `<try-tactic>` и пользовательских позиций.

## Описание

Сокращение `position-try` задаёт `position-try-order` и `position-try-fallbacks` в одной декларации, именно в этом порядке. Если компонент `position-try-order` опущен, используется `normal`.

`position-try-fallbacks` — список запасных позиций для якорно позиционированных элементов. Когда элемент иначе вышел бы за пределы содержащего блока, изменённого свойствами inset, браузер пробует эти позиции в указанном порядке, пока не найдёт вариант, при котором элемент не переполняет контейнер или область просмотра.

`position-try-order` выбирает, какой запасной вариант применить при первой отрисовке, исходя из того, какой вариант даёт больше места вокруг элемента в заданном направлении. Если свойство опущено, используется начальное значение `normal`: запасные варианты пробуются в порядке записи.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#position-try-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-try"></bndby-browser-compat>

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
    	position: absolute;
    	top: 100px;
    	left: 45%;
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
    	position-try: most-height --custom-bottom;
    }
    ```

Элемент появляется под якорем, хотя изначально расположен над ним: под якорем больше вертикального места, и порядок `most-height` применяет запасной вариант `--custom-bottom`.

## Ссылки

-   Свойство [`position-try`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-try) <sup><small>MDN</small></sup>
-   [`position-area`](position-area.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)
-   [`position-try-order`](position-try-order.md)
