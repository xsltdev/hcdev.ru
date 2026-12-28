---
description: Функция anchor-size() возвращает длину стороны якоря и позволяет задавать размер, позицию и поля относительно размеров якорного элемента.
---

# anchor-size()

Функция **`anchor-size()`** позволяет задавать размер, позицию и поля элемента с якорным позиционированием относительно размеров якоря. Она возвращает `<length>` указанной стороны целевого якоря. Функция допустима только в свойствах размера, inset и margin у таких элементов.

## Синтаксис

```css
/* Без параметров */
anchor-size();

/* Параметр размера якоря */
anchor-size(width);
anchor-size(block);
anchor-size(self-inline);

/* Имя якоря и сторона */
width: anchor-size(--my-anchor width);
block-size: anchor-size(--my-anchor block);

/* Размер относительно именованного якоря с запасным значением */
width: anchor-size(--my-anchor width, 50%);
block-size: anchor-size(--my-anchor block, 200px);

/* Позиционирование относительно стороны якоря */
left: anchor-size(width);
inset-inline-end: anchor-size(--my-anchor height, 100px);

/* Поле относительно стороны якоря */
margin-left: calc(anchor-size(width) / 4);
margin-block-start: anchor-size(--my-anchor self-block, 20px);
```

### Значения

Синтаксис: `anchor-size(<anchor-name> <anchor-size>, <length-percentage>)`.

`<anchor-name>`

: Значение `anchor-name` якоря. Это `<dashed-ident>`. Если опущено, используется якорь по умолчанию.

`<anchor-size>`

: Измерение якоря: `width`, `height`, `block`, `inline`, `self-block` или `self-inline`. Если параметр опущен, берётся измерение, соответствующее оси свойства. Например, `width: anchor-size()` эквивалентно `width: anchor-size(width)`.

`length-percentage`

: Запасной размер, если элемент не позиционирован абсолютно или фиксированно либо якоря нет. Если запасного значения нет, объявление недопустимо.

### Возвращаемое значение

Значение `length`.

## Описание

Измерение якоря не обязано совпадать с осью задаваемого свойства: `width: anchor-size(height)` допустимо.

Если несколько элементов имеют одно имя якоря, используется последний в порядке DOM. Указание имени внутри `anchor-size()` не связывает элемент с якорем.

Если якоря нет или элемент не является якорно-позиционированным, используется запасное значение. Если его нет, объявление игнорируется.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#anchor-size-fn)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.anchor-size"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>
    <div class="infobox" id="infobox1">
    	<p>Первый информационный блок.</p>
    </div>
    <div class="infobox" id="infobox2">
    	<p>Второй информационный блок.</p>
    </div>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --my-anchor;
    	width: 100px;
    	height: 50px;
    }

    .infobox {
    	position-anchor: --my-anchor;
    	position: fixed;
    }

    #infobox1 {
    	position-area: right;
    	height: anchor-size(height);
    	width: calc(anchor-size(width) * 2);
    	margin-left: 5px;
    }

    #infobox2 {
    	position-area: top span-right;
    	height: calc(anchor-size(height) / 1.25);
    	margin-bottom: 5px;
    }
    ```

Первый блок получает высоту якоря `50px` и ширину `200px`. Второй блок получает высоту `40px`.

## Ссылки

-   Функция [`anchor-size()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/anchor-size) <sup><small>MDN</small></sup>
-   [`anchor()`](anchor.md)
-   [`anchor-name`](anchor-name.md)
-   [`position-anchor`](position-anchor.md)
-   [`calc()`](calc.md)
