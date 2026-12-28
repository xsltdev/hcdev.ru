---
description: Свойство text-decoration-inset сдвигает начало и конец оформления текста, укорачивая, удлиняя или смещая линию относительно текста.
---

# text-decoration-inset

Свойство **`text-decoration-inset`** позволяет сдвинуть начальную и конечную точки оформления текста элемента, чтобы укоротить, удлинить или сместить линию относительно отрисованного текста.

## Синтаксис

```css
/* Ключевое слово auto */
text-decoration-inset: auto;

/* Одно значение <length> */
text-decoration-inset: 20px;
text-decoration-inset: -2rem;
text-decoration-inset: 5%;

/* Два значения <length> */
text-decoration-inset: 20px 1em;
text-decoration-inset: -0.5rem -1.5rem;
text-decoration-inset: -2ex 1vw;
text-decoration-inset: -5% -5%;

/* Общие значения */
text-decoration-inset: inherit;
text-decoration-inset: initial;
text-decoration-inset: revert;
text-decoration-inset: revert-layer;
text-decoration-inset: unset;
```

### Значения

`<length-percentage>`

: Величина, на которую сдвигается положение оформления текста. Положительные значения укорачивают оформление (делают его короче), отрицательные удлиняют его. Если указано одно значение, оно применяется и к началу, и к концу оформления. Если указаны два значения, первое применяется к началу оформления, второе — к концу. Проценты относятся к полной строчной ширине оформляющего блока, если [`box-decoration-break`](box-decoration-break.md) равно `slice`, или к строчной ширине каждого фрагмента блока, если оно равно `clone`.

`auto`

: Браузер выбирает отступ начала и конца оформления так, чтобы у двух соседних оформленных текстовых блоков появился зазор между линиями и они не выглядели как одно общее оформление.

## Описание

По умолчанию оформление текста, заданное сокращением [`text-decoration`](text-decoration.md) и связанными полными свойствами, совпадает по размеру с отрисованным текстом.

Свойство `text-decoration-inset` позволяет сдвинуть начало и/или конец оформления текстового контейнера. Это полезно, когда оформление должно быть короче или длиннее самого текста либо смещено относительно него.

Одно значение `<length-percentage>` задаёт отступ (если положительное) или выступ (если отрицательное) и в начале, и в конце оформления. Чтобы задать начало и конец отдельно, используйте два значения: первое относится к началу оформления, второе — к концу.

!!!note "Примечание"

	Процентное значение зависит от [`box-decoration-break`](box-decoration-break.md): при `slice` (начальное значение) оно относится к строчной ширине оформляющего блока, при `clone` — к каждому отдельному фрагменту блока.

Ключевое слово `auto` заставляет браузер отодвинуть начало и конец оформления, чтобы соседние оформленные текстовые блоки не выглядели как одно общее оформление. Значение `auto` особенно важно при наборе китайского текста, где подчёркивание используют для выделения имён собственных, а соседние имена должны иметь отдельные подчёркивания.

Значение `auto` действует иначе, чем начальное значение `0`. Если задать `text-decoration-inset: 0`, между оформлениями не будет зазора.

Свойство `text-decoration-inset` не наследуется и не входит в сокращение `text-decoration`.

## Спецификации

-   [CSS Text Decoration Module Level 4](https://drafts.csswg.org/css-text-decor-4/#propdef-text-decoration-inset)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-decoration-inset"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li id="one">Выступающее оформление</li>
    	<li id="two">Укороченное оформление</li>
    	<li id="three">Смещённое оформление</li>
    </ul>
    ```

=== "CSS"

    ```css
    li {
    	font-family: sans-serif;
    	font-size: 2em;
    	margin-bottom: 20px;
    }

    #one {
    	text-decoration: underline 0.3em limegreen;
    	text-decoration-inset: -10px;
    }

    #two {
    	text-decoration: line-through 5px white;
    	text-decoration-inset: 0.5em;
    }

    #three {
    	text-decoration: underline wavy 2px blue;
    	text-decoration-inset: 1em -1em;
    }
    ```

У первого пункта толстое салатовое подчёркивание выступает на `10px` с обеих сторон. У второго белое зачёркивание средней толщины укорочено на `0.5em` с обеих сторон. У третьего тонкое волнистое синее подчёркивание сдвинуто вправо на `1em`.

### Значение `auto`

=== "HTML"

    ```html
    <p lang="zh" id="one"><u>石井</u><u>艾俐俐</u></p>
    <p lang="zh" id="two"><u>石井</u><u>艾俐俐</u></p>
    ```

=== "CSS"

    ```css
    u {
    	font-family: sans-serif;
    	font-size: 2em;
    	text-decoration-color: red;
    	text-decoration-thickness: 3px;
    }

    #one u {
    	text-decoration-inset: auto;
    }

    #two u {
    	text-decoration-inset: 0;
    }
    ```

У соседних элементов `<u>` значение `auto` слегка укорачивает оформление с обеих сторон и создаёт зазор между подчёркиваниями, не добавляя пространства между самими элементами. Значение `0` зазора не создаёт.

## Ссылки

-   Свойство [`text-decoration-inset`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-decoration-inset) <sup><small>MDN</small></sup>
-   [`text-decoration`](text-decoration.md)
-   [`text-decoration-color`](text-decoration-color.md)
-   [`text-decoration-thickness`](text-decoration-thickness.md)
-   [`box-decoration-break`](box-decoration-break.md)
