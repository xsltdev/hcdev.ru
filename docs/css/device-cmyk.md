---
description: Функция device-cmyk() задаёт цвет CMYK аппаратно-зависимым способом через каналы cyan, magenta, yellow и black.
---

# device-cmyk()

Функция **`device-cmyk()`** задаёт цвета CMYK аппаратно-зависимым способом: через компоненты cyan, magenta, yellow и black.

Такой способ полезен при подготовке материалов для конкретного принтера, когда известен результат сочетания красок. CSS-процессоры могут приблизить цвет для других носителей, но без точной колориметрии вывода результат, скорее всего, будет отличаться от печати. Объявление `@color-profile` для `device-cmyk` может задать точный цветовой профиль преобразования.

## Синтаксис

```css
device-cmyk(0 81% 81% 30%);
device-cmyk(none 0.81 0.81 0.3);
device-cmyk(0 81% 81% 30% / 0.5);
```

### Значения

Запись: `device-cmyk(C M Y K[ / A])`.

`C`, `M`, `Y`, `K`

: Каждое значение — `number` от `0` до `1`, `percentage` от `0%` до `100%` или ключевое слово `none`. Это компоненты cyan, magenta, yellow и black.

`A`

: Необязательная прозрачность `<alpha-value>`: `0` соответствует полной прозрачности, `1` — полной непрозрачности. Ключевое слово `none` явно задаёт отсутствие канала альфа.

## Спецификации

-   [CSS Color Module Level 5](https://drafts.csswg.org/css-color-5/#device-cmyk)

## Поддержка браузерами

Данные о поддержке смотрите в MDN. На момент подготовки статьи MDN указывает, что функцию не поддерживает ни один браузер.

## Пример

=== "HTML"

    ```html
    <div class="swatch">device-cmyk(0 81% 81% 30%)</div>
    ```

=== "CSS"

    ```css
    .swatch {
    	padding: 1rem;
    	color: white;
    	font-family: sans-serif;
    	background: device-cmyk(0 81% 81% 30%);
    }
    ```

Цвет задан компонентами CMYK для вывода на конкретное устройство печати.

## Ссылки

-   Функция [`device-cmyk()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/device-cmyk) <sup><small>MDN</small></sup>
-   [`@page`](page.md)
-   [`color`](color.md)
