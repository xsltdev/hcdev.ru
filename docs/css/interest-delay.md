---
description: Сокращённое свойство interest-delay задаёт задержку до показа интереса к элементу-инициатору и до потери интереса.
---

# interest-delay

Сокращённое свойство **`interest-delay`** задаёт задержку между проявлением интереса к элементу-инициатору и событием `interest`, а также задержку между потерей интереса и событием `loseinterest`. Свойство экспериментальное.

Это сокращение для [`interest-delay-start`](interest-delay-start.md) и [`interest-delay-end`](interest-delay-end.md).

## Синтаксис

```css
/* Одно значение */
interest-delay: normal;
interest-delay: 2s;
interest-delay: 250ms;

/* Два значения */
interest-delay: 1s normal;
interest-delay: 0s 500ms;

/* Общие значения */
interest-delay: inherit;
interest-delay: initial;
interest-delay: revert;
interest-delay: revert-layer;
interest-delay: unset;
```

### Значения

Свойство принимает одно или два значения. Первое задаёт задержку до проявления интереса (`interest-delay-start`); второе, если указано, — задержку до потери интереса (`interest-delay-end`). Каждое значение — ключевое слово `normal` или `<time>`:

`normal`

: Задержка равна значению браузера по умолчанию. Это начальное значение.

`<time>`

: Задержка заданной длительности. Значение должно быть положительным, иначе свойство становится недопустимым.

## Описание

Элемент управления, например `<a>` или [`<button>`](../html/button.md), можно сделать инициатором интереса атрибутом `interestfor`. Его значение — `id` целевого элемента. Когда пользователь проявляет интерес (наводит указатель или ставит фокус), целевой элемент реагирует. Частый случай — показ всплывающего окна при наведении или фокусе. Когда интерес пропадает, эффект прекращается.

Эффект не начинается и не заканчивается сразу: браузер добавляет короткую задержку. Это не даёт всплывающим подсказкам появляться мгновенно при наведении на ссылку.

Если указано одно значение, оно применяется и к `interest-delay-start`, и к `interest-delay-end`. Если указаны два значения, первое задаёт `interest-delay-start`, второе — `interest-delay-end`.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui-4/#propdef-interest-delay)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.interest-delay"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <button interestfor="mypopover">Кнопка</button>
    <p id="mypopover" popover>Подсказка при наведении</p>
    <form>
    	<input type="checkbox" id="apply-delay" />
    	<label for="apply-delay">
    		Применить <code>interest-delay</code> со значением <code>1s 2s</code>
    	</label>
    </form>
    ```

=== "CSS"

    ```css
    .delay {
    	interest-delay: 1s 2s;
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

По умолчанию всплывающее окно появляется и скрывается после короткой задержки. После включения флажка оно появляется через `1s` и скрывается через `2s`.

## Ссылки

-   Свойство [`interest-delay`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interest-delay) <sup><small>MDN</small></sup>
-   [`interest-delay-start`](interest-delay-start.md)
-   [`interest-delay-end`](interest-delay-end.md)
-   [`<button>`](../html/button.md)
