---
description: Функция calc-size() выполняет вычисления над внутренними размерами вроде auto, fit-content и max-content. Функция экспериментальная.
---

# calc-size()

Функция **`calc-size()`** позволяет выполнять вычисления над внутренними размерами, такими как `auto`, `fit-content` и `max-content`. Обычная функция [`calc()`](calc.md) этого не умеет. Функция экспериментальная.

Возвращаемые значения `calc-size()` можно интерполировать, поэтому ключевые слова размера можно использовать в анимациях и переходах. По сути, наличие `calc-size()` в значении свойства применяет `interpolate-size: allow-keywords` к выборке.

Свойство `interpolate-size` наследуется, поэтому его предпочтительнее использовать для анимации внутренних размеров. `calc-size()` стоит применять, только если анимации ещё нужны вычисления.

## Синтаксис

```css
/* Передать значение через calc-size() */
calc-size(auto, size);
calc-size(fit-content, size);

/* Выполнить вычисление */
calc-size(min-content, size + 100px);
calc-size(fit-content, size / 2);

/* Вычисление с функцией */
calc-size(auto, round(up, size, 50px));
```

### Значения

Синтаксис: `calc-size(<calc-size-basis>, <calc-sum>)`.

`<calc-size-basis>`

: Значение, над которым выполняется вычисление. Обычно это внутренний размер: `auto`, `min-content`, `max-content`, `fit-content` или `content` (для контейнеров с `flex-basis`). Также допустимы вложенный `calc-size()`, другое `<calc-sum>` без ключевого слова `size` и ключевое слово `any`.

`<calc-sum>`

: Выражение, которое применяется к базе. Ключевое слово `size` обозначает `<calc-size-basis>`. Допустимы операторы `+`, `-`, `*`, `/` и функции вроде `round()`, `max()` или вложенный `calc-size()`. Итог должен давать `length`.

### Возвращаемое значение

Значение, равное `<calc-size-basis>`, изменённому выражением `<calc-sum>`.

## Описание

В одном вычислении допускается только один внутренний размер. Смешивать разные внутренние размеры, например `max-content - min-content`, нельзя.

`calc-size()` не позволяет анимировать переход между двумя разными внутренними размерами.

## Спецификации

-   [CSS Box Sizing Module Level 4](https://drafts.csswg.org/css-sizing-4/#calc-size)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.calc-size"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section>
    	<h2>Любимая цитата</h2>
    	<p>
    		Мода — это нечто настолько уродливое, что её приходится менять
    		каждые пятнадцать минут.
    	</p>
    </section>
    ```

=== "CSS"

    ```css
    section {
    	display: flex;
    	flex-direction: column;
    	justify-content: center;
    	align-items: center;
    	border: 1px solid black;
    	width: calc-size(fit-content, size + 6rem);
    	height: calc-size(auto, size * 2);
    }
    ```

Ширина равна `fit-content` плюс `6rem`, высота — удвоенному `auto`.

## Ссылки

-   Функция [`calc-size()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/calc-size) <sup><small>MDN</small></sup>
-   [`calc()`](calc.md)
-   [`max()`](max.md)
-   [`fit-content()`](fit-content.md)
-   [`interpolate-size`](interpolate-size.md)
-   [`round()`](round.md)
