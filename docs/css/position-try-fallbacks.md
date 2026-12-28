---
description: Свойство position-try-fallbacks задаёт список запасных позиций для якорно позиционированного элемента, если исходная позиция вызывает переполнение.
---

# position-try-fallbacks

Свойство **`position-try-fallbacks`** задаёт список из одного или нескольких запасных вариантов позиции для якорно позиционированных элементов относительно связанных якорей. Когда элемент иначе вышел бы за пределы содержащего блока, изменённого свойствами inset, браузер пробует эти позиции в указанном порядке, пока не найдёт вариант, при котором элемент не переполняет контейнер или область просмотра.

## Синтаксис

```css
/* Значение по умолчанию: запасных вариантов нет */
position-try-fallbacks: none;

/* Один запасной вариант */
position-try-fallbacks: flip-block;
position-try-fallbacks: top;
position-try-fallbacks: --custom-try-option;

/* Комбинация нескольких значений */
position-try-fallbacks: flip-block flip-inline;

/* Несколько значений */
position-try-fallbacks: flip-block, flip-inline;
position-try-fallbacks: top, right, bottom;
position-try-fallbacks: --custom-try-option1, --custom-try-option2;
position-try-fallbacks:
	flip-block,
	flip-inline,
	flip-block flip-inline;
position-try-fallbacks:
	flip-block,
	--custom-try-option,
	--custom-try-option flip-inline,
	right;

/* Общие значения */
position-try-fallbacks: inherit;
position-try-fallbacks: initial;
position-try-fallbacks: revert;
position-try-fallbacks: revert-layer;
position-try-fallbacks: unset;
```

### Значения

`none`

: Значение по умолчанию. Запасные варианты позиции не заданы.

`<try-tactic>`

: Предопределённые запасные варианты берут вычисленную позицию элемента и преобразуют её относительно оси якоря, зеркально отражая смещения margin. Возможные значения:

-   `flip-block` — отражает позицию вдоль блочной оси;
-   `flip-inline` — отражает позицию вдоль строчной оси;
-   `flip-start` — отражает и строчную, и блочную оси, меняя свойства `start` между собой и свойства `end` между собой.

значение `position-area`

: Располагает элемент относительно краёв связанного якоря на клетках неявной сетки 3×3 по указанному значению `<position-area>`. Эффект тот же, что у пользовательского запасного варианта `@position-try`, содержащего только дескриптор `position-area`.

`<dashed-ident>`

: Добавляет в список пользовательский вариант `@position-try` с указанным именем. Если такого варианта нет, он игнорируется.

## Описание

Если исходная позиция вызывает переполнение, браузер пробует запасные варианты и применяет первый, при котором элемент не выходит за содержащий блок. По умолчанию варианты проверяются в порядке списка. Если ни один вариант не помещает элемент целиком на экран, браузер возвращается к исходной позиции.

В некоторых случаях переполняющий элемент можно просто скрыть свойством `position-visibility`. Чаще лучше оставить его на экране и доступным.

Свойства `position-try-fallbacks` и `position-try-order` можно задать сокращением `position-try`.

Предопределённые значения `<try-tactic>`:

`flip-block`

: Отражает позицию вдоль блочной оси: элемент остаётся на том же расстоянии от якоря, но с противоположной стороны. Если элемент начал переполнять верх якоря, позиция переносится вниз.

`flip-inline`

: Отражает позицию вдоль строчной оси. Если элемент начал переполнять левую сторону якоря, позиция переносится вправо.

`flip-start`

: Отражает позицию относительно диагонали через центр якоря. Если элемент начал переполнять левую сторону якоря, он переносится наверх.

Один запасной вариант может включать несколько `<try-tactic>` или `<dashed-ident>`, записанных через пробел. Несколько `<try-tactic>` комбинируются. Если указаны `<try-tactic>` и имя `@position-try`, сначала применяется пользовательская позиция, затем преобразование `<try-tactic>`. Значения `position-area` так комбинировать нельзя.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#position-try-fallbacks)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-try-fallbacks"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>

    <div class="infobox">
    	<p>Это информационный блок.</p>
    </div>
    ```

=== "CSS"

    ```css
    body {
    	width: 1500px;
    	height: 500px;
    }

    .anchor {
    	anchor-name: --my-anchor;
    	margin: 100px 350px;
    }

    .infobox {
    	position: fixed;
    	position-anchor: --my-anchor;
    	position-area: top left;
    	position-try-fallbacks: flip-block, flip-inline, flip-block flip-inline;
    }
    ```

Если якорь приближается к верхнему краю области просмотра, блок переносится вниз. Если якорь приближается к левому краю, блок переносится вправо. Комбинация `flip-block flip-inline` нужна, когда якорь оказывается у верхнего левого угла.

## Ссылки

-   Свойство [`position-try-fallbacks`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-try-fallbacks) <sup><small>MDN</small></sup>
-   [`position-try`](position-try.md)
-   [`position-try-order`](position-try-order.md)
-   [`position-area`](position-area.md)
-   [`position-visibility`](position-visibility.md)
