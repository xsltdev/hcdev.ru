---
description: Свойство object-view-box задаёт прямоугольную видимую область внутри замещаемого элемента и позволяет масштабировать или панорамировать его содержимое.
---

# object-view-box

Свойство **`object-view-box`** задаёт прямоугольник как видимую область (viewbox) внутри замещаемого элемента и позволяет масштабировать или панорамировать содержимое этого элемента. Оно работает похоже на SVG-атрибут `viewBox`.

## Синтаксис

```css
/* Ключевое слово */
object-view-box: none;

/* Функции <basic-shape-rect> */
object-view-box: inset(20%);
object-view-box: inset(20% 30%);
object-view-box: inset(10px 0 25px 33px);
object-view-box: xywh(95px 20px 60px 60px);
object-view-box: rect(10px 30px 30px 10px);

/* Общие значения */
object-view-box: inherit;
object-view-box: initial;
object-view-box: revert;
object-view-box: revert-layer;
object-view-box: unset;
```

### Значения

`none`

: У элемента нет view box. Это значение по умолчанию.

`<basic-shape-rect>`

: Функция `inset()`, `xywh()` или `rect()`, которая задаёт view box для элемента с естественными размерами (замещаемого элемента). В остальных случаях вычисляется как `none`.

## Описание

Свойство `object-view-box` можно использовать, чтобы обрезать или изменить размер замещаемых элементов, включая изображения и видео. В отведённом для элемента месте показывается участок его содержимого, заданный значением свойства. Доступное место определяется внешним размером элемента по умолчанию. Показанный участок может быть увеличен, уменьшен или оставлен в исходном размере, при этом сохраняется внутреннее соотношение сторон содержимого.

Значение свойства — это `<basic-shape-rect>`, одна из функций `basic-shape`, ограниченная прямоугольной формой. Например:

```css
img {
	object-view-box: xywh(410px 0 400px 150px);
}
```

В этом случае верхний левый угол показываемого участка изображения находится в `410px` от левого края и в `0` от верхнего края. Размер участка — `400px` в ширину и `150px` в высоту. Этот участок `400×150` отображается в месте, которое было отведено изображению при раскладке страницы. Если viewbox совпадает по размеру с элементом, содержимое не масштабируется. Уменьшение `w` и `h` даёт эффект увеличения, увеличение `w` и `h` — эффект уменьшения. Анимация координат `x` и `y` создаёт эффект панорамирования: viewbox движется, а сам элемент остаётся на месте.

## Спецификации

-   [CSS Images Module Level 5](https://drafts.csswg.org/css-images-5/#propdef-object-view-box)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.object-view-box"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <figure>
    	<img
    		class="intrinsic"
    		src="https://mdn.github.io/shared-assets/images/examples/painted-hand.jpg"
    		alt="Участок изображения в исходном масштабе" />
    	<figcaption>исходный масштаб</figcaption>
    </figure>
    <figure>
    	<img
    		class="zoom-in"
    		src="https://mdn.github.io/shared-assets/images/examples/painted-hand.jpg"
    		alt="Увеличенный участок изображения" />
    	<figcaption>увеличение</figcaption>
    </figure>
    <figure>
    	<img
    		class="zoom-out"
    		src="https://mdn.github.io/shared-assets/images/examples/painted-hand.jpg"
    		alt="Уменьшенный участок изображения" />
    	<figcaption>уменьшение</figcaption>
    </figure>
    ```

=== "CSS"

    ```css
    img {
    	width: 200px;
    	height: 200px;
    	border: 1px solid red;
    }

    .intrinsic {
    	object-view-box: xywh(70px 90px 200px 200px);
    }

    .zoom-in {
    	object-view-box: rect(110px 250px 270px 90px);
    }

    .zoom-out {
    	object-view-box: inset(17px 0 17px 0);
    }
    ```

Вариант `intrinsic` показывает участок без масштабирования. Вариант `zoom-in` показывает меньший квадрат `160px`, растянутый до `200px`. Вариант `zoom-out` показывает больший квадрат `298px`, сжатый до `200px`.

## Ссылки

-   Свойство [`object-view-box`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-view-box) <sup><small>MDN</small></sup>
-   [`object-fit`](object-fit.md)
-   [`object-position`](object-position.md)
-   [`background-size`](background-size.md)
