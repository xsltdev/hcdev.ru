---
description: Функция translateZ() перемещает элемент вдоль оси Z в трёхмерном пространстве, ближе к зрителю или дальше от него.
---

# translateZ()

Функция **`translateZ()`** перемещает элемент вдоль оси Z в трёхмерном пространстве, то есть ближе к зрителю или дальше от него. Результат имеет тип `<transform-function>`.

Преобразование задаётся значением `<length>`, которое указывает, насколько элемент сдвигается внутрь или наружу.

!!!note "Примечание"

	`translateZ(tz)` эквивалентна `translate3d(0, 0, tz)`.

## Синтаксис

```css
translateZ(tz)
```

### Значения

`tz`

: `<length>` — составляющая Z вектора `[0, 0, tz]`. В декартовой системе это сдвиг вдоль оси Z. Положительное значение приближает элемент к зрителю, отрицательное отодвигает.

## Спецификации

-   [CSS Transforms Module Level 2](https://drafts.csswg.org/css-transforms-2/#funcdef-translatez)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.transform-function.translateZ"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Неподвижный</div>
    <div class="moved">Сдвинутый</div>
    ```

=== "CSS"

    ```css
    div {
    	position: relative;
    	width: 60px;
    	height: 60px;
    	left: 100px;
    	background-color: skyblue;
    }

    .moved {
    	transform: perspective(500px) translateZ(200px);
    	background-color: pink;
    }
    ```

Сначала функция `perspective()` задаёт положение зрителя относительно плоскости `z = 0`. Значение `500px` означает, что зритель находится в 500 пикселях «перед» изображением. Затем `translateZ()` сдвигает элемент на 200 пикселей к зрителю, и на двумерном экране он выглядит крупнее.

Если значение `perspective()` меньше `translateZ()`, например `transform: perspective(200px) translateZ(300px)`, преобразованный элемент не будет виден: он окажется дальше области просмотра. Чем меньше разница между перспективой и `translateZ()`, тем ближе зритель к элементу и тем крупнее он кажется.

!!!note "Примечание"

	Композиция преобразований не коммутативна, поэтому порядок функций важен. Обычно `perspective()` ставят перед `translateZ()`.

## Ссылки

-   Функция [`translateZ()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/transform-function/translateZ) <sup><small>MDN</small></sup>
-   [`translate3d()`](translate3d.md)
-   [`perspective()`](perspective-function.md)
-   [`transform`](transform.md)
-   [`translate`](translate.md)
