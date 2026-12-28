---
description: Свойство white-space-collapse управляет тем, как схлопываются пробельные символы внутри элемента.
---

# white-space-collapse

Свойство **`white-space-collapse`** управляет тем, как схлопываются пробельные символы внутри элемента.

!!!note "Примечание"

	Свойства `white-space-collapse` и [`text-wrap-mode`](text-wrap-mode.md) можно задать вместе сокращением [`white-space`](white-space.md).

## Синтаксис

```css
/* Ключевые слова */
white-space-collapse: collapse;
white-space-collapse: preserve;
white-space-collapse: preserve-breaks;
white-space-collapse: preserve-spaces;
white-space-collapse: break-spaces;

/* Общие значения */
white-space-collapse: inherit;
white-space-collapse: initial;
white-space-collapse: revert;
white-space-collapse: revert-layer;
white-space-collapse: unset;
```

Свойство `white-space-collapse` задаётся одним ключевым словом из списка ниже.

### Значения

`collapse`

: Последовательности пробельных символов схлопываются.

`preserve`

: Последовательности пробельных символов и символы разрыва сегмента сохраняются.

`preserve-breaks`

: Последовательности пробельных символов схлопываются, а символы разрыва сегмента сохраняются.

`preserve-spaces`

: Последовательности пробельных символов сохраняются, а табуляции и символы разрыва сегмента преобразуются в пробелы.

`break-spaces`

: Поведение совпадает с `preserve`, за исключением того, что:

-   Любая последовательность сохранённых пробельных символов всегда занимает место, в том числе в конце строки.
-   После каждого сохранённого пробельного символа есть возможность переноса строки, в том числе между пробельными символами.
-   Сохранённые пробелы занимают место и не свисают, поэтому влияют на собственные размеры блока (`min-content` и `max-content`).

!!!note "Примечание"

	_Символы разрыва сегмента_ — это символы вроде перевода строки, которые переносят текст на новую строку.

!!!note "Примечание"

	Модуль CSS Text определяет для `white-space-collapse` значение `discard`, которое отбрасывает все пробельные символы в элементе, но его не поддерживает ни один браузер.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#white-space-collapsing)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.white-space-collapse"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h2 class="collapse">Default behavior;
      all   whitespace   is   collapsed
      in    the          heading       .</h2>

    <h2 class="preserve">In this case
      all   whitespace   is   preserved
      in    the          heading       .</h2>

    <h2 class="preserve-breaks">In this case only
      the   line breaks  are  preserved
      in    the          heading       .</h2>

    <h2 class="preserve-spaces">In this case only
      the   spaces       are  preserved
      in    the          heading       .</h2>
    ```

=== "CSS"

    ```css
    .collapse {
    	white-space-collapse: collapse;
    }

    .preserve {
    	white-space-collapse: preserve;
    }

    .preserve-breaks {
    	white-space-collapse: preserve-breaks;
    }

    .preserve-spaces {
    	white-space-collapse: preserve-spaces;
    }

    h2 {
    	font-size: 1.6rem;
    	font-family: monospace;
    	border-bottom: 1px dotted #cccccc;
    }
    ```

В первом заголовке все пробелы схлопываются. Во втором сохраняются и пробелы, и переводы строк. В третьем сохраняются только переводы строк. В четвёртом сохраняются пробелы, а переводы строк превращаются в пробелы.

## Ссылки

-   Свойство [`white-space-collapse`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/white-space-collapse) <sup><small>MDN</small></sup>
-   [`white-space`](white-space.md)
-   [`text-wrap-mode`](text-wrap-mode.md)
