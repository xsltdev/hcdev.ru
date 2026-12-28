---
description: Сокращённое свойство corner-shape задаёт форму углов блока внутри области, заданной border-radius.
---

# corner-shape

Сокращённое свойство **`corner-shape`** задаёт форму углов блока внутри области, заданной значением свойства [`border-radius`](border-radius.md).

Свойство `corner-shape` является сокращением для [`corner-top-left-shape`](corner-top-left-shape.md), [`corner-top-right-shape`](corner-top-right-shape.md), [`corner-bottom-left-shape`](corner-bottom-left-shape.md) и [`corner-bottom-right-shape`](corner-bottom-right-shape.md).

## Синтаксис

```css
/* Одно значение для всех четырёх углов */
corner-shape: bevel;

/* Верхний левый и нижний правый, верхний правый и нижний левый */
corner-shape: notch superellipse(0.6);

/* Верхний левый, верхний правый и нижний левый, нижний правый */
corner-shape: superellipse(-1.2) square squircle;

/* Верхний левый, верхний правый, нижний правый, нижний левый */
corner-shape: scoop superellipse(-1.6) superellipse(-2.2) round;

/* Общие значения */
corner-shape: inherit;
corner-shape: initial;
corner-shape: revert;
corner-shape: revert-layer;
corner-shape: unset;
```

Свойство принимает одно, два, три или четыре значения `<corner-shape-value>`:

-   одно значение задаёт форму всех четырёх углов;
-   два значения: первое — верхний левый и нижний правый углы, второе — верхний правый и нижний левый;
-   три значения: первое — верхний левый угол, второе — верхний правый и нижний левый, третье — нижний правый;
-   четыре значения задают верхний левый, верхний правый, нижний правый и нижний левый углы по часовой стрелке.

### Значения

`<corner-shape-value>`

: Функция `superellipse()` или ключевое слово, описывающее форму угла.

## Описание

Свойство изменяет форму скруглённых углов, созданных `border-radius` и связанными свойствами. Уже скруглённые углы можно дополнительно настроить: сделать скошенными, вырезанными или в форме суперэллипса. Рамка, контур, тень и фон контейнера следуют заданной форме угла.

Если `border-radius` не задан или разрешается в `0`, свойство `corner-shape` не действует.

Каждое значение задаётся функцией `superellipse()` или ключевым словом. Каждое ключевое слово эквивалентно конкретному значению `superellipse()`:

-   `square` — `superellipse(infinity)`;
-   `squircle` — `superellipse(2)`;
-   `round` — `superellipse(1)`;
-   `bevel` — `superellipse(0)`;
-   `scoop` — `superellipse(-1)`;
-   `notch` — `superellipse(-infinity)`.

Начальное значение — `round`: тот же эффект, что у одного `border-radius`. Значение `square` даёт обычные прямые углы и фактически снимает `border-radius`. Значение `bevel` проводит прямую между концами дуги `border-radius`.

Между разными значениями можно плавно анимировать, потому что для интерполяции используются эквиваленты `superellipse()`.

Чтобы задать форму одного угла, используйте длинные свойства. Чтобы задать форму двух углов одной стороны, используйте сокращения сторон:

-   физические: [`corner-top-shape`](corner-top-shape.md), [`corner-right-shape`](corner-right-shape.md), [`corner-bottom-shape`](corner-bottom-shape.md), [`corner-left-shape`](corner-left-shape.md);
-   логические: [`corner-block-start-shape`](corner-block-start-shape.md), [`corner-block-end-shape`](corner-block-end-shape.md), [`corner-inline-start-shape`](corner-inline-start-shape.md), [`corner-inline-end-shape`](corner-inline-end-shape.md).

Если противоположные углы с заданными `border-radius` и `corner-shape` начали бы перекрываться, браузер ограничивает значения, чтобы этого не произошло.

Форме угла следуют `background-color`, `background-image`, `border`, `outline`, `box-shadow`, [`overflow`](overflow.md) и `backdrop-filter`.

Свойство не действует, если на элементе задан [`border-shape`](border-shape.md): `border-shape` несовместим с `border-radius`, а `corner-shape` зависит от радиуса.

## Спецификации

-   [CSS Borders and Box Decorations Module Level 4](https://drafts.csswg.org/css-borders/#propdef-corner-shape)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.corner-shape"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div>Вогнутые углы</div>
    ```

=== "CSS"

    ```css
    div {
    	height: 180px;
    	display: flex;
    	justify-content: center;
    	align-items: center;
    	background-color: cyan;
    	box-shadow: 1px 1px 3px gray;
    	border-radius: 30px;
    	corner-shape: scoop;
    }
    ```

Значение `scoop` делает углы вогнутыми: кривая обратна обычной дуге `border-radius`. Фон, рамка и тень следуют этой форме.

## Ссылки

-   Свойство [`corner-shape`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/corner-shape) <sup><small>MDN</small></sup>
-   [`border-radius`](border-radius.md)
-   [`border-shape`](border-shape.md)
