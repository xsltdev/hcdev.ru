---
description: Свойство anchor-scope ограничивает область, в которой позиционированный элемент может связываться с якорями, заданным поддеревом.
---

# anchor-scope

Свойство **`anchor-scope`** ограничивает область, в которой позиционированный элемент может связываться с якорями, конкретным поддеревом.

## Синтаксис

```css
/* Одиночные значения */
anchor-scope: none;
anchor-scope: all;
anchor-scope: --anchor-name;

/* Несколько значений <dashed-ident> */
anchor-scope: --anchor-name, --another-name;

/* Общие значения */
anchor-scope: inherit;
anchor-scope: initial;
anchor-scope: revert;
anchor-scope: revert-layer;
anchor-scope: unset;
```

### Значения

`none`

: Ограничение области якоря не применяется. Это значение по умолчанию.

`all`

: Любые значения `anchor-name`, заданные в поддереве, могут связываться только с позиционированными элементами того же поддерева.

`<dashed-ident>#`

: Одно или несколько имён якоря через запятую. Указанные значения `anchor-name`, заданные в поддереве, могут связываться только с позиционированными элементами того же поддерева.

## Описание

Если нескольким якорям на странице задано одно и то же имя, а позиционированный элемент ссылается на это имя через `position-anchor`, он связывается с **последним** якорем с этим именем в порядке исходного кода.

Это мешает повторяющимся компонентам: все позиционированные элементы окажутся привязаны к последнему якорю на странице, если у каждого компонента нет уникального имени. Свойство `anchor-scope` ограничивает видимость имени якоря поддеревом, поэтому позиционированный элемент может связаться только с якорем внутри того же поддерева элемента, на котором задана область.

-   `anchor-scope: all` ограничивает область для любых имён якоря внутри контейнера. Позиционированный элемент вне контейнера не будет якориться к якорям внутри него.
-   `anchor-scope: <dashed-ident>#` ограничивает область только для указанных имён. Позиционированные элементы с другими именами `position-anchor` по-прежнему могут связываться с якорями внутри контейнера, если эти имена заданы на якоре.
-   `anchor-scope: none` не задаёт область. Позиционированный элемент связывается с последним якорем с совпадающим именем независимо от места в DOM.

Если внутри поддерева заданы имена `--anchor1`, `--anchor2` и `--anchor3`, запись `anchor-scope: --anchor1, --anchor2, --anchor3` на корне поддерева эквивалентна `anchor-scope: all`.

Области якоря влияют только на явные связи: между якорем с `anchor-name` и позиционированным элементом, который ссылается на это имя в `position-anchor`. Неявные якорные связи области не затрагивают.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#propdef-anchor-scope)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.anchor-scope"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section class="scoped">
    	<div class="anchor">⚓︎</div>
    	<div class="positioned">Позиционированный 1</div>
    </section>

    <div class="positioned">Позиционированный 2</div>
    ```

=== "CSS"

    ```css
    .scoped {
    	anchor-scope: --my-anchor;
    	padding: 20px;
    	background: #eeeeee;
    }

    .anchor {
    	anchor-name: --my-anchor;
    	font-size: 1.8rem;
    	color: white;
    	background-color: blue;
    	width: fit-content;
    	padding: 3px;
    }

    .positioned {
    	position: absolute;
    	position-anchor: --my-anchor;
    	position-area: right;
    	background: orange;
    	width: fit-content;
    	padding: 3px;
    }
    ```

Первый позиционированный элемент находится справа от якоря: он внутри `<section>`, где задано `anchor-scope: --my-anchor`. Второй элемент лежит вне этой области и относительно якоря не позиционируется.

## Ссылки

-   Свойство [`anchor-scope`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/anchor-scope) <sup><small>MDN</small></sup>
-   [`anchor-name`](anchor-name.md)
