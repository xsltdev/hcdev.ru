---
description: Экспериментальная функция random-item() случайно выбирает одно значение из списка и подставляет его в значение свойства.
---

# random-item()

Функция **`random-item()`** случайно выбирает одно значение из списка и использует его в значении свойства. Функция экспериментальная.

## Синтаксис

```css
/* Базовое использование */
random-item(auto, red, green, blue)
random-item(auto, 1px, 5px, 10px)
random-item(auto, 1px solid black, 3px dashed red)

/* С пользовательским <random-key> */
random-item(--my-key, red, green, blue)
random-item(fixed 0.5, red, green, blue)

/* С областью действия */
random-item(element-scoped, red, green, blue)
random-item(property-scoped, red, green, blue)
random-item(property-index-scoped, red, green, blue)
random-item(--my-key element-scoped, red, green, blue)

/* Элементы со запятыми */
random-item(--my-key, {Times, serif}, sans-serif, monospace)
random-item(--my-key, {Times, serif}, {Arial, sans-serif})
```

### Значения

Функция `random-item(<random-key>, <items>)` принимает следующие параметры.

`random-key`

: Определяет, какие функции в документе разделяют одно случайное базовое значение. Задаётся как `auto`, `<dashed-ident>`, одно из ключевых слов области `element-scoped`, `property-scoped` или `property-index-scoped` (можно сочетать с `<dashed-ident>`) либо `fixed <number>`.

`<items>`

: Список из одного или нескольких значений через запятую. Каждый элемент должен быть допустимым значением в месте использования функции.

!!!note "Примечание"

	Если элемент содержит запятую (`,`), заключите его в фигурные скобки. Например, `{Times, serif}` — один элемент со значением `Times, serif`, а не два элемента `Times` и `serif`.

### Возвращаемое значение

Один элемент, случайно выбранный из списка.

## Описание

`random-item()` добавляет разнообразие без JavaScript: автор задаёт список допустимых значений, а браузер выбирает одно. Например, можно дать каждой карточке случайный акцентный цвет или случайное имя анимации.

Первый параметр — `<random-key>`. Он обязателен и должен стоять первым. Этим `random-item()` отличается от [`random()`](random.md), где `<random-key>` необязателен. Элементы списка могут быть любыми значениями, в том числе похожими на `<random-key>`, например `dashed-ident`. Без обязательного ключа браузер не отличил бы ключ от элемента списка.

Второй параметр — список через запятую. В зависимости от контекста допустимым значением может быть функция [`var()`](var.md), список через пробел или даже пустое значение. Каждый элемент выбирается с одинаковой вероятностью.

### Подстановка

`random-item()` работает как `var()`: выбранный элемент подставляется до проверки значения свойства.

-   Объявление с `random-item()` действительно, если сама функция записана правильно. Браузер не проверяет, подходят ли элементы свойству и является ли первый аргумент допустимым `<random-key>`.
-   Элемент выбирается при вычислении значения. Наследуется выбранный элемент, а не функция `random-item()`, поэтому дочерние элементы получают то же значение, что и родитель.
-   Если выбранный элемент недопустим для свойства или первый аргумент не является допустимым `<random-key>`, объявление становится недействительным на этапе вычисленного значения. В отличие от обычного недействительного объявления, оно не отбрасывается в пользу других: свойство получает унаследованное значение, если оно наследуется, иначе начальное.

### Общие случайные выборы

`random-key` определяет, какие случайные функции разделяют базовое значение. Если две функции `random-item()` разделяют базовое значение и содержат одинаковое число элементов, они всегда выбирают элемент с одной и той же позиции.

Функции `random-item()` и `random()` с одним и тем же `<random-key>` тоже разделяют базовое значение.

## Спецификации

-   [CSS Values and Units Module Level 5](https://drafts.csswg.org/css-values-5/#funcdef-random-item)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.random-item"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>Яблоки</li>
    	<li>Бананы</li>
    	<li>Вишня</li>
    	<li>Финики</li>
    	<li>Бузина</li>
    	<li>Инжир</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: flex;
    	flex-wrap: wrap;
    	gap: 1rem;
    	padding: 0;
    	list-style: none;
    }

    li {
    	padding: 1rem;
    	font-size: 1.25rem;
    	background-color: random-item(auto, lightpink, khaki, lightgreen, lightblue);
    }
    ```

Ключевое слово `auto` даёт каждому [`<li>`](../html/li.md) свой цвет. Перезагрузите страницу, чтобы увидеть другую комбинацию.

Чтобы согласовать фон и рамку, используйте один `<random-key>` в нескольких вызовах:

```css
li {
	padding: 1rem;
	font-size: 1.25rem;
	border: 4px solid;
	background-color: random-item(
		--theme element-scoped,
		lightpink,
		khaki,
		lightblue
	);
	border-color: random-item(
		--theme element-scoped,
		deeppink,
		goldenrod,
		royalblue
	);
}
```

Имя `--theme` связывает свойства общим базовым значением, а `element-scoped` даёт каждому элементу своё. Если списки одной длины, цвет фона и рамки выбираются с одной позиции.

## Ссылки

-   Функция [`random-item()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/random-item) <sup><small>MDN</small></sup>
-   [`random()`](random.md)
-   [`var()`](var.md)
