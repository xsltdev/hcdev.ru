---
description: Свойство interest-delay-start задаёт задержку между проявлением интереса к элементу-инициатору и событием interest.
---

# interest-delay-start

Свойство **`interest-delay-start`** задаёт задержку между проявлением интереса к элементу-инициатору и событием `interest`. Свойство экспериментальное.

Свойства `interest-delay-start` и [`interest-delay-end`](interest-delay-end.md) можно задать сокращением [`interest-delay`](interest-delay.md).

## Синтаксис

```css
/* Ключевое слово или своя задержка */
interest-delay-start: normal;
interest-delay-start: 2s;
interest-delay-start: 250ms;

/* Общие значения */
interest-delay-start: inherit;
interest-delay-start: initial;
interest-delay-start: revert;
interest-delay-start: revert-layer;
interest-delay-start: unset;
```

### Значения

`normal`

: Задержка равна значению браузера по умолчанию. Это начальное значение.

`<time>`

: Задержка заданной длительности. Значение должно быть положительным, иначе свойство становится недопустимым.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui-4/#propdef-interest-delay-start)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.interest-delay-start"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button interestfor="mypopover">Кнопка</button>
    <p id="mypopover" popover>Подсказка при наведении</p>
    <form>
    	<input type="checkbox" id="apply-delay" />
    	<label for="apply-delay">
    		Применить <code>interest-delay-start</code> со значением <code>2s</code>
    	</label>
    </form>
    ```

=== "CSS"

    ```css
    .delay {
    	interest-delay-start: 2s;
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

После включения флажка подсказка появляется через `2s` после проявления интереса. Задержка скрытия не меняется.

После первого проявления интереса удобно убрать задержку у соседних инициаторов:

```css
button {
	interest-delay-start: 1s;
}

.container:has(button:interest-source) button {
	interest-delay-start: 0s;
}
```

## Ссылки

-   Свойство [`interest-delay-start`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interest-delay-start) <sup><small>MDN</small></sup>
-   [`interest-delay-end`](interest-delay-end.md)
-   [`interest-delay`](interest-delay.md)
-   [`:has()`](has.md)
