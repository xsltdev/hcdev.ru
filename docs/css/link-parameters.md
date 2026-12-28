---
description: Свойство link-parameters задаёт значения внешних ресурсов, например SVG, у которых атрибуты используют функцию env().
---

# link-parameters

Свойство **`link-parameters`** задаёт значения внешних ресурсов, например SVG, у которых атрибуты заданы функцией `env()`. Свойство экспериментальное.

## Синтаксис

```css
/* Одно значение */
link-parameters: param(--color, red);

/* Несколько значений */
link-parameters:
	param(--color1, red),
	param(--color2, blue),
	param(--color3, green);
```

### Значения

`none`

: Параметры ссылки не заданы.

[`param()`](param.md)

: Список из одного или нескольких параметров ссылки.

## Спецификации

-   [CSS Linked Parameters Module Level 1](https://drafts.csswg.org/css-link-params/#propdef-link-parameters)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.link-parameters"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="squares">
    	<img
    		class="original"
    		src="square.svg"
    		alt="Квадрат с салатовой обводкой и тёмно-зелёной заливкой." />
    	<img
    		class="updated"
    		src="square.svg"
    		alt="Квадрат с красной обводкой и томатной заливкой." />
    </div>
    ```

=== "CSS"

    ```css
    .updated {
    	link-parameters:
    		param(--color1, red),
    		param(--color2, tomato);
    }
    ```

В исходном SVG обводка задана как `env(--color1, chartreuse)`, а заливка — как `env(--color2, darkgreen)`. Свойство `link-parameters` подставляет новые цвета через функции `param()`.

## Ссылки

-   Свойство [`link-parameters`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/link-parameters) <sup><small>MDN</small></sup>
-   [`param()`](param.md)
-   [`fill`](fill.md)
