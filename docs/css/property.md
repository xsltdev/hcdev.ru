---
description: Правило @property явно определяет пользовательские свойства CSS: задаёт проверку типа, значение по умолчанию и наследование.
---

# @property

Правило **`@property`** явно определяет пользовательские свойства CSS: позволяет проверять и ограничивать тип, задавать значение по умолчанию и указывать, наследуется ли свойство.

!!!note "Примечание"

	Метод JavaScript `registerProperty()` эквивалентен правилу `@property`.

## Синтаксис

```css
@property --canBeAnything {
	syntax: "*";
	inherits: true;
}

@property --rotation {
	syntax: "<angle>";
	inherits: false;
	initial-value: 45deg;
}

@property --defaultSize {
	syntax: "<length> | <percentage>";
	inherits: true;
	initial-value: 200px;
}
```

Имя пользовательского свойства — это `dashed-ident`, который начинается с `--` и продолжается пользовательским идентификатором. Имя чувствительно к регистру.

### Дескрипторы

`syntax`

: Строка, которая описывает допустимые типы значений зарегистрированного свойства.

`inherits`

: Логическое значение: наследуется ли зарегистрированное свойство по умолчанию.

`initial-value`

: Начальное значение свойства.

## Описание

Правило `@property` входит в набор API CSS Houdini. Оно позволяет регистрировать пользовательские свойства прямо в таблице стилей, без JavaScript. Корректное правило даёт тот же результат, что вызов `registerProperty()` с эквивалентными параметрами.

Чтобы правило было действительным, должны выполняться условия:

-   В правиле должны быть оба дескриптора `syntax` и `inherits`. Если любого из них нет, всё правило `@property` недействительно и игнорируется.
-   `syntax` может быть именем типа данных, например `<color>`, `<length>` или `<number>`, с множителями `+` для списка через пробел и `#` для списка через запятую, комбинатором `|`, пользовательским идентификатором или универсальным определением `*`. Значение является строкой, поэтому его записывают в кавычках.
-   Дескриптор `initial-value` необязателен, если `syntax` равен `*`. Если `initial-value` обязателен, но пропущен, правило недействительно.
-   Если `syntax` не равен `*`, значение `initial-value` должно быть вычислительно независимым: его можно превратить в вычисленное значение без опоры на другие значения, кроме глобальных определений, не зависящих от CSS. Например, `10px` и `2in` допустимы, а `3em` — нет, потому что `em` зависит от `font-size` родителя.
-   Неизвестные дескрипторы недействительны и игнорируются, но не делают недействительным всё правило.

Если несколько действительных правил `@property` задают одно имя, побеждает последнее в порядке таблицы стилей. Если свойство зарегистрировано и через `@property`, и через `CSS.registerProperty()`, побеждает регистрация из JavaScript.

## Спецификации

-   [CSS Properties and Values API Level 1](https://drafts.css-houdini.org/css-properties-values-api/#at-property-rule)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.property"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>Привет, мир!</p>
    <div class="bar"></div>
    ```

=== "CSS"

    ```css
    @property --myColor {
    	syntax: "<color>";
    	inherits: true;
    	initial-value: rebeccapurple;
    }

    @property --myWidth {
    	syntax: "<length> | <percentage>";
    	inherits: true;
    	initial-value: 200px;
    }

    p {
    	background-color: var(--myColor);
    	width: var(--myWidth);
    	color: white;
    }

    @property --progress {
    	syntax: "<percentage>";
    	inherits: false;
    	initial-value: 25%;
    }

    .bar {
    	display: inline-block;
    	--progress: 25%;
    	width: 100%;
    	height: 5px;
    	background: linear-gradient(
    		to right,
    		#00d230 var(--progress),
    		black var(--progress)
    	);
    	animation: progressAnimation 2.5s ease infinite;
    }

    @keyframes progressAnimation {
    	to {
    		--progress: 100%;
    	}
    }
    ```

Абзац получает ширину `200px`, фиолетовый фон и белый текст. Свойство `--progress` можно анимировать, потому что у него задан тип `<percentage>`: полоса прогресса заполняется за 2,5 секунды.

## Ссылки

-   Правило [`@property`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@property) <sup><small>MDN</small></sup>
-   [`var()`](var.md)
