---
description: Экспериментальная функция param() задаёт параметры ссылки для свойства link-parameters, фрагмента URL или модификатора url().
---

# param()

Функция **`param()`** задаёт параметры ссылки. Её можно использовать в свойстве `link-parameters`, во фрагменте URL внешнего ресурса или в модификаторе `<url-modifier>` функции [`url()`](url.md). Функция экспериментальная.

## Синтаксис

```css
/* Одно значение */
param(--color, red);

/* Несколько значений */
param(--color1, red),
param(--color2, blue),
param(--color3, green);
```

### Значения

`<dashed-ident>`

: Пользовательский идентификатор, который используется как имя в функции `env()`, чтобы обновить значение.

`<declaration-value>`

: Значение обновляемого атрибута. Если `<declaration-value>` опущено, оно считается пустым.

## Описание

Внешний SVG-файл может читать параметры через `env()`. Например:

```svg
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <rect
    width="100"
    height="100"
    stroke="env(--color1, chartreuse)"
    stroke-width="10"
    fill="env(--color2, darkgreen)"
   />
</svg>
```

Параметры можно передать тремя способами: через свойство `link-parameters`, через фрагмент URL в атрибуте `src` элемента [`<img>`](../html/img.md) или через модификатор `url()` в [`background-image`](background-image.md).

## Спецификации

-   [CSS Linked Parameters Module Level 1](https://drafts.csswg.org/css-link-params-1/#funcdef-param)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.param"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="squares">
    	<img
    		class="original"
    		src="square.svg"
    		alt="Квадрат с салатовой рамкой и тёмно-зелёной заливкой." />
    	<img
    		class="greyscale"
    		src="square.svg"
    		alt="Квадрат с серой рамкой и светло-серой заливкой." />
    	<img
    		class="high-contrast"
    		src="square.svg"
    		alt="Квадрат с пурпурной рамкой и жёлтой заливкой." />
    </div>
    ```

=== "CSS"

    ```css
    .squares {
    	height: 200px;
    	display: flex;
    	flex-direction: row;
    	justify-content: space-between;
    }

    img {
    	height: 100%;
    }

    .greyscale {
    	link-parameters:
    		param(--color1, slategrey),
    		param(--color2, lightgrey);
    }

    .greyscale:hover {
    	link-parameters:
    		param(--color1, lightgrey),
    		param(--color2, slategrey);
    }

    .high-contrast {
    	link-parameters:
    		param(--color1, fuchsia),
    		param(--color2, yellow);
    }

    .high-contrast:hover {
    	link-parameters:
    		param(--color1, yellow),
    		param(--color2, fuchsia);
    }
    ```

Те же параметры можно передать во фрагменте URL:

```html
<img
	src="square.svg#param(--color1, slategrey)&param(--color2, lightgrey)"
	alt="Квадрат с серой рамкой и светло-серой заливкой."
/>
```

Или через модификатор `url()`:

```css
.foo {
	background-image: url(
		"square.svg"
		param(--color1, slategrey)
		param(--color2, lightgrey)
	);
}
```

## Ссылки

-   Функция [`param()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/param) <sup><small>MDN</small></sup>
-   [`url()`](url.md)
-   [`background-image`](background-image.md)
-   [`<img>`](../html/img.md)
