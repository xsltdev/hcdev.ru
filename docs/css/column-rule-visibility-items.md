---
description: Свойство column-rule-visibility-items определяет, рисуется ли сегмент линии колонки в промежутках рядом с пустыми областями.
---

# column-rule-visibility-items

Свойство **`column-rule-visibility-items`** определяет, рисуется ли сегмент линии колонки в промежутках рядом с пустыми областями. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
column-rule-visibility-items: all;
column-rule-visibility-items: around;
column-rule-visibility-items: between;
column-rule-visibility-items: normal;

/* Общие значения */
column-rule-visibility-items: inherit;
column-rule-visibility-items: initial;
column-rule-visibility-items: revert;
column-rule-visibility-items: revert-layer;
column-rule-visibility-items: unset;
```

### Значения

`all`

: Линия колонки рисуется во всех сегментах промежутка независимо от того, содержат ли соседние области элемент.

`around`

: Линия колонки рисуется в сегменте промежутка, если хотя бы одна из двух соседних областей занята элементом.

`between`

: Линия колонки рисуется в сегменте промежутка, только если обе соседние области заняты элементами.

`normal`

: В grid-контейнерах ведёт себя как `all`. В многоколоночной раскладке ведёт себя как `between`. Это значение по умолчанию.

## Описание

Свойство действует в многорядных и grid-контейнерах с более чем одной колонкой. Вместе с `row-rule-visibility-items` его можно задать сокращением `rule-visibility-items`.

## Спецификации

-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-column-rule-visibility-items)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.column-rule-visibility-items"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li>Simone Biles + Jonathan Owens</li>
    	<li>Serena Williams + Venus Williams</li>
    	<li>Aaron Judge + Giancarlo Stanton</li>
    	<li>LeBron James + Dwyane Wade</li>
    	<li>Xavi Hernandez + Andres Iniesta</li>
    	<li>Kerri Walsh + Misty May Treanor</li>
    </ol>
    ```

=== "CSS"

    ```css
    ol {
    	display: grid;
    	grid-template-rows: repeat(4, 1fr);
    	grid-template-columns: repeat(4, 1fr);
    	gap: 10px;
    	column-rule: dashed 5px blue;
    	column-rule-visibility-items: between;
    }
    li:last-child {
    	grid-row: 4;
    	grid-column: 4;
    }
    ```

Линия колонки рисуется только там, где обе соседние области сетки содержат элемент.

## Ссылки

-   Свойство [`column-rule-visibility-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/column-rule-visibility-items) <sup><small>MDN</small></sup>
-   [`column-rule`](column-rule.md)
-   [`column-rule-break`](column-rule-break.md)
