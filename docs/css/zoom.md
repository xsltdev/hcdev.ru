---
description: Свойство zoom управляет уровнем увеличения элемента и может влиять на раскладку страницы.
---

# zoom

Свойство **`zoom`** управляет уровнем увеличения элемента. В качестве альтернативы можно использовать `transform: scale()`.

Свойство `zoom` масштабирует целевой элемент, что может повлиять на раскладку страницы. При масштабировании увеличенный элемент масштабируется от верха и центра при режиме письма по умолчанию.

Элемент, масштабированный через `scale()`, не вызывает пересчёт раскладки и не сдвигает другие элементы на странице. Если `scale()` делает содержимое больше контейнера, вступает в силу [`overflow`](overflow.md). Кроме того, элементы, изменённые через `scale()`, по умолчанию преобразуются от центра; это можно изменить свойством [`transform-origin`](transform-origin.md).

## Синтаксис

```css
/* Значения <percentage> */
zoom: 50%;
zoom: 200%;

/* Значения <number> */
zoom: 1.1;
zoom: 0.7;

/* Нестандартные ключевые слова */
zoom: normal;
zoom: reset;

/* Общие значения */
zoom: inherit;
zoom: initial;
zoom: revert;
zoom: revert-layer;
zoom: unset;
```

### Значения

`<percentage>`

: Коэффициент увеличения. `100%` эквивалентно `normal`. Значения больше `100%` увеличивают элемент. Значения меньше `100%` уменьшают его.

`<number>`

: Коэффициент увеличения. Эквивалентен соответствующему проценту (`1.0` = `100%` = `normal`). Значения больше `1.0` увеличивают элемент. Значения меньше `1.0` уменьшают его.

Два нестандартных ключевых слова не рекомендуются. Проверьте данные о поддержке браузерами:

`normal`

: Отрисовывает элемент в обычном размере; равно `zoom: 1`. Вместо него используйте общее ключевое слово `unset`.

`reset`

: Сбрасывает значение к `zoom: 1` и не даёт элементу увеличиваться или уменьшаться, если пользователь применяет к документу масштабирование без жеста щипка (например, сочетаниями клавиш Ctrl+- или Ctrl++).

## Спецификации

-   [CSS Viewport Module Level 1](https://drafts.csswg.org/css-viewport/#zoom-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.zoom"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="small">Small</p>
    <p class="normal">Normal</p>
    <p class="big">Big</p>
    ```

=== "CSS"

    ```css
    body {
    	display: flex;
    	align-items: center;
    	justify-content: space-around;
    	height: 100vh;
    }

    .small {
    	zoom: 75%;
    }

    .normal {
    	zoom: normal;
    }

    .big {
    	zoom: 2.5;
    }

    p:hover {
    	zoom: unset;
    }
    ```

Абзацы масштабируются разными значениями `zoom`. При наведении значение `zoom` сбрасывается через `unset`.

## Ссылки

-   Свойство [`zoom`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/zoom) <sup><small>MDN</small></sup>
-   [`transform`](transform.md)
-   [`scale`](scale.md)
-   [`transform-origin`](transform-origin.md)
-   [`overflow`](overflow.md)
