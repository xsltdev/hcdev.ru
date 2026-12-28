---
description: Свойство hyphenate-limit-chars задаёт минимальную длину слова для переноса и минимальное число символов до и после дефиса.
---

# hyphenate-limit-chars

Свойство **`hyphenate-limit-chars`** задаёт минимальную длину слова, при которой разрешён перенос, а также минимальное число символов до и после дефиса.

## Синтаксис

```css
/* Числовые значения */
hyphenate-limit-chars: 10 4 4;
hyphenate-limit-chars: 10 4;
hyphenate-limit-chars: 10;

/* Ключевые слова */
hyphenate-limit-chars: auto auto auto;
hyphenate-limit-chars: auto auto;
hyphenate-limit-chars: auto;

/* Смесь чисел и ключевых слов */
hyphenate-limit-chars: 10 auto 4;
hyphenate-limit-chars: 10 auto;
hyphenate-limit-chars: auto 3;

/* Общие значения */
hyphenate-limit-chars: inherit;
hyphenate-limit-chars: initial;
hyphenate-limit-chars: revert;
hyphenate-limit-chars: revert-layer;
hyphenate-limit-chars: unset;
```

### Значения

`integer`

: Минимальная длина слова для переноса, минимальное число символов до дефиса или минимальное число символов после дефиса.

`auto`

: Браузер выбирает подходящие значения для текущей вёрстки. Это значение по умолчанию.

## Описание

Свойство принимает от одного до трёх значений, каждое — `<integer>` или `auto`: минимальная длина слова, минимум символов до дефиса и минимум символов после дефиса.

-   одно значение задаёт минимальную длину слова, а два других становятся `auto`;
-   два значения задают минимальную длину слова и одинаковый минимум символов до и после дефиса;
-   три значения задают все три ограничения по порядку.

Если браузер не может вычислить лучшие значения для `auto`, используются такие значения по умолчанию: длина слова `5`, символов до дефиса `2`, после дефиса `2`.

Если слово слишком короткое для ограничений, оно не переносится. Например, при `hyphenate-limit-chars: auto 3 4` слова короче 7 символов никогда не переносятся.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-hyphenate-limit-chars)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.hyphenate-limit-chars"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	<p id="ex1">juxtaposition and acknowledgement</p>
    	<p id="ex2">juxtaposition and acknowledgement</p>
    	<p id="ex3">juxtaposition and acknowledgement</p>
    	<p id="ex4">juxtaposition and acknowledgement</p>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	display: grid;
    	grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    }

    p {
    	margin: 1rem;
    	width: 120px;
    	border: 2px dashed #999999;
    	font-size: 1.5rem;
    	hyphens: auto;
    }

    #ex2 {
    	hyphenate-limit-chars: 14;
    }

    #ex3 {
    	hyphenate-limit-chars: 5 9 2;
    }

    #ex4 {
    	hyphenate-limit-chars: 5 2 7;
    }
    ```

Во втором блоке `juxtaposition` не переносится, потому что в слове 13 символов. В третьем `acknowledgement` переносится как `acknowledge-ment`. В четвёртом `juxtaposition` переносится как `juxta-position`.

## Ссылки

-   Свойство [`hyphenate-limit-chars`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/hyphenate-limit-chars) <sup><small>MDN</small></sup>
-   [`hyphens`](hyphens.md)
-   [`hyphenate-limit-lines`](hyphenate-limit-lines.md)
-   [`hyphenate-character`](hyphenate-character.md)
