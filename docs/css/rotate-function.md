---
description: Функция rotate() поворачивает элемент вокруг фиксированной точки на двумерной плоскости без деформации.
---

# rotate()

Функция **`rotate()`** задаёт преобразование, которое поворачивает элемент вокруг фиксированной точки на двумерной плоскости без деформации. Результат имеет тип `<transform-function>`.

Фиксированная точка поворота называется началом преобразования. По умолчанию это центр элемента; своё начало можно задать свойством [`transform-origin`](transform-origin.md).

!!!note "Примечание"

	У SVG-атрибута `transform` своя грамматика: `rotate()` принимает два необязательных значения центра, например `rotate(45, 50, 50)`. Эта форма допустима только в атрибуте, не в CSS. CSS-функция `rotate()` принимает только угол, а центр задаётся через `transform-origin`.

## Синтаксис

```css
rotate(a)
```

### Значения

`a`

: Угол `<angle>`. Направление зависит от направления письма. В контексте слева направо положительный угол поворачивает по часовой стрелке, отрицательный — против. В контексте справа налево положительный угол поворачивает против часовой стрелки, отрицательный — по часовой. Поворот на 180° называют центральной симметрией.

## Спецификации

-   [CSS Transforms Module Level 1](https://drafts.csswg.org/css-transforms/#funcdef-transform-rotate)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.rotate"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Обычный</div>
    <div class="rotated">Повёрнутый</div>
    ```

=== "CSS"

    ```css
    div {
    	width: 80px;
    	height: 80px;
    	background-color: skyblue;
    }

    .rotated {
    	transform: rotate(45deg); /* Эквивалентно rotateZ(45deg) */
    	background-color: pink;
    }
    ```

Порядок преобразований важен. Если сначала повернуть, а потом сдвинуть, сдвиг пойдёт вдоль новой оси:

```css
.rotate-translate {
	transform: rotate(45deg) translateX(180px);
}

.translate-rotate {
	transform: translateX(180px) rotate(45deg);
}
```

## Ссылки

-   Функция [`rotate()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/rotate) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`rotate`](rotate.md)
-   [`transform-origin`](transform-origin.md)
-   [`rotate3d()`](rotate3d.md)
-   [`rotateZ()`](rotatez.md)
