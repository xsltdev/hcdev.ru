---
description: Свойство caret-shape задаёт форму текстового курсора в редактируемых элементах.
---

# caret-shape

Свойство **`caret-shape`** задаёт форму **текстового курсора** — видимого маркера в редактируемых элементах, который показывает, куда будет вставлен или откуда будет удалён следующий символ. Свойство экспериментальное.

Свойство `caret-shape` можно задать и в составе сокращения [`caret`](caret.md).

## Синтаксис

```css
/* Ключевые слова */
caret-shape: auto;
caret-shape: bar;
caret-shape: block;
caret-shape: underscore;

/* Общие значения */
caret-shape: inherit;
caret-shape: initial;
caret-shape: revert;
caret-shape: revert-layer;
caret-shape: unset;
```

### Значения

`auto`

: Значение по умолчанию. Форму выбирает браузер, обычно по соглашениям платформы и контексту.

`bar`

: Курсор выглядит как тонкая вертикальная линия в точке вставки, между символами, а не поверх них.

`block`

: Курсор выглядит как прямоугольник, перекрывающий следующий символ после точки вставки. Если следующего символа нет, прямоугольник рисуется после последнего символа.

`underscore`

: Курсор выглядит как тонкая горизонтальная линия под следующим символом после точки вставки. Если следующего символа нет, линия рисуется после последнего символа.

## Описание

Текстовые редакторы обычно работают в одном из двух режимов: вставки, когда новые символы сдвигают существующий текст, и замены, когда новые символы перекрывают существующие. Режим замены часто переключают клавишей <kbd>Insert</kbd>.

Традиционно полосковый курсор стоит между символами и чаще всего встречается в современных интерфейсах. Блочный курсор перекрывает следующий символ и часто используется в терминалах или для обозначения режима замены. Подчёркивающий курсор рисуется под символами и подходит для стилизации под пишущую машинку.

Свойство меняет только отрисовку курсора. Логическая позиция вставки остаётся между символами.

Форма курсора подстраивается под `writing-mode`. В вертикальных режимах полосковый курсор становится горизонтальным, а подчёркивающий располагается относительно направления текста.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui/#propdef-caret-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.caret-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <label for="console">Введите команду</label>
    <div class="console-demo">
    	<div class="console-output">
    		<p>user@host:css-ui-4 $ ls -a</p>
    		<p>. .. Overview.bs Overview.html</p>
    	</div>
    	<div class="console-input">
    		<span class="prompt">user@host:css-ui-4 $ </span>
    		<input type="text" id="console" class="console" value="cd" />
    	</div>
    </div>
    ```

=== "CSS"

    ```css
    .console-demo {
    	background: black;
    	color: white;
    	font-family: monospace;
    	padding: 10px 20px;
    }

    .console {
    	background: transparent;
    	border: none;
    	color: white;
    	padding-left: 1ch;
    	font-family: inherit;
    	outline: none;
    	caret-shape: underscore;
    }
    ```

## Ссылки

-   Свойство [`caret-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/caret-shape) <sup><small>MDN</small></sup>
-   [`caret`](caret.md)
-   [`caret-color`](caret-color.md)
-   [`caret-animation`](caret-animation.md)
