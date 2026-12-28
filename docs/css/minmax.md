---
description: Функция minmax() задаёт диапазон размера дорожки сетки от минимума до максимума.
---

# minmax()

Функция **`minmax()`** задаёт диапазон размера: не меньше минимума и не больше максимума. Её используют в CSS-сетках.

## Синтаксис

```css
minmax(200px, 1fr);
minmax(400px, 50%);
minmax(30%, 300px);
minmax(100px, max-content);
minmax(min-content, 400px);
minmax(max-content, auto);
minmax(auto, 300px);
minmax(min-content, auto);
```

### Значения

Функция принимает два параметра: минимум и максимум.

Каждый параметр может быть `<length>`, `<percentage>` или ключевым словом `max-content`, `min-content` либо `auto`. Второй параметр дополнительно принимает значения `<flex>`. Единицы `fr` допустимы только для максимума.

Если максимум меньше минимума, максимум игнорируется и `minmax(min, max)` обрабатывается как минимум.

`<length>`

: Неотрицательная длина.

`<percentage>`

: Неотрицательный процент относительно строчного размера контейнера сетки для колонок и блочного размера для рядов. Если размер контейнера зависит от дорожек, процент обрабатывается как `auto`.

`<flex>`

: Неотрицательный коэффициент гибкости с единицей `fr`.

`max-content`

: Наибольший вклад `max-content` элементов дорожки.

`min-content`

: Наибольший вклад `min-content` элементов дорожки.

`auto`

: Как минимум — наибольший минимальный размер элементов дорожки. Как максимум совпадает с `max-content`, но допускает растяжение дорожки свойствами `align-content` и `justify-content`.

## Описание

Функцию `minmax()` можно использовать в [`grid-template-columns`](grid-template-columns.md), [`grid-template-rows`](grid-template-rows.md), [`grid-auto-columns`](grid-auto-columns.md) и [`grid-auto-rows`](grid-auto-rows.md).

## Спецификации

-   [CSS Grid Layout Module Level 1](https://drafts.csswg.org/css-grid/#funcdef-grid-template-columns-minmax)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.grid-template-columns.minmax"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div id="container">
    	<div>Элемент шириной по содержимому, но не больше 300 пикселей.</div>
    	<div>Гибкий элемент с минимумом 200 пикселей.</div>
    	<div>Жёсткий элемент шириной 150 пикселей.</div>
    </div>
    ```

=== "CSS"

    ```css
    #container {
    	display: grid;
    	grid-template-columns: minmax(min-content, 300px) minmax(200px, 1fr) 150px;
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

Первая колонка не уже содержимого и не шире `300px`, вторая не уже `200px` и забирает оставшееся место.

## Ссылки

-   Функция [`minmax()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/minmax) <sup><small>MDN</small></sup>
-   [`fit-content()`](fit-content.md)
-   [`grid-template-columns`](grid-template-columns.md)
-   [`grid-template-rows`](grid-template-rows.md)
-   [`grid-auto-columns`](grid-auto-columns.md)
-   [`grid-auto-rows`](grid-auto-rows.md)
