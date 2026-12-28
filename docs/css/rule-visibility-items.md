---
description: Экспериментальное сокращённое свойство rule-visibility-items определяет, рисуются ли сегменты линий в зазорах строк и столбцов, соседних с пустыми областями.
---

# rule-visibility-items

Экспериментальное сокращённое свойство **`rule-visibility-items`** определяет, рисуются ли сегменты линий в зазорах строк и столбцов, соседних с пустыми областями.

Свойство является сокращением для:

-   `column-rule-visibility-items`
-   [`row-rule-visibility-items`](row-rule-visibility-items.md)

## Синтаксис

```css
/* Ключевые слова */
rule-visibility-items: all;
rule-visibility-items: around;
rule-visibility-items: between;
rule-visibility-items: normal;

/* Общие значения */
rule-visibility-items: inherit;
rule-visibility-items: initial;
rule-visibility-items: revert;
rule-visibility-items: revert-layer;
rule-visibility-items: unset;
```

### Значения

`all`

: Линии рисуются во всех сегментах зазора независимо от того, содержат ли соседние области элемент.

`around`

: Линия рисуется в сегменте зазора, если хотя бы одна из двух соседних областей занята элементом.

`between`

: Линия рисуется в сегменте зазора, только если обе соседние области заняты элементами.

`normal`

: В grid-контейнерах ведёт себя как `all`. В многоколоночной раскладке ведёт себя как `between`. Это значение по умолчанию.

## Описание

Свойство определяет, рисуются ли сегменты линий в зазорах, соседних с пустыми областями, между строками и столбцами многострочных и grid-контейнеров с более чем одной строкой или столбцом.

Значение — одно ключевое слово, которое задаёт одно и то же значение свойствам `column-rule-visibility-items` и [`row-rule-visibility-items`](row-rule-visibility-items.md).

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-visibility-items)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-visibility-items"></bndby-browser-compat>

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
    	gap: 20px;
    	column-rule: dashed 5px blue;
    	row-rule: solid 5px red;
    	rule-visibility-items: around;
    }

    li:last-child {
    	grid-row: 4;
    	grid-column: 4;
    }
    ```

В тексте примера MDN сказано, что линии рисуются, только если обе соседние области содержат элемент, но в CSS задано `rule-visibility-items: around`. Пример следует коду: сегмент рисуется, если хотя бы одна соседняя область содержит элемент.

## Ссылки

-   Свойство [`rule-visibility-items`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-visibility-items) <sup><small>MDN</small></sup>
-   [`row-rule-visibility-items`](row-rule-visibility-items.md)
-   [`rule`](rule.md)
