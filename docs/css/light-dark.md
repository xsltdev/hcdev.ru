---
description: Функция light-dark() возвращает один из двух цветов или изображений в зависимости от активной цветовой схемы.
---

# light-dark()

Функция **`light-dark()`** принимает два цвета или два изображения и возвращает цвет или изображение в зависимости от активной цветовой схемы, без медиафункции `prefers-color-scheme`.

## Синтаксис

```css
/* Именованные цвета */
light-dark(black, white);

/* Цвета RGB */
light-dark(rgb(0 0 0), rgb(255 255 255));

/* Изображения */
light-dark(url("light-icon.png"), url("dark-icon.png"));

/* Градиенты */
light-dark(
	linear-gradient(135deg, ghostwhite 20%, tomato),
	linear-gradient(45deg, darkslategray 20%, gold)
);

/* Пользовательские свойства */
light-dark(var(--light), var(--dark));
```

### Значения

У функции две формы.

Два значения `<color>`:

`<color>` (светлая схема)

: Цвет для схемы `light` или если предпочтение не задано.

`<color>` (тёмная схема)

: Цвет для схемы `dark`.

Два значения `<image>`:

`<image>` (светлая схема)

: Изображение для схемы `light` или если предпочтение не задано.

`<image>` (тёмная схема)

: Изображение для схемы `dark`.

`none`

: Ключевое слово `none` даёт полностью прозрачное изображение без собственного размера.

## Описание

Чтобы `light-dark()` работала, у [`color-scheme`](color-scheme.md) должно быть значение `light dark`, обычно на `:root`.

```css
:root {
	color-scheme: light dark;
}

body {
	color: light-dark(#333b3c, #efefec);
	background-color: light-dark(#efedea, #223a2c);
}
```

Функция возвращает первое значение, если используемая схема `light` или предпочтение не задано, и второе значение, если схема `dark`.

## Спецификации

-   [CSS Color Module Level 5](https://drafts.csswg.org/css-color-5/#light-dark)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.light-dark"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>Функция <code>light-dark()</code></h1>
    <section>
    	<h2>Автоматически</h2>
    	<p>Этот раздел следует системной или браузерной схеме.</p>
    </section>
    ```

=== "CSS"

    ```css
    :root {
    	color-scheme: light dark;
    	--light-bg: ghostwhite;
    	--light-color: darkslategray;
    	--dark-bg: darkslategray;
    	--dark-color: ghostwhite;
    }

    * {
    	background-color: light-dark(var(--light-bg), var(--dark-bg));
    	color: light-dark(var(--light-color), var(--dark-color));
    }
    ```

Цвета фона и текста выбираются по активной цветовой схеме документа.

## Ссылки

-   Функция [`light-dark()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/light-dark) <sup><small>MDN</small></sup>
-   [`color-scheme`](color-scheme.md)
-   [`color`](color.md)
-   [`var()`](var.md)
-   [`contrast()`](contrast.md)
