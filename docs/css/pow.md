---
description: Функция pow() возводит основание в степень и возвращает результат как число.
---

# pow()

Функция **`pow()`** — показательная функция, которая возвращает основание, возведённое в степень.

Функция `exp()` — частный случай `pow()`, когда основание равно математической константе `e`.

## Синтаксис

```css
/* Значение <number> */
width: calc(10px * pow(5, 2)); /* 10px * 25 = 250px */
width: calc(10px * pow(5, 3)); /* 10px * 125 = 1250px */
width: calc(10px * pow(2, 10)); /* 10px * 1024 = 10240px */
```

### Значения

Функция `pow(base, number)` принимает два значения, разделённых запятой.

`base`

: Вычисление, которое даёт `<number>` — основание.

`number`

: Вычисление, которое даёт `<number>` — показатель степени.

### Возвращаемое значение

`<number>`, равный `base` в степени `number`.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#exponent-funcs)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.pow"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>Заголовок 1</h1>
    <h2>Заголовок 2</h2>
    <h3>Заголовок 3</h3>
    <h4>Заголовок 4</h4>
    <h5>Заголовок 5</h5>
    <h6>Заголовок 6</h6>
    ```

=== "CSS"

    ```css
    h1 {
    	font-size: calc(1rem * pow(1.5, 4));
    }
    h2 {
    	font-size: calc(1rem * pow(1.5, 3));
    }
    h3 {
    	font-size: calc(1rem * pow(1.5, 2));
    }
    h4 {
    	font-size: calc(1rem * pow(1.5, 1));
    }
    h5 {
    	font-size: calc(1rem * pow(1.5, 0));
    }
    h6 {
    	font-size: calc(1rem * pow(1.5, -1));
    }
    ```

Функция `pow()` удобна для модульной шкалы: размеры шрифта на странице связаны постоянным коэффициентом.

## Ссылки

-   Функция [`pow()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/pow) <sup><small>MDN</small></sup>
-   [`sqrt()`](sqrt.md)
-   [`calc()`](calc.md)
