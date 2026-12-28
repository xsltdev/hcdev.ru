---
description: Функция contrast-color() принимает цвет и возвращает контрастный к нему цвет, обычно white или black.
---

# contrast-color()

Функция **`contrast-color()`** принимает значение цвета и возвращает контрастный цвет. Обычно функция обеспечивает минимальный контраст WCAG AA. Браузеры могут использовать другие, более точные алгоритмы.

Функция позволяет задать цвет текста и автоматически получить контрастный фон, или наоборот, без ручного подбора пар цветов.

## Синтаксис

```css
contrast-color(red);
contrast-color(var(--backgroundColor));
```

### Значения

`color`

: Любое допустимое значение `<color>`.

### Возвращаемое значение

Именованный цвет `white` или `black`.

## Описание

Функция возвращает `white` или `black` — тот вариант, у которого выше контраст с входным цветом. Если контраст `white` и `black` одинаков, возвращается `white`.

!!!warning "Предупреждение"

	Контраст WCAG AA (`4.5:1`) не всегда даёт хорошо читаемый текст. Средние по светлоте фоны часто плохо контрастируют и с чёрным, и с белым. Например, `contrast-color()` на фоне `#2277d3` даёт чёрный текст, который плохо читается при мелком кегле. С `contrast-color()` лучше использовать светлые или тёмные цвета.

## Спецификации

-   [CSS Color Module Level 5](https://drafts.csswg.org/css-color-5/#contrast-color)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.color.contrast-color"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button>Кнопка</button>
    ```

=== "CSS"

    ```css
    :root {
    	--button-color: lightblue;
    }

    button {
    	background-color: var(--button-color);
    	color: contrast-color(var(--button-color));
    	margin: 3rem;
    	padding: 1rem;
    	width: 150px;
    	font-size: 2rem;
    	border-radius: 1rem;
    }
    ```

Цвет текста кнопки выбирается автоматически: `white` или `black`, в зависимости от фона.

## Ссылки

-   Функция [`contrast-color()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/contrast-color) <sup><small>MDN</small></sup>
-   [`contrast()`](contrast.md)
-   [`color`](color.md)
-   [`var()`](var.md)
-   [`light-dark()`](light-dark.md)
