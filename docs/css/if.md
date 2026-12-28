---
description: Функция if() задаёт разные значения свойства в зависимости от style query, media query или feature query.
---

# if()

Функция **`if()`** позволяет задавать разные значения свойства в зависимости от результата условной проверки. Проверка может опираться на style query, media query или feature query.

## Синтаксис

```css
/* Одна проверка */
if(style(--scheme: dark): #eeeeee;);
if(media(print): black;);
if(media(width > 700px): 0 auto;);
if(supports(color: lch(7.1% 60.23 300.16)): lch(7.1% 60.23 300.16););

/* Проверка с else */
if(style(--size: "2xl"): 1em; else: 0.25em;);
if(media(print): white; else: black;);

/* Несколько проверок */
if(
	style(--scheme: ice): linear-gradient(#caf0f8, white, #caf0f8);
	style(--scheme: fire): linear-gradient(#ffc971, white, #ffc971);
	else: none;
);
```

### Значения

Параметр — список ветвей `<if-branch>`, разделённых точкой с запятой. Каждая ветвь — условие и значение:

`<if-condition>`

: Проверка `<if-test>` или ключевое слово `else`, которое всегда истинно.

`<if-test>`

: Style query, media query или feature query.

`<value>`

: Значение свойства.

### Возвращаемое значение

Значение или guaranteed-invalid.

## Описание

Условия вычисляются по порядку. Возвращается значение первой истинной ветви. Если ни одно условие не истинно, функция возвращает guaranteed-invalid. Это значение ведёт себя как недопустимое, если у объявления есть запасной вариант, например пользовательское свойство или функция [`anchor()`](anchor.md).

!!!warning "Предупреждение"

	Между `if` и открывающей скобкой не должно быть пробела. Иначе всё объявление недопустимо.

Каждое условие отделяется от значения двоеточием, ветви — точкой с запятой. Точка с запятой после последней ветви необязательна.

В style query внутри `if()` сейчас поддерживаются пользовательские свойства, а не обычные свойства CSS. Функцию можно вкладывать в другую `if()` и в `calc()`. Для браузеров без поддержки нужен явный запасной вариант: сначала обычное объявление, затем объявление с `if()`.

В feature query можно проверить поддержку цвета. Например, `supports(color: lch(75% 0 0))` возвращает цвет `lch()`, а ветвь `else` — цвет [`rgb()`](rgb.md).

## Спецификации

-   [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5/#if-notation)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.if"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section style="--show-apple: true">
    	<article><h2>Первая статья</h2></article>
    	<article><h2>Вторая статья</h2></article>
    </section>
    ```

=== "CSS"

    ```css
    section {
    	display: flex;
    	gap: 16px;
    	flex-direction: if(
    		media(orientation: landscape): row;
    		else: column;
    	);
    }

    h2::before {
    	content: if(
    		style(--show-apple: true): "🍎 ";
    	);
    }

    h2 {
    	color: if(
    		supports(color: lch(29.57% 43.25 344.44)): lch(29.57% 43.25 344.44);
    		else: #792359;
    	);
    }
    ```

Направление flex зависит от ориентации экрана, эмодзи появляется при `--show-apple: true`, а цвет заголовка выбирается по поддержке `lch()`.

## Ссылки

-   Функция [`if()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/if) <sup><small>MDN</small></sup>
-   [`calc()`](calc.md)
-   [`lch()`](lch.md)
-   [`linear-gradient()`](linear-gradient.md)
-   [`anchor()`](anchor.md)
-   [`rgb()`](rgb.md)
