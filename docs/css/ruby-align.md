---
description: Свойство ruby-align задаёт распределение элементов руби относительно базового текста.
---

# ruby-align

Свойство **`ruby-align`** задаёт распределение различных элементов руби относительно базового текста.

## Синтаксис

```css
/* Ключевые слова */
ruby-align: start;
ruby-align: center;
ruby-align: space-between;
ruby-align: space-around;

/* Общие значения */
ruby-align: inherit;
ruby-align: initial;
ruby-align: revert;
ruby-align: revert-layer;
ruby-align: unset;
```

### Значения

`start`

: Руби выравнивается по началу базового текста.

`center`

: Руби выравнивается по середине базового текста.

`space-between`

: Лишнее пространство распределяется между элементами руби.

`space-around`

: Лишнее пространство распределяется между элементами руби и вокруг них.

## Спецификации

-   [CSS Ruby Annotation Layout Module Level 1](https://drafts.csswg.org/css-ruby/#ruby-align-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.ruby-align"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ruby>
    	<rb>This is a long text to check</rb>
    	<rp>（</rp><rt>short ruby</rt><rp>）</rp>
    </ruby>
    ```

=== "CSS"

    ```css
    ruby {
    	ruby-align: start;
    }
    ```

## Ссылки

-   Свойство [`ruby-align`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/ruby-align) <sup><small>MDN</small></sup>
-   [`ruby-position`](ruby-position.md)
-   [`<ruby>`](../html/ruby.md)
-   [`<rt>`](../html/rt.md)
-   [`<rp>`](../html/rp.md)
-   [`<rtc>`](../html/rtc.md)
