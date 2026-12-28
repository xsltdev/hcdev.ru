---
description: Функция round() округляет значение по выбранной стратегии до ближайшего кратного заданному интервалу.
---

# round()

Функция **`round()`** возвращает округлённое число по выбранной стратегии округления.

Для значения, интервала или обоих параметров стоит использовать пользовательское свойство (например, `--my-property`): если значения известны заранее, вызывать `round()` избыточно.

## Синтаксис

```css
width: round(var(--width), 50px);
width: round(up, 101px, var(--interval));
width: round(down, var(--height), var(--interval));
margin: round(to-zero, -105px, 10px);
```

### Значения

Функция `round(<rounding-strategy>, valueToRound, roundingInterval)` принимает необязательную стратегию, округляемое значение (или выражение) и интервал округления (или выражение). `valueToRound` округляется по стратегии до ближайшего целого кратного `roundingInterval`.

`<rounding-strategy>`

: Стратегия округления. Одно из значений:

    -   `up` — округлить вверх до ближайшего целого кратного интервала (отрицательное значение станет «более положительным»). Эквивалентно `Math.ceil()` в JavaScript.
    -   `down` — округлить вниз (отрицательное значение станет «более отрицательным»). Эквивалентно `Math.floor()`.
    -   `nearest` (по умолчанию) — округлить до ближайшего кратного. Если значение ровно посередине, оно округляется вверх. Эквивалентно `Math.round()`.
    -   `to-zero` — округлить к нулю. Эквивалентно `Math.trunc()`.

`valueToRound`

: Округляемое значение: `<number>`, `<dimension>` или `<percentage>` либо выражение, которое даёт один из этих типов.

`roundingInterval`

: Интервал округления того же вида. Если `valueToRound` — `<number>`, интервал можно опустить: по умолчанию `1`. Иначе пропуск интервала делает выражение недействительным.

### Возвращаемое значение

`valueToRound`, округлённое до нижнего или верхнего целого кратного `roundingInterval` по выбранной стратегии.

-   Если `roundingInterval` равен `0`, результат — `NaN`.
-   Если оба аргумента бесконечны, результат — `NaN`.
-   Если `valueToRound` бесконечен, а интервал конечен, результат — та же бесконечность.
-   Если `valueToRound` конечен, а интервал бесконечен, результат зависит от стратегии и знака значения.
-   Аргументы должны быть одного типа, иначе функция недействительна. Результат имеет тот же тип.

## Спецификации

-   [CSS Values and Units Module Level 4](https://drafts.csswg.org/css-values/#funcdef-round)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.round"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box box-1">height: 100px</div>
    <div class="box box-2">up 101px (125px)</div>
    <div class="box box-3">down 122px (100px)</div>
    <div class="box box-4">to-zero 120px (100px)</div>
    <div class="box box-5">nearest 117px (125px)</div>
    ```

=== "CSS"

    ```css
    div.box {
    	width: 100px;
    	height: 100px;
    	background: lightblue;
    	--rounding-interval: 25px;
    }

    div.box-2 {
    	height: round(up, 101px, var(--rounding-interval));
    }
    div.box-3 {
    	height: round(down, 122px, var(--rounding-interval));
    }
    div.box-4 {
    	height: round(to-zero, 120px, var(--rounding-interval));
    }
    div.box-5 {
    	height: round(117px, 25px);
    }
    ```

Интервал округления равен `25px`, поэтому высота становится `100px` или `125px` в зависимости от стратегии.

## Ссылки

-   Функция [`round()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/round) <sup><small>MDN</small></sup>
-   [`rem()`](rem.md)
-   [`var()`](var.md)
