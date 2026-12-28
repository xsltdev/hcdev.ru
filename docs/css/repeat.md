---
description: Функция repeat() записывает повторяющийся фрагмент списка дорожек сетки или списка линий зазоров в компактной форме.
---

# repeat()

Функция **`repeat()`** представляет повторяющийся фрагмент списка дорожек или списка линий зазоров. Она позволяет компактно записать повторяющиеся шаблоны столбцов, строк и оформления их промежутков.

Функцию можно использовать со следующими возможностями.

Свойства CSS Grid:

-   [`grid-template-columns`](grid-template-columns.md)
-   [`grid-template-rows`](grid-template-rows.md)

Свойства зазоров:

-   [`column-rule-color`](column-rule-color.md)
-   `row-rule-color`
-   сокращение `rule-color`
-   [`column-rule-style`](column-rule-style.md)
-   `row-rule-style`
-   сокращение `rule-style`
-   [`column-rule-width`](column-rule-width.md)
-   `row-rule-width`
-   сокращение `rule-width`
-   [`column-rule`](column-rule.md)
-   сокращение `row-rule`
-   сокращение `rule`

## Синтаксис

```css
/* Значения <track-repeat> */
repeat(4, 1fr)
repeat(4, [col-start] 250px [col-end])
repeat(4, [col-start] minmax(100px, 1fr) [col-end])
repeat(4, 10px [col-start] 30% [col-middle] auto [col-end])

/* Значения <auto-repeat> */
repeat(auto-fill, 250px)
repeat(auto-fit, 250px)
repeat(auto-fill, [col-start] minmax(100px, 1fr) [col-end])

/* Значения <fixed-repeat> */
repeat(4, 250px)
repeat(4, [col-start] fit-content(200px) [col-end])

/* Значения <name-repeat> */
repeat(5, [footer])
repeat(auto-fill, [header])
repeat(2, [header footer])

/* <repeat-line> */
repeat(4, dashed)
repeat(2, solid, dotted, inset)
repeat(3, green medium outset)

/* <auto-repeat-line> */
repeat(auto, dotted)
repeat(auto, red, blue, green)
```

### Значения

Функция принимает два аргумента: число повторений и список повторяемых значений.

#### Число повторений

`integer`

: Положительное целое не меньше `1` — сколько раз повторить список во втором параметре.

`auto-fill`

: Автоповтор, который заполняет пространство. Даёт наибольшее число повторений, при котором содержимое не переполняет ограниченный (с максимальным размером) content box. Если задан только минимальный размер, берётся наименьшее число повторений, которое его достигает. Если нет ни минимума, ни максимума, результат равен `1`. При использовании с subgrid второй параметр должен быть списком имён линий.

`auto-fit`

: Ведёт себя как `auto-fill`, но после размещения элементов сетки пустые повторённые дорожки схлопываются.

`auto`

: Автоповтор для списков правил зазоров. После применения остальных частей значения свойства значения второго параметра повторяются столько раз, сколько нужно, чтобы заполнить недостающие позиции.

#### Список повторяемых значений

Список одного из типов ниже. Разделитель — запятая или пробел — зависит от свойства.

`<line-names>`

: Имена линий для subgrid: ноль или несколько `<custom-ident>` через пробел в квадратных скобках, например `[start header-start]`.

`<track-size>`

: Положительное `<length-percentage>`, функция `minmax()`, у которой первый параметр — `min-content`, `max-content` или `auto` либо положительное `<length-percentage>`, или функция `fit-content()`.

`<fixed-size>`

: Положительное `<length-percentage>` либо `minmax()`, где первый параметр — положительное `<length-percentage>`, а второй — неотрицательная величина `fr` или `min-content`, `max-content`, `auto`; либо `minmax()`, где первый параметр — положительное `<length-percentage>` или `min-content`, `max-content`, `auto`, а второй — положительное `<length-percentage>`.

`<value>`

