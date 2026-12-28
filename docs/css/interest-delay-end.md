---
description: Свойство interest-delay-end задаёт задержку между потерей интереса к элементу-инициатору и событием loseinterest.
---

# interest-delay-end

Свойство **`interest-delay-end`** задаёт задержку между потерей интереса к элементу-инициатору и событием `loseinterest`. Свойство экспериментальное.

Свойства `interest-delay-end` и [`interest-delay-start`](interest-delay-start.md) можно задать сокращением [`interest-delay`](interest-delay.md).

## Синтаксис

```css
/* Ключевое слово или своя задержка */
interest-delay-end: normal;
interest-delay-end: 2s;
interest-delay-end: 250ms;

/* Общие значения */
interest-delay-end: inherit;
interest-delay-end: initial;
interest-delay-end: revert;
interest-delay-end: revert-layer;
interest-delay-end: unset;
```

### Значения

`normal`

: Задержка равна значению браузера по умолчанию. Это начальное значение.

`<time>`

: Задержка заданной длительности. Значение должно быть положительным, иначе свойство становится недопустимым.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui-4/#propdef-interest-delay-end)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.interest-delay-end"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button interestfor="mypopover">Кнопка</button>
    <p id="mypopover" popover>Подсказка при наведении</p>
    <form>
    	<input type="checkbox" id="apply-delay" />
    	<label for="apply-delay">
    		Применить <code>interest-delay-end</code> со значением <code>2s</code>
    	</label>
    </form>
    ```

=== "CSS"

    ```css
    .delay {
    	interest-delay-end: 2s;
    }
    ```

=== "JavaScript"

    ```js
    const btn = document.querySelector("button");
    const checkbox = document.querySelector("input");
    checkbox.addEventListener("change", () => {
    	btn.classList.toggle("delay");
    });
    ```

Задержка появления подсказки не меняется, а скрытие после потери интереса увеличивается до `2s`.

## Ссылки

-   Свойство [`interest-delay-end`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interest-delay-end) <sup><small>MDN</small></sup>
-   [`interest-delay-start`](interest-delay-start.md)
-   [`interest-delay`](interest-delay.md)
