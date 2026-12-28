---
description: Функция type() задаёт тип данных для attr() и для параметров и результата пользовательских функций @function.
---

# type()

Функция **`type()`** позволяет указать конкретный тип данных. Её используют следующие возможности CSS:

-   функция [`attr()`](attr.md), чтобы задать тип, в который нужно разобрать значение атрибута;
-   правило [`@function`](function-at-rule.md), чтобы задать допустимые типы параметров и результата пользовательской функции CSS.

!!!note "Примечание"

	Дескриптор `syntax` правила [`@property`](property.md) использует тот же синтаксис `<syntax>` для допустимых типов зарегистрированных пользовательских свойств, но всегда в виде строки.

## Синтаксис

```css
/* Одно значение */
type(<color>)
type(auto)

/* Комбинатор "|" для нескольких типов */
type(<length> | <percentage>)

/* Список значений через пробел */
type(<color>+)

/* Список значений через запятую */
type(<length>#)

/* Несколько ключевых слов */
type(red | blue | green)

/* Тип данных и ключевое слово */
type(<percentage> | auto)

/* Универсальный синтаксис */
type(*)
```

### Значения

Параметр `<syntax>` задаёт тип данных и может иметь такие формы:

`<ident>`

: Ключевое слово CSS без угловых скобок.

`<syntax-type>`

: Имя типа в угловых скобках. Поддерживаются `<angle>`, `<color>`, `<custom-ident>`, `<image>`, `<integer>`, `<length>`, `<length-percentage>`, `<number>`, `<percentage>`, `<resolution>`, `<string>`, `<time>`, `<transform-function>`, `<transform-list>` и `<url>`. Тип `<transform-list>` эквивалентен `"<transform-function>+"` и не может сопровождаться токенами `+` или `#`.

`*`

: Универсальный синтаксис.

Типы можно комбинировать токенами:

`+`

: Ожидается список значений через пробел.

`#`

: Ожидается список значений через запятую.

`|`

: Разделитель нескольких значений или комбинации `<ident>` и `<syntax-type>`.

### Возвращаемое значение

Определение типа данных.

## Описание

Функцию `type()` используют, когда нужно задать тип данных. Её можно считать подмножеством общего синтаксиса определения значений CSS.

Чаще всего `type()` задаёт один тип. Например, `attr()` может взять цвет из атрибута:

```css
background-color: attr(data-background type(<color>), red);
```

Можно потребовать точное ключевое слово, например `type(blue)`, но это сильно ограничивает допустимые значения.

`type(*)` разрешает любое допустимое значение CSS. Универсальный синтаксис нельзя умножать и комбинировать с другими компонентами.

### Несколько допустимых типов

Токен `|` задаёт набор допустимых типов, ключевых слов или их комбинации:

-   `type(<length> | <percentage>)`
-   `type(red | green)`
-   `type(<length> | auto)`

В правиле `@function` можно опустить `type()` и указать одно значение напрямую, если задан только один тип или ключевое слово. Для `attr()` так сделать нельзя.

### Списки типов

Токены `+` и `#` после `<syntax-type>` означают список через пробел или через запятую. Например, `<color>+` ожидает `red blue #a60000 rgb(234 45 100)`, а `<length>#` — `30px, 1em, 15vw`.

## Спецификации

-   [CSS Mixins Module Level 1](https://drafts.csswg.org/css-mixins-1/#funcdef-function-type)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.type"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section>Что ты скажешь?</section>
    ```

=== "CSS"

    ```css
    @function --combine-strings(--strings type(<string>+)) {
    	result: var(--strings) " ❤️";
    }

    section {
    	font-family: system-ui;
    	background-color: lime;
    	padding: 20px;
    }

    section::after {
    	content: --combine-strings("hello" "goodbye");
    }
    ```

Пользовательская функция `--combine-strings()` принимает один или несколько строк через пробел и возвращает их с пробелом и эмодзи сердца в конце.

## Ссылки

-   Функция [`type()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/type) <sup><small>MDN</small></sup>
-   [`@function`](function-at-rule.md)
-   [`attr()`](attr.md)
-   [`@property`](property.md)
