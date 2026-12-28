---
description: Свойство baseline-source выбирает, какую базовую линию использовать, если у строчного блока их несколько.
---

# baseline-source

Свойство **`baseline-source`** задаёт, какую базовую линию использовать, когда у строчных блоков несколько возможных базовых линий, например у многострочных inline-block или строчных flex-контейнеров. Можно выбрать первую базовую линию, последнюю или позволить браузеру решить автоматически в зависимости от типа блока.

## Синтаксис

```css
/* Ключевые слова */
baseline-source: auto;
baseline-source: first;
baseline-source: last;

/* Общие значения */
baseline-source: inherit;
baseline-source: initial;
baseline-source: revert;
baseline-source: revert-layer;
baseline-source: unset;
```

### Значения

`auto`

: Для `inline-block` используется выравнивание по последней базовой линии, для остальных блоков — по первой.

`first`

: Выравнивание по первой базовой линии.

`last`

: Выравнивание по последней базовой линии.

## Спецификации

-   [CSS Inline Layout Module Level 3](https://drafts.csswg.org/css-inline/#baseline-source)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.baseline-source"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <span>Базовая линия ___</span>

    <span class="box first">
    	<span>First</span>
    	<span>A</span>
    	<span>B</span>
    	<span>C</span>
    </span>

    <span class="box auto">
    	<span>Auto</span>
    	<span>A</span>
    	<span>B</span>
    	<span>C</span>
    </span>

    <span class="box last">
    	<span>A</span>
    	<span>B</span>
    	<span>C</span>
    	<span>Last</span>
    </span>
    ```

=== "CSS"

    ```css
    .box {
    	display: inline-flex;
    	flex-direction: column;
    	border: 2px solid #888888;
    	width: 50px;
    }

    span {
    	padding: 0.4rem;
    }

    .first {
    	baseline-source: first;
    }

    .auto {
    	baseline-source: auto;
    }

    .last {
    	baseline-source: last;
    }
    ```

Блок `.first` выравнивается по первой базовой линии, `.auto` для строчного flex-контейнера тоже использует первую, а `.last` — последнюю.

## Ссылки

-   Свойство [`baseline-source`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/baseline-source) <sup><small>MDN</small></sup>
-   [`vertical-align`](vertical-align.md)
-   [`alignment-baseline`](alignment-baseline.md)
