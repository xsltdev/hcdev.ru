---
description: Функция drop-shadow() добавляет падающую тень к входному изображению и используется в свойствах filter и backdrop-filter.
---

# drop-shadow()

Функция **`drop-shadow()`** применяет эффект падающей тени к входному изображению. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

Падающая тень — это размытая и смещённая копия альфа-маски входного изображения, нарисованная заданным цветом и расположенная под изображением.

!!!note "Примечание"

	Функция похожа на свойство [`box-shadow`](box-shadow.md). Свойство `box-shadow` создаёт прямоугольную тень за всем блоком элемента, а `drop-shadow()` создаёт тень по форме самого изображения, то есть по его альфа-каналу.

## Синтаксис

```css
/* Два значения длины */
/* drop-shadow( <length> <length> ) */
drop-shadow(5px 5px);

/* Три значения длины */
/* drop-shadow( <length> <length> <length> ) */
drop-shadow(5px 5px 15px);

/* Два значения длины и цвет */
/* drop-shadow( <length> <length> <color> ) */
drop-shadow(5px 5px red);

/* Три значения длины и цвет */
/* drop-shadow( <length> <length> <length> <color> ) */
drop-shadow(5px 5px 15px red);

/* Порядок цвета и длин можно менять */
/* drop-shadow( <color> <length> <length> <length> ) */
drop-shadow(#ee2233 0.5rem 0.5rem 1rem);

/* Несколько теней в одном фильтре */
drop-shadow(10px 10px red) drop-shadow(-5px -5px yellow);
```

### Значения

Функция `drop-shadow()` принимает два или три значения `length` и необязательный `<color>`, разделённые пробелами.

`<color>`

: Цвет тени. Если не задан, используется значение свойства [`color`](color.md) элемента.

`<length>`

: Смещение тени. Если заданы два значения, они интерпретируются как `<offset-x>` (горизонтальное смещение) и `<offset-y>` (вертикальное смещение). Отрицательный `<offset-x>` сдвигает тень влево, отрицательный `<offset-y>` — вверх. Третье значение — `<standard-deviation>`, стандартное отклонение гауссова размытия. Чем оно больше, тем шире и размытее тень. Отрицательное `<standard-deviation>` недопустимо.

### Возвращаемое значение

Значение типа `filter-function`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-drop-shadow)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.drop-shadow"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>drop-shadow(16px 16px)</div>
    <div>drop-shadow(16px 16px red)</div>
    <div>drop-shadow(red 1rem 1rem 10px)</div>
    <div>drop-shadow(-16px -16px red)</div>
    ```

=== "CSS"

    ```css
    div {
    	display: inline-block;
    	margin: 0 0.5rem 2rem 1rem;
    	padding: 0.5rem;
    	height: 100px;
    	width: 190px;
    	vertical-align: top;
    	background-color: #222222;
    	color: lime;
    }

    div:nth-child(1) {
    	filter: drop-shadow(16px 16px);
    }

    div:nth-child(2) {
    	filter: drop-shadow(16px 16px red);
    }

    div:nth-child(3) {
    	filter: drop-shadow(red 1rem 1rem 10px);
    }

    div:nth-child(4) {
    	filter: drop-shadow(-16px -16px red);
    }
    ```

Если цвет не указан, тень берёт значение свойства `color` элемента. Отрицательные смещения сдвигают тень влево и вверх.

## Ссылки

-   Функция [`drop-shadow()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/drop-shadow) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`box-shadow`](box-shadow.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`contrast()`](contrast.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
