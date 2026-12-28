---
description: Функция contrast() изменяет контрастность входного изображения и используется в свойствах filter и backdrop-filter.
---

# contrast()

Функция **`contrast()`** изменяет контрастность входного изображения. Её используют как значение свойств [`filter`](filter.md) и [`backdrop-filter`](backdrop-filter.md).

## Синтаксис

```css
/* Полностью серый */
contrast(0);

/* Без изменений */
contrast();
contrast(1);
contrast(100%);

/* Контрастность 60% */
contrast(0.6);
contrast(60%);

/* Двойная контрастность */
contrast(2);
contrast(200%);
```

### Значения

`<number>` или `<percentage>`

: Степень преобразования. Значение меньше `100%` снижает контрастность, значение больше `100%` повышает её. Значение `0` или `0%` даёт полностью серое изображение, `1` или `100%` оставляет вход без изменений. Отрицательные значения недопустимы. Начальное значение для интерполяции — `1`. Значение по умолчанию — `1`.

### Возвращаемое значение

Значение типа `filter-function`.

## Описание

Эквивалентный SVG-фильтр строится через `<feComponentTransfer>` с одинаковыми `slope` и `intercept` у `<feFuncR>`, `<feFuncG>` и `<feFuncB>`. Например, `contrast(200%)` соответствует `slope="2"` и `intercept="-0.5"`.

## Спецификации

-   [Filter Effects Module Level 1](https://drafts.csswg.org/filter-effects/#funcdef-filter-contrast)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.filter-function.contrast"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="low">Пониженная контрастность.</p>
    <p>Обычная контрастность.</p>
    <p class="high">Повышенная контрастность.</p>
    ```

=== "CSS"

    ```css
    p {
    	padding: 0.25rem;
    	font-size: 1.25rem;
    	font-family: sans-serif;
    	background-color: magenta;
    	color: palegoldenrod;
    	border: 1em solid rebeccapurple;
    }

    p.low {
    	filter: contrast(30%);
    }

    p.high {
    	filter: contrast(300%);
    }
    ```

Фильтр `contrast()` меняет цвета всего элемента, включая содержимое, рамку, фон и тени.

## Ссылки

-   Функция [`contrast()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/filter-function/contrast) <sup><small>MDN</small></sup>
-   [`filter`](filter.md)
-   [`backdrop-filter`](backdrop-filter.md)
-   [`blur()`](blur.md)
-   [`brightness()`](brightness.md)
-   [`drop-shadow()`](drop-shadow.md)
-   [`grayscale()`](grayscale.md)
-   [`hue-rotate()`](hue-rotate.md)
-   [`invert()`](invert.md)
-   [`opacity()`](opacity-function.md)
-   [`saturate()`](saturate.md)
-   [`sepia()`](sepia.md)
