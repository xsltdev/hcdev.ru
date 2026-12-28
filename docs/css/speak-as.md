---
description: Свойство speak-as задаёт, как HTML-содержимое произносится речевыми технологиями, например программами экранного доступа.
---

# speak-as

Свойство **`speak-as`** задаёт, как HTML-содержимое произносится. От одного до трёх ключевых слов определяют способ, которым элементы и текст озвучивают речевые технологии, например программы экранного доступа и цифровые ассистенты. Свойство экспериментальное, поддержка ограничена и различается между программами.

Свойство применяется ко всему содержимому, включая псевдоэлементы, кроме псевдоэлементов `::marker`, созданных правилом `@counter-style` с дескриптором `speak-as`: этот дескриптор имеет приоритет над унаследованным значением свойства `speak-as`.

## Синтаксис

```css
/* Одно значение */
speak-as: normal;
speak-as: spell-out;
speak-as: literal-punctuation;
speak-as: digits;
speak-as: no-punctuation;

/* Несколько значений */
speak-as: spell-out literal-punctuation;
speak-as: spell-out no-punctuation;
speak-as: digits literal-punctuation;
speak-as: digits no-punctuation;
speak-as: spell-out digits literal-punctuation;
speak-as: spell-out digits no-punctuation;
```

### Значения

`normal`

: Обычные правила произношения, знаки препинания заменяются паузами. Например, «Hello, world!» произносится как «Hello (пауза) world (пауза)». Это значение по умолчанию.

`spell-out`

: Содержимое произносится по буквам. Например, «role» произносится как «r» «o» «l» «e».

`literal-punctuation`

: Знаки препинания произносятся буквально. Например, «Hello, world!» произносится как «Hello comma world exclamation mark.»

`digits`

: Числа произносятся по цифрам. Например, «31» произносится как «three one».

`no-punctuation`

: Содержимое произносится обычно, без знаков препинания. Например, «Hello, world!» произносится как «Hello» «world».

!!!note "Примечание"

	Поддержка `speak-as` ограничена и реализована неодинаково в разных вспомогательных технологиях. Не полагайтесь только на это свойство, если от произношения зависит критически важная информация.

## Спецификации

-   [CSS Speech Module Level 1](https://drafts.csswg.org/css-speech-1/#speaking-props-speak-as)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.speak-as"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="normal">Hello, world! I'm 25.</p>
    <p class="spell-out">Hello, world! I'm 25.</p>
    <p class="literal-punctuation">Hello, world! I'm 25.</p>
    <p class="no-punctuation">Hello, world! I'm 25.</p>
    <p class="digits">Hello, world! I'm 25.</p>
    <p class="multi">Hello, world! I'm 25.</p>
    ```

=== "CSS"

    ```css
    .normal {
    	speak-as: normal;
    }

    .spell-out {
    	speak-as: spell-out;
    }

    .literal-punctuation {
    	speak-as: literal-punctuation;
    }

    .no-punctuation {
    	speak-as: no-punctuation;
    }

    .digits {
    	speak-as: digits;
    }

    .multi {
    	speak-as: literal-punctuation digits;
    }
    ```

## Ссылки

-   Свойство [`speak-as`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/speak-as) <sup><small>MDN</small></sup>
-   [`@counter-style`](counter-style.md)
