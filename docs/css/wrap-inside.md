---
description: Свойство wrap-inside указывает, разрешены ли переносы строк внутри строчного блока или их следует по возможности избегать. Свойство экспериментальное.
---

# wrap-inside

Свойство **`wrap-inside`** указывает, разрешены ли переносы строк внутри строчного блока или их следует по возможности избегать. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
wrap-inside: auto;
wrap-inside: avoid;

/* Общие значения */
wrap-inside: inherit;
wrap-inside: initial;
wrap-inside: revert;
wrap-inside: revert-layer;
wrap-inside: unset;
```

### Значения

`auto`

: Строки могут переноситься в любой допустимой точке внутри блока согласно действующим правилам переноса. Это значение по умолчанию.

`avoid`

: Переносы строк внутри блока избегаются. Браузер переносит строку внутри блока только если в строке нет других допустимых точек переноса. Если текст всё же переносится внутри блока, действуют те же правила переноса, что и для `auto`.

## Описание

Свойство `wrap-inside` позволяет по возможности удерживать содержимое строчного блока, например `<span>`, на одной строке. Это полезно для коротких фраз, которые лучше читаются целиком: имён, дат, адресов или названий товаров.

Когда у строчного блока задано `wrap-inside: avoid`, браузер предпочитает перенести строку до или после блока, а не внутри него. Если блок помещается на следующей строке, он целиком переходит на неё. Если блок слишком длинный, чтобы поместиться на любой строке без переноса, браузер всё же переносит внутри него: сначала помещает блок на новую строку, затем переносит в тех же местах, что и при `auto`.

Это отличается от `white-space: nowrap` (или [`text-wrap-mode`](text-wrap-mode.md)`: nowrap`) на блоке: эти значения полностью запрещают переносы внутри блока, даже если содержимое выходит за контейнер.

Если блоки с `wrap-inside: avoid` вложены и браузеру нужно перенести внутри них, он использует точку переноса во внешнем блоке раньше, чем во внутреннем.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-wrap-inside)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.wrap-inside"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	<p class="auto">
    		The conference takes place on
    		<span class="date">Saturday 14 November</span> in the main hall.
    	</p>
    	<p class="avoid">
    		The conference takes place on
    		<span class="date">Saturday 14 November</span> in the main hall.
    	</p>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	display: flex;
    	flex-wrap: wrap;
    	gap: 1rem;
    }

    p {
    	width: 20ch;
    	margin: 0;
    	padding: 0.5rem;
    	border: 2px dashed #999999;
    	font-size: 1.25rem;
    }

    .date {
    	background-color: wheat;
    }

    .avoid .date {
    	wrap-inside: avoid;
    }
    ```

В первом блоке браузер переносит строки по необходимости, поэтому дата может оказаться на двух строках. Во втором блоке браузер избегает переноса внутри даты и переносит строку перед датой, так что вся дата оказывается на одной строке.

## Ссылки

-   Свойство [`wrap-inside`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/wrap-inside) <sup><small>MDN</small></sup>
-   [`text-wrap-mode`](text-wrap-mode.md)
-   [`white-space`](white-space.md)
-   [`word-break`](word-break.md)
-   [`overflow-wrap`](overflow-wrap.md)
