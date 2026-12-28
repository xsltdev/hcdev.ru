---
description: Правило @position-try определяет пользовательский запасной вариант позиционирования для элементов, привязанных к якорю.
---

# @position-try

Правило **`@position-try`** определяет пользовательский запасной вариант позиционирования, который задаёт положение и выравнивание элементов, привязанных к якорю. Один или несколько таких вариантов применяют к позиционируемому элементу через свойство [`position-try-fallbacks`](position-try-fallbacks.md) или сокращение [`position-try`](position-try.md). Когда элемент начинает выходить за пределы содержащего блока или области просмотра, браузер выбирает первый запасной вариант, который полностью возвращает элемент на экран.

Каждый вариант именуется `dashed-ident` и содержит список дескрипторов: положение по inset-свойствам, поля, размеры и самовыравнивание. Это имя используют в [`position-try-fallbacks`](position-try-fallbacks.md) и [`position-try`](position-try.md).

## Синтаксис

```css
@position-try --try-option-name {
	descriptor-list
}
```

!!!note "Примечание"

	`--try-option-name` — это `dashed-ident`, имя пользовательского варианта позиции, которое затем можно добавить в список [`position-try-fallbacks`](position-try-fallbacks.md).

### Дескрипторы

Дескрипторы задают значения свойств, которые определяют, куда будет помещён позиционируемый элемент.

`position-anchor`

: Значение свойства [`position-anchor`](position-anchor.md): якорь, к которому привязан элемент. Указывается `dashed-ident`, равный значению [`anchor-name`](anchor-name.md) якорного элемента.

`position-area`

: Значение свойства [`position-area`](position-area.md): положение элемента относительно якоря.

Дескрипторы inset-свойств

: Значения функции [`anchor()`](anchor.md), которые задают положение краёв элемента относительно края якоря. Можно указать `top`, `left`, `bottom`, `right`, `inset-block-start`, `inset-block-end`, `inset-inline-start`, `inset-inline-end`, `inset-block`, `inset-inline` и `inset`.

Дескрипторы полей

: Поля позиционируемого элемента: `margin-top`, `margin-left`, `margin-bottom`, `margin-right`, `margin-block-start`, `margin-block-end`, `margin-inline-start`, `margin-inline-end`, `margin`, `margin-block` и `margin-inline`.

Дескрипторы размеров

: Значения функции [`anchor-size()`](anchor-size.md), которые задают размер элемента относительно размера якоря. Можно указать `width`, `height`, `min-width`, `min-height`, `max-width`, `max-height`, `block-size`, `inline-size`, `min-block-size`, `min-inline-size`, `max-block-size` и `max-inline-size`.

Дескрипторы самовыравнивания

: Значение `anchor-center` для выравнивания элемента относительно центра якоря по блочной или строчной оси. Его могут принимать дескрипторы `align-self` и `justify-self`.

!!!note "Примечание"

	Когда пользовательский вариант позиции применяется к элементу, значения дескрипторов `@position-try` имеют приоритет над значениями, заданными обычными свойствами CSS.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#at-ruledef-position-try)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.position-try"></bndby-browser-compat>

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
    	position: absolute;
    	top: 100px;
    	left: 350px;
    	font-size: 1.8rem;
    	color: white;
    	background-color: hsl(240 100% 75%);
    	width: fit-content;
    	border-radius: 10px;
    	border: 1px solid black;
    	padding: 3px;
    }

    @position-try --custom-left {
    	position-area: left;
    	width: 100px;
    	margin-right: 10px;
    }

    @position-try --custom-bottom {
    	top: anchor(bottom);
    	justify-self: anchor-center;
    	margin-top: 10px;
    	position-area: none;
    }

    @position-try --custom-right {
    	left: calc(anchor(right) + 10px);
    	align-self: anchor-center;
    	width: 100px;
    	position-area: none;
    }

    @position-try --custom-bottom-right {
    	position-area: bottom right;
    	margin: 10px 0 0 10px;
    }

    .infobox {
    	position: fixed;
    	position-anchor: --my-anchor;
    	position-area: top;
    	width: 200px;
    	margin-bottom: 10px;
    	position-try-fallbacks:
    		--custom-left, --custom-bottom, --custom-right, --custom-bottom-right;
    	color: darkblue;
    	background-color: azure;
    	border: 1px solid #dddddd;
    	padding: 10px;
    	border-radius: 10px;
    }
    ```

Пока блок помещается над якорем, запасные варианты не применяются. Если блок начинает выходить за край, браузер по очереди пробует `--custom-left`, `--custom-bottom`, `--custom-right` и `--custom-bottom-right`. Значения из применённого варианта перекрывают исходные: например, ширина `200px` становится `100px`. Для вариантов, которые используют inset-свойства и `anchor-center`, исходное `position-area: top` сбрасывается через `position-area: none`.

## Ссылки

-   Правило [`@position-try`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@position-try) <sup><small>MDN</small></sup>
-   [`position-try`](position-try.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)
-   [`position-anchor`](position-anchor.md)
-   [`position-area`](position-area.md)
-   [`anchor()`](anchor.md)
-   [`anchor-size()`](anchor-size.md)
-   [`anchor-name`](anchor-name.md)
-   [`calc()`](calc.md)
