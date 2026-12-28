---
description: Свойство ruby-overhang указывает, может ли аннотация элемента ruby нависать над соседним текстом.
---

# ruby-overhang

Свойство **`ruby-overhang`** указывает, может ли аннотация элемента [`<ruby>`](../html/ruby.md) нависать над окружающим текстом.

## Синтаксис

```css
/* Ключевые слова */
ruby-overhang: auto;
ruby-overhang: spaces;
ruby-overhang: none;

/* Общие значения */
ruby-overhang: inherit;
ruby-overhang: initial;
ruby-overhang: revert;
ruby-overhang: revert-layer;
ruby-overhang: unset;
```

### Значения

`auto`

: Значение по умолчанию. Если контейнер аннотации руби длиннее соответствующего базового контейнера, аннотация может частично перекрывать соседний текст. Браузер сам решает, нависать ли аннотации и насколько.

`spaces`

: Текст аннотации руби не выходит за пределы соседних базовых контейнеров, кроме соседних пробелов.

`none`

: Ведёт себя как `spaces`. Устаревший псевдоним, сохранённый для обратной совместимости.

## Описание

Свойство `ruby-overhang` управляет тем, могут ли текстовые блоки аннотации руби ([`<rt>`](../html/rt.md)) перекрывать соседний текст вне контейнера [`<ruby>`](../html/ruby.md).

Если нависание запрещено значением `spaces`, элемент [`<ruby>`](../html/ruby.md) ведёт себя как строчный блок: содержимое рисуется в его границах, а соседнее содержимое эти границы не пересекает. Исключение — пробелы на краях соседних контейнеров: текст руби по-прежнему может их перекрывать. Если нависающий текст [`<rt>`](../html/rt.md) шире аннотируемого содержимого, с обеих сторон содержимого [`<ruby>`](../html/ruby.md) добавляется равное пространство.

При значении по умолчанию `auto` содержимое [`<rt>`](../html/rt.md) может нависать и частично перекрывать окружающее строчное содержимое. Содержимое [`<rt>`](../html/rt.md) не нависает, если это привело бы к перекрытию соседних элементов [`<rt>`](../html/rt.md) или элементов, у которых `display` вычисляется как `ruby-base` или `ruby-text`.

## Спецификации

-   [CSS Ruby Annotation Layout Module Level 1](https://drafts.csswg.org/css-ruby/#propdef-ruby-overhang)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.ruby-overhang"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h2><code>ruby-overhang: auto</code></h2>

    <p class="auto">
    	あの<ruby>表<rp>(</rp><rt>ひょう</rt><rp>)</rp></ruby
    	><ruby>現<rp>(</rp><rt>げん</rt><rp>)</rp></ruby>は面白い。
    </p>

    <h2><code>ruby-overhang: spaces</code></h2>

    <p class="spaces">
    	あの<ruby>表<rp>(</rp><rt>ひょう</rt><rp>)</rp></ruby
    	><ruby>現<rp>(</rp><rt>げん</rt><rp>)</rp></ruby>は面白い。
    </p>
    ```

=== "CSS"

    ```css
    .auto {
    	ruby-overhang: auto;
    }

    .spaces {
    	ruby-overhang: none;
    	ruby-overhang: spaces;
    }

    rt {
    	outline: 2px solid red;
    }

    p {
    	background: cornsilk;
    	outline: 1px solid lightcoral;
    }

    ruby {
    	background: aliceblue;
    	outline: royalblue 1px solid;
    }
    ```

Во втором абзаце с `ruby-overhang: spaces` текст аннотации не перекрывает блоки, соседние с базовым текстом руби. В первом абзаце с `auto` красная рамка вокруг текста руби перекрывает содержимое вне [`<ruby>`](../html/ruby.md).

## Ссылки

-   Свойство [`ruby-overhang`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/ruby-overhang) <sup><small>MDN</small></sup>
-   [`ruby-align`](ruby-align.md)
-   [`text-transform`](text-transform.md)
-   [`<ruby>`](../html/ruby.md)
-   [`<rt>`](../html/rt.md)
-   [`<rp>`](../html/rp.md)
