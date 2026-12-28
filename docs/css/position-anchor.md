---
description: Свойство position-anchor задаёт якорный элемент по умолчанию для позиционированного элемента.
---

# position-anchor

Свойство **`position-anchor`** задаёт якорный элемент по умолчанию для позиционированного элемента. Это значение по умолчанию используют `position-area` и `position-try`, а также якорные функции `anchor()` и `anchor-size()`, если им не передан аргумент `<anchor-name>`.

## Синтаксис

```css
/* Одиночные значения */
position-anchor: normal;
position-anchor: auto;
position-anchor: none;
position-anchor: --anchor-name;
position-anchor: match-parent;

/* Общие значения */
position-anchor: inherit;
position-anchor: initial;
position-anchor: revert;
position-anchor: revert-layer;
position-anchor: unset;
```

### Значения

`normal`

: Если `position-area` равно `none`, ведёт себя как `none`. Иначе ведёт себя как `auto`.

`auto`

: Связывает позиционированный элемент с его неявным якорем, если он есть, например заданным нестандартным HTML-атрибутом `anchor`.

`none`

: Позиционированный элемент не связан с якорным элементом.

`<dashed-ident>`

: Имя якорного элемента, с которым связывается позиционированный элемент. Это имя должно быть указано в свойстве `anchor-name` якоря. Такое значение называют спецификатором якоря по умолчанию.

`match-parent`

: Использует тот же якорный элемент по умолчанию, что и родительский элемент, или исходный элемент, если это псевдоэлемент, при условии что такой якорь допустим и входит в дерево. Иначе якорного элемента по умолчанию нет.

## Описание

Свойство имеет смысл только для позиционированных элементов и псевдоэлементов, у которых `position` равно `absolute` или `fixed`.

Чтобы расположить элемент относительно якоря, нужны три вещи: связь, позиция и место. Свойства `position-anchor` и `anchor-name` задают явную связь. Якорь принимает одно или несколько имён `<dashed-ident>` через `anchor-name`. Когда одно из этих имён указано в `position-anchor` позиционированного элемента, элементы связываются.

Если несколько якорей имеют имя, указанное в `position-anchor`, позиционированный элемент связывается с последним таким якорем в порядке исходного кода. Чтобы отменить связь, задайте `position-anchor: none`.

Чтобы привязать позиционированный элемент к якорю, его нужно расположить относительно якоря, например функцией `anchor()` в свойствах inset или свойством `position-area`. При позиционировании относительно неявных якорей через `anchor()` задайте `position-anchor: auto`, чтобы включить неявную связь.

Если связанный якорь скрыт, например через `display: none` или `visibility: hidden`, либо входит в пропущенное содержимое элемента с `content-visibility: hidden`, якорно позиционированный элемент не отображается.

Свойство `position-anchor` поддерживается на всех позиционированных элементах, включая псевдоэлементы `::before` и `::after`. Псевдоэлементы по умолчанию привязаны к тому же элементу, что и их исходный элемент, если не указано иное.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#position-anchor)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-anchor"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <label for="slider">Измените значение:</label>
    <input type="range" min="0" max="100" value="25" id="slider" />
    <output>25</output>
    ```

=== "CSS"

    ```css
    input::-webkit-slider-thumb {
    	anchor-name: --thumb;
    }

    input::-moz-range-thumb {
    	anchor-name: --thumb;
    }

    output {
    	position-anchor: --thumb;
    	position: absolute;
    	left: anchor(right);
    	bottom: anchor(top);
    }
    ```

=== "JavaScript"

    ```js
    const input = document.querySelector("input");
    const output = document.querySelector("output");

    input.addEventListener("input", () => {
    	output.innerText = `${input.value}`;
    });
    ```

Элемент `<output>` привязан к ползунку и остаётся над ним и справа от него при изменении значения.

!!!note "Примечание"

	В Firefox ползунок можно выбрать через псевдоэлемент `::-moz-range-thumb`, но сейчас его нельзя использовать как якорь.

## Ссылки

-   Свойство [`position-anchor`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-anchor) <sup><small>MDN</small></sup>
-   [`position-area`](position-area.md)
-   [`position-try`](position-try.md)
-   [`position`](position.md)
