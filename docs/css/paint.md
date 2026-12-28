---
description: Функция paint() задаёт изображение, которое генерирует PaintWorklet.
---

# paint()

Функция **`paint()`** задаёт значение изображения, которое генерируется с помощью PaintWorklet.

## Синтаксис

```css
paint(workletName, ...parameters);
```

### Значения

`workletName`

: Имя зарегистрированного ворклета.

`parameters`

: Необязательные дополнительные параметры, которые передаются в paintWorklet.

## Спецификации

-   [CSS Painting API Level 1](https://drafts.css-houdini.org/css-paint-api/#paint-notation)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.image.paint"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>пункт 1</li>
    	<li>пункт 2</li>
    	<li>пункт 3</li>
    </ul>
    ```

=== "CSS"

    ```css
    li {
    	background-image: paint(boxbg);
    	--box-color: hsl(55 90% 60%);
    }

    li:nth-of-type(3n) {
    	--box-color: hsl(155 90% 60%);
    	--width-subtractor: 20;
    }

    li:nth-of-type(3n + 1) {
    	--box-color: hsl(255 90% 60%);
    	--width-subtractor: 40;
    }
    ```

=== "JavaScript"

    ```js
    CSS.paintWorklet.addModule("worklets/boxbg.js");
    ```

Фон пунктов списка рисует зарегистрированный PaintWorklet `boxbg`. Пользовательские свойства `--box-color` и `--width-subtractor` доступны ворклету.

## Ссылки

-   Функция [`paint()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/image/paint) <sup><small>MDN</small></sup>
-   [`background-image`](background-image.md)
-   [`image-set()`](image-set.md)
-   [`image()`](image.md)
