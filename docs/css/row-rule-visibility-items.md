---
description: Экспериментальное свойство row-rule-visibility-items определяет, рисуется ли сегмент линии строки в зазорах, соседних с пустыми областями.
---

# row-rule-visibility-items

Экспериментальное свойство **`row-rule-visibility-items`** определяет, рисуется ли сегмент линии строки в зазорах, соседних с пустыми областями.

## Синтаксис

```css
/* Ключевые слова */
row-rule-visibility-items: all;
row-rule-visibility-items: around;
row-rule-visibility-items: between;
row-rule-visibility-items: normal;

/* Общие значения */
row-rule-visibility-items: inherit;
row-rule-visibility-items: initial;
row-rule-visibility-items: revert;
row-rule-visibility-items: revert-layer;
row-rule-visibility-items: unset;
```

### Значения

`all`

: Линия строки рисуется во всех сегментах зазора независимо от того, содержат ли соседние области элемент.

`around`

: Линия строки рисуется в сегменте зазора, если хотя бы одна из двух соседних областей занята элементом.

`between`

: Линия строки рисуется в сегменте зазора, если обе соседние области заняты элементами.

`normal`

: Ведёт себя как `all`. Это значение по умолчанию.

## Описание

Свойство определяет, рисуются ли в многоколоночных и grid-контейнерах с более чем одной строкой сегменты линий строк в зазорах между двумя соседними областями, если одна или обе области пусты.

Свойства `row-rule-visibility-items` и `column-rule-visibility-items` можно задать одними и теми же значениями через сокращение [`rule-visibility-items`](rule-visibility-items.md).

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-row-rule-visibility-items)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.row-rule-visibility-items"></bndby-browser-compat>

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
    	grid-template-columns: repeat(4, 1fr);
    	grid-template-rows: repeat(4, 1fr);
    	gap: 10px;
    	row-rule: dashed 5px blue;
    	row-rule-visibility-items: around;
    }

    li:last-child {
    	grid-column: 4;
    	grid-row: 4;
    }
    ```

Сегмент линии строки рисуется в зазоре строки, только если одна или обе соседние области сетки содержат элемент.

## Ссылки

-   Свойство [`row-rule-visibility-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule-visibility-items) <sup><small>MDN</small></sup>
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`row-rule`](row-rule.md)
-   [`rule`](rule.md)
