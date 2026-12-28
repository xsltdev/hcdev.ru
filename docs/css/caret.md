---
description: Сокращённое свойство caret задаёт внешний вид и поведение текстового курсора в одном объявлении.
---

# caret

Сокращённое свойство **`caret`** задаёт внешний вид и поведение **текстового курсора** в одном объявлении. Свойство экспериментальное.

Свойство `caret` является сокращением для [`caret-color`](caret-color.md), [`caret-animation`](caret-animation.md) и [`caret-shape`](caret-shape.md).

## Синтаксис

```css
/* Одиночные значения */
caret: red; /* только caret-color */
caret: block; /* только caret-shape */
caret: manual; /* только caret-animation */

/* Два значения */
caret: red manual; /* caret-color + caret-animation */
caret: block auto; /* caret-shape + caret-animation */
caret: underscore orange; /* caret-shape + caret-color */

/* Три значения */
caret: bar manual red; /* caret-shape + caret-animation + caret-color */
caret: block auto #00ff00; /* caret-shape + caret-animation + caret-color */

/* Общие значения */
caret: inherit;
caret: initial;
caret: revert;
caret: revert-layer;
caret: unset;
```

Свойство принимает одно, два или три значения составляющих свойств. Значения можно указывать в любом порядке, пропущенные получают начальные значения.

### Значения

`caret-color`

: Задаёт цвет курсора.

`caret-animation`

: Управляет миганием курсора.

`caret-shape`

: Задаёт форму курсора.

## Описание

Если значения опущены, они сбрасываются к начальным:

-   `caret-color`: `auto` (разрешается в `currentColor`);
-   `caret-animation`: `auto` (курсор мигает);
-   `caret-shape`: `auto` (форму выбирает браузер).

В отличие от некоторых сокращений, `caret` принимает значения в любом порядке. Браузер определяет свойство по типу значения:

-   значения `<color>` относятся к `caret-color`;
-   ключевые слова `auto` и `manual` относятся к `caret-animation`;
-   ключевые слова формы `bar`, `block` и `underscore` относятся к `caret-shape`.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui/#propdef-caret)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.caret"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <label for="terminal">Введите команду</label>
    <div class="old-screen">
    	<span>></span>
    	<textarea id="terminal" class="terminal-input"></textarea>
    </div>
    ```

=== "CSS"

    ```css
    .old-screen {
    	background: repeating-linear-gradient(
    		#092104,
    		#092104 2px,
    		#123208 2px,
    		#123208 4px
    	);
    	height: 140px;
    	display: flex;
    	align-items: flex-start;
    	padding: 20px;
    	font-family: monospace;
    }

    .terminal-input {
    	background: transparent;
    	height: 100%;
    	border: none;
    	color: #00ad00;
    	font-family: inherit;
    	font-size: 1rem;
    	outline: none;
    	flex: 1;
    	resize: none;
    	caret: block manual green;
    	animation: vintage-caret 2s infinite;
    }

    @keyframes vintage-caret {
    	0%,
    	50% {
    		caret-color: #00ad00;
    	}
    	75%,
    	100% {
    		caret-color: transparent;
    	}
    }
    ```

Одной записью задаются блочная форма, отключение стандартного мигания и зелёный цвет курсора. Собственная анимация цвета заменяет мигание.

## Ссылки

-   Свойство [`caret`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/caret) <sup><small>MDN</small></sup>
-   [`caret-color`](caret-color.md)
-   [`caret-animation`](caret-animation.md)
-   [`caret-shape`](caret-shape.md)
