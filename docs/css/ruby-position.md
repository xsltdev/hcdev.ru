---
description: Свойство ruby-position задаёт положение элемента руби относительно базового элемента: над текстом, под ним или справа от символов.
---

# ruby-position

Свойство **`ruby-position`** задаёт положение элемента руби относительно базового элемента. Руби можно расположить над элементом (`over`), под ним (`under`) или справа (`inter-character`).

## Синтаксис

```css
/* Ключевые слова */
ruby-position: over;
ruby-position: under;
ruby-position: alternate;
ruby-position: alternate over;
ruby-position: alternate under;
ruby-position: inter-character;

/* Общие значения */
ruby-position: inherit;
ruby-position: initial;
ruby-position: revert;
ruby-position: revert-layer;
ruby-position: unset;
```

### Значения

`over`

: Руби размещается над основным текстом для горизонтального письма и справа от него для вертикального.

`under`

: Руби размещается под основным текстом для горизонтального письма и слева от него для вертикального.

`alternate`

: Руби чередует положение над и под текстом, если есть несколько уровней аннотации. Это начальное значение.

`inter-character`

: Аннотация руби размещается справа от символов базового текста. Это значение предназначено для руби бопомофо (чжуинь).

## Спецификации

-   [CSS Ruby Annotation Layout Module Level 1](https://drafts.csswg.org/css-ruby/#rubypos)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.ruby-position"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ruby>
    	<rb>超電磁砲</rb>
    	<rp>（</rp><rt>レールガン</rt><rp>）</rp>
    </ruby>
    ```

=== "CSS"

    ```css
    ruby {
    	ruby-position: over;
    }
    ```

Для нескольких уровней аннотации можно использовать `alternate`, которое также является начальным значением:

```css
ruby {
	ruby-position: alternate;
}
```

## Ссылки

-   Свойство [`ruby-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/ruby-position) <sup><small>MDN</small></sup>
-   [`ruby-align`](ruby-align.md)
-   [`<ruby>`](../html/ruby.md)
-   [`<rt>`](../html/rt.md)
-   [`<rp>`](../html/rp.md)
-   [`<rtc>`](../html/rtc.md)
