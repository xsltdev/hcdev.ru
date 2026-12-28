---
description: Свойство flex-line-count задаёт минимальное число flex-линий, по которым балансируются элементы при переносе с ключевым словом balance.
---

# flex-line-count

Свойство **`flex-line-count`** задаёт минимальное число flex-линий, по которым балансируются flex-элементы, если у контейнера в `flex-wrap` или `flex-flow` указано ключевое слово `balance`. Свойство экспериментальное.

## Синтаксис

```css
/* Целые значения */
flex-line-count: 1;
flex-line-count: 3;
flex-line-count: 12;

/* Общие значения */
flex-line-count: inherit;
flex-line-count: initial;
flex-line-count: revert;
flex-line-count: revert-layer;
flex-line-count: unset;
```

### Значения

`integer`

: Положительное целое — минимальное число flex-линий, по которым распределяются сбалансированные перенесённые элементы. Значение по умолчанию — `1`.

## Описание

Свойство действует в контейнерах с переносом и балансировкой: когда `flex-wrap` или `flex-flow` содержит `balance` вместе с `wrap` или `wrap-reverse`.

Типичный случай — две или больше сбалансированных колонок независимо от числа пунктов списка. Фиксированная `height` или `max-height` здесь неудобна: объём содержимого заранее неизвестен.

Если `balance` не задан или элементы не переносятся на несколько линий, `flex-line-count` не действует. Если значение не меньше числа flex-элементов, на каждой линии окажется по одному элементу.

## Спецификации

-   [CSS Flexible Box Layout Module Level 2](https://drafts.csswg.org/css-flexbox-2/#flex-line-count-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.flex-line-count"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ol>
    	<li>Тихий картограф, издательство Meridian House, 12 марта 2014.</li>
    	<li>Эхо залежного поля, издательство Northbridge Press, 4 июля 2009.</li>
    	<li>Книга мелких сожалений, издательство Ashwood &amp; Kline, 21 ноября 2017.</li>
    	<li>Тень дочери часовщика, издательство Hollow Pine, 8 февраля 2011.</li>
    	<li>Соль и сигнал, издательство Redcliffe Editions, 30 сентября 2019.</li>
    	<li>Под чужим небом, издательство Fenwick &amp; Marsh, 16 мая 2006.</li>
    </ol>
    ```

=== "CSS"

    ```css
    ol {
    	display: flex;
    	gap: 10px 40px;
    	flex-flow: column balance;
    	flex-line-count: 2;
    }
    ```

Даже без фиксированной высоты список всегда раскладывается на две сбалансированные колонки.

## Ссылки

-   Свойство [`flex-line-count`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-line-count) <sup><small>MDN</small></sup>
-   [`flex-wrap`](flex-wrap.md)
-   [`flex-flow`](flex-flow.md)
