---
description: Функция dynamic-range-limit-mix() создаёт пользовательский предел максимальной яркости, смешивая ключевые слова dynamic-range-limit.
---

# dynamic-range-limit-mix()

Функция **`dynamic-range-limit-mix()`** создаёт пользовательский предел максимальной яркости, смешивая ключевые слова `dynamic-range-limit` в заданных долях. Функция экспериментальная.

## Синтаксис

```css
dynamic-range-limit-mix(standard 70%, no-limit 30%);
dynamic-range-limit-mix(no-limit 10%, constrained 20%);
dynamic-range-limit-mix(no-limit 30%, constrained 30%, standard 30%);
dynamic-range-limit-mix(
	no-limit 20%,
	dynamic-range-limit-mix(standard 25%, constrained 75%) 20%
);
```

### Значения

`dynamic-range-limit` `<percentage>`

: Пара из значения `dynamic-range-limit` (в том числе другой функции `dynamic-range-limit-mix()`) и `<percentage>` от `0%` до `100%`. Процент задаёт долю ключевого слова в пользовательском пределе. Функция принимает две или больше таких пар.

### Возвращаемое значение

Пользовательский предел максимальной яркости, выраженный числом фотографических ступеней выше опорного белого HDR. Из соображений конфиденциальности фактический вычисленный результат не раскрывается.

## Описание

Свойство [`dynamic-range-limit`](dynamic-range-limit.md) управляет яркостью содержимого HDR. Функцию `dynamic-range-limit-mix()` можно указать как значение этого свойства.

Если сумма процентов равна `100%`, доли используются как есть. Если сумма отличается от `100%`, проценты нормализуются пропорционально. Если одно ключевое слово указано несколько раз, его проценты складываются.

Если процент меньше `0%` или больше `100%`, функция и связанное значение `dynamic-range-limit` недопустимы. Если ключевое слово повторяется и суммарный процент больше `100%`, значение допустимо, и применяются правила нормализации.

Вложенные вызовы `dynamic-range-limit-mix()` считаются отдельно, затем складываются и при необходимости нормализуются.

## Спецификации

-   [CSS Color HDR Module Level 1](https://drafts.csswg.org/css-color-hdr/#funcdef-dynamic-range-limit-mix)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.dynamic-range-limit-mix"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <img src="my-hdr-image.jpg" alt="HDR-изображение" />
    ```

=== "CSS"

    ```css
    img {
    	dynamic-range-limit: dynamic-range-limit-mix(standard 70%, no-limit 30%);
    }
    ```

Смесь `standard 70%` и `no-limit 30%` задаёт предел яркости чуть выше опорного белого HDR.

## Ссылки

-   Функция [`dynamic-range-limit-mix()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/dynamic-range-limit-mix) <sup><small>MDN</small></sup>
-   [`dynamic-range-limit`](dynamic-range-limit.md)
