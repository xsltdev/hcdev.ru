---
description: Свойство anchor-name объявляет элемент якорем и задаёт одно или несколько имён, на которые могут ссылаться позиционированные элементы.
---

# anchor-name

Свойство **`anchor-name`** объявляет элемент **якорем**, задавая ему одно или несколько идентифицирующих **имён якоря**. Каждое имя затем можно указать в свойстве `position-anchor` позиционированного элемента, чтобы связать его с этим якорем.

## Синтаксис

```css
/* Одиночные значения */
anchor-name: none;
anchor-name: --name;

/* Несколько значений */
anchor-name: --name, --another-name;

/* Общие значения */
anchor-name: inherit;
anchor-name: initial;
anchor-name: revert;
anchor-name: revert-layer;
anchor-name: unset;
```

### Значения

`none`

: Значение по умолчанию. Элемент не объявляется якорем. Если элемент ранее был якорем и был связан с позиционированным элементом, значение `none` разрывает эту связь.

`<dashed-ident>`

: Один или несколько разделённых запятыми произвольных идентификаторов, которые задают имя или имена якоря. На них можно ссылаться в свойстве `position-anchor`.

## Описание

Чтобы расположить элемент относительно якоря, позиционированному элементу нужны три вещи: связь, позиция и место. Свойства `anchor-name` и `position-anchor` задают явную связь.

На якоре через `anchor-name` задают одно или несколько имён `<dashed-ident>`. Когда одно из этих имён указано в `position-anchor` элемента с `position: absolute` или `fixed`, элементы связываются. Затем связанный элемент размещают относительно якоря, и он становится элементом с якорным позиционированием.

Если несколько якорей имеют одно и то же имя и на это имя ссылается `position-anchor` позиционированного элемента, элемент связывается с последним якорем с этим именем в порядке исходного кода.

Якорное позиционирование меняет содержащий блок позиционированного элемента: его положение считается относительно якоря, а не ближайшего позиционированного предка.

Чтобы разместить элемент в конкретном месте относительно якоря, нужна функция позиционирования, например `anchor()` в значении свойства вставки или свойство `position-area`.

Позиционированный элемент нельзя связать с якорем, если якорь скрыт, например через `display: none` или `visibility: hidden`, либо если якорь входит в пропущенное содержимое другого элемента с `content-visibility: hidden`.

Свойство `anchor-name` поддерживается на всех элементах, которые порождают основной блок. Поэтому псевдоэлементы, включая сгенерированное содержимое `::before` и `::after`, а также элементы интерфейса вроде ползунка `range` (`::-webkit-slider-thumb`) могут быть якорями. Псевдоэлементы неявно привязаны к тому же элементу, что и порождающий их элемент, если не указано иное.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#name)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.anchor-name"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod
    	tempor incididunt ut labore et dolore magna aliqua.
    </p>

    <div class="anchor">⚓︎</div>

    <div class="infobox">
    	<p>Это информационный блок.</p>
    </div>

    <p>
    	Nisi quis eleifend quam adipiscing vitae proin sagittis nisl rhoncus. In
    	arcu cursus euismod quis viverra nibh cras pulvinar.
    </p>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --my-anchor;
    	font-size: 1.8rem;
    	color: white;
    	background-color: hsl(240 100% 75%);
    	width: fit-content;
    	border-radius: 10px;
    	border: 1px solid black;
    	padding: 3px;
    }

    .infobox {
    	position-anchor: --my-anchor;
    	position: fixed;
    	left: anchor(right);
    	top: anchor(top);
    	margin-left: 10px;
    	color: darkblue;
    	background-color: azure;
    	border: 1px solid #dddddd;
    	padding: 10px;
    	border-radius: 10px;
    }
    ```

При прокрутке информационный блок остаётся справа от якоря и перемещается вместе с ним.

## Ссылки

-   Свойство [`anchor-name`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/anchor-name) <sup><small>MDN</small></sup>
-   [`anchor-scope`](anchor-scope.md)
