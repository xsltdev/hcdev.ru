---
description: Правило @function определяет пользовательские функции CSS, которые затем можно вызывать синтаксисом dashed-function в любом значении свойства.
---

# @function

Правило **`@function`** позволяет определять пользовательские функции CSS. После определения функцию можно вызвать синтаксисом `<dashed-function>`, например `--my-function(30px, 3)`, в любом значении свойства.

## Синтаксис

```css
@function --function-name(<function-parameter>#?) [returns <css-type>]? {
	<declaration-rule-list>
}

<function-parameter> = --param-name <css-type>? [ : <default-value> ]?
```

### Значения

`--function-name`

: Имя функции: `dashed-ident`, который начинается с `--` и продолжается пользовательским идентификатором. Имя чувствительно к регистру.

`<function-parameter>#?`

: Ноль или несколько параметров через запятую. Каждый параметр состоит из:

-   `--param-name` — имя пользовательского свойства, локального для тела функции;
-   `<css-type>` — тип данных CSS или функция `type()`. Если тип не указан, допустим любой тип, как при `type(*)`;
-   `<default-value>` — значение по умолчанию после двоеточия, если аргумент не передан. Оно должно быть допустимо для указанного типа.

`[returns <css-type>]?`

: Тип возвращаемого значения после ключевого слова `returns`. Если тип не указан, допустим любой тип, как при `returns type(*)`. Функция будет недействительной, если возвращаемый тип не совпадает с типом дескриптора `result`.

`<declaration-rule-list>`

: Объявления или at-правила, которые составляют тело функции. Среди них могут быть локальные пользовательские свойства и дескриптор `result`.

### Дескрипторы

`result`

: Допустимое значение свойства, которое возвращает пользовательская функция. Выражение вычисляется, и результат возвращается.

## Описание

Пользовательские функции CSS задают повторно используемую логику и возвращают разные значения в зависимости от параметров и тела функции.

```css
@function --transparent(--color, --alpha) {
	result: oklch(from var(--color) l c h / var(--alpha));
}

section {
	--base-color: #faa6ff;
	background-color: --transparent(var(--base-color), 0.8);
}
```

Функция `--transparent` принимает параметры `--color` и `--alpha`. Дескриптор `result` через относительный синтаксис цвета превращает входной цвет в цвет [`oklch()`](oklch.md) с заданной прозрачностью.

!!!note "Примечание"

	Если нескольким функциям дано одно имя, побеждает функция из более сильного каскадного слоя [`@layer`](layer.md). Если все они в одном слое, побеждает функция, объявленная последней.

Типы параметров и возвращаемого значения можно указать явно:

```css
@function --transparent(--color <color>, --alpha <number>) returns <color> {
	result: oklch(from var(--color) l c h / var(--alpha));
}
```

Если передать `--alpha` как `50%`, значение станет недействительным на этапе вычисленного значения, и `background-color` получит `transparent`. Несколько допустимых типов задают функцией `type()` и символом `|`:

```css
@function --transparent(--color <color>, --alpha type(<number> | <percentage>))
	returns <color> {
	result: oklch(from var(--color) l c h / var(--alpha));
}
```

Значение по умолчанию указывают после двоеточия:

```css
@function --transparent(--color <color>, --alpha <number>: 0.8) returns <color> {
	result: oklch(from var(--color) l c h / var(--alpha));
}
```

!!!note "Примечание"

	Если передан недопустимый аргумент, а у параметра задано значение по умолчанию, недопустимое значение игнорируется и используется значение по умолчанию.

Список через запятую при вызове можно обернуть в фигурные скобки, чтобы он не был принят за несколько аргументов:

```css
@function --max-plus-x(--list <length>#, --x <length>) {
	result: calc(max(var(--list)) + var(--x));
}

div {
	width: --max-plus-x({1px, 7px, 2px}, 3px); /* 10px */
}
```

Внутри тела функции можно объявлять локальные пользовательские свойства. Одну пользовательскую функцию можно вызывать из другой; внутренняя функция видит параметры и локальные свойства внешних функций. Также доступны пользовательские свойства элемента, на котором функция вызвана. Параметры перекрывают свойства элемента, а локальные свойства тела функции перекрывают и то и другое.

Сложную логику можно задавать правилами [`@media`](media.md) и функцией [`if()`](if.md). В CSS-функциях нет раннего возврата, как в JavaScript: при конфликте побеждает последнее объявление `result` в исходном порядке.

```css
@function --narrow-wide(--narrow, --wide) {
	result: var(--wide);
	@media (width < 700px) {
		result: var(--narrow);
	}
}

@function --narrow-wide-if(--narrow, --wide) {
	result: if(media(width < 700px): var(--narrow); else: var(--wide));
}
```

## Спецификации

-   [CSS Mixins Module Level 1](https://drafts.csswg.org/css-mixins-1/#function-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.function"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Некоторое содержимое</p>
    ```

=== "CSS"

    ```css
    @function --double(--value) {
    	result: calc(var(--value) * 2);
    }

    p {
    	--base-spacing: 10px;
    	border-radius: var(--base-spacing);
    	padding: --double(var(--base-spacing));
    	width: 50%;
    	background-color: wheat;
    }
    ```

Функция `--double` принимает один параметр любого типа и возвращает удвоенное значение через [`calc()`](calc.md). У абзаца `border-radius` равен `10px`, а `padding` — `20px`.

## Ссылки

-   Правило [`@function`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@function) <sup><small>MDN</small></sup>
-   [`var()`](var.md)
-   [`calc()`](calc.md)
-   [`max()`](max.md)
-   [`oklch()`](oklch.md)
-   [`@layer`](layer.md)
-   [`if()`](if.md)
-   [`@media`](media.md)