: Для правил зазоров — значение, допустимое в свойстве, где стоит `repeat()`: стиль линии, ширина линии, `<color>` или все три как `<gap-rule>`.

## Описание

Общая форма синтаксиса приблизительно такая:

```css
repeat( <repeat-count>, <values-list> )
```

Первый аргумент задаёт число повторений: целое от `1` или ключевое слово `auto-fill`, `auto-fit` либо `auto`. Второй — список значений, допустимых в свойстве.

### Формы синтаксиса

-   `<track-repeat>` = `repeat( <integer>, [ <line-names>? <track-size> ]+ <line-names>? )`
-   `<auto-repeat>` = `repeat( auto-fill | auto-fit, [ <line-names>? <fixed-size> ]+ <line-names>? )`
-   `<fixed-repeat>` = `repeat( <integer>, [ <line-names>? <fixed-size> ]+ <line-names>? )`
-   `<name-repeat>` = `repeat( [ <integer> | auto-fill ], <line-names>+)` — имена линий для `subgrid`
-   `<repeat-value-type>` = `repeat( <integer> , <value># )`
-   `<auto-repeat-value-type>` = `repeat( auto , <value># )` — не больше одного автоповтора в списке

### auto-fit и auto-fill

Если первый параметр — ключевое слово, а не целое, получается автоповтор.

С `auto-fill`, если у контейнера есть определённый или максимальный размер по нужной оси, число повторений — наибольшее положительное целое, которое не вызывает переполнение. Если определённого или максимального размера нет, а есть определённый минимальный размер, берётся наименьшее целое, которое его выполняет. Иначе список повторяется один раз.

`auto-fit` ведёт себя как `auto-fill`, но пустые повторённые дорожки схлопываются после размещения элементов. Пустая дорожка — та, в которую не помещён и через которую не проходит ни один элемент в потоке. Схлопнутая дорожка считается имеющей фиксированный размер `0px`, а промежутки по обе стороны от неё тоже схлопываются.

Чтобы найти число автоповторов, браузер округляет размер дорожки вниз до заданного значения (например, `1px`), чтобы не делить на ноль.

### Ограничения

В значении свойства может быть несколько функций `repeat()`.

```css
.wrapper {
	grid-template-columns:
		repeat(2, 10px)
		repeat(2, minmax(min-content, max-content));
}
```

Автоповтор в значении свойства допускается не больше одного.

Если используется `<auto-repeat>`, дополнительные вызовы `repeat()` могут быть только в форме `<fixed-repeat>`. Автоповторы `auto-fill` и `auto-fit` нельзя сочетать с полностью внутренними или гибкими размерами.

`repeat()` нельзя вкладывать в другую `repeat()`.

## Спецификации

-   [CSS Grid Layout Module Level 2](https://drafts.csswg.org/css-grid-2/#repeat-notation)
-   [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.grid-template-columns.repeat"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div id="container">
    	<div>Этот элемент шириной 50 пикселей.</div>
    	<div>Элемент с гибкой шириной.</div>
    	<div>Этот элемент шириной 50 пикселей.</div>
    	<div>Элемент с гибкой шириной.</div>
    	<div>Негибкий элемент шириной 100 пикселей.</div>
    </div>
    ```

=== "CSS"

    ```css
    #container {
    	display: grid;
    	grid-template-columns: repeat(2, 50px 1fr) 100px;
    	grid-gap: 5px;
    	box-sizing: border-box;
    	height: 200px;
    	width: 100%;
    	background-color: #8cffa0;
    	padding: 10px;
    }

    #container > div {
    	background-color: #8ca0ff;
    	padding: 5px;
    }
    ```

## Ссылки

-   Функция [`repeat()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/repeat) <sup><small>MDN</small></sup>
-   [`grid-template`](grid-template.md)
-   [`grid-template-columns`](grid-template-columns.md)
-   [`grid-template-rows`](grid-template-rows.md)
