---
description: Свойство hyphenate-character задаёт символ или строку, которые ставятся в конце строки перед переносом слова.
---

# hyphenate-character

Свойство **`hyphenate-character`** задаёт символ или строку, которые используются в конце строки перед переносом слова.

И автоматические, и мягкие переносы отображаются согласно заданному значению `hyphenate-character`.

## Синтаксис

```css
hyphenate-character: <string>;
hyphenate-character: auto;
```

Значение либо задаёт строку вместо дефиса, либо указывает, что браузер должен выбрать подходящую строку по типографским правилам языка. Это значение по умолчанию.

### Значения

`<string>`

: Строка, которая ставится в конце строки перед переносом. Браузер может обрезать слишком длинное значение.

`auto`

: Браузер выбирает подходящую строку по типографским правилам языка содержимого. Это значение по умолчанию; явно его задают, чтобы перекрыть унаследованное значение.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-hyphenate-character)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.hyphenate-character"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <dl>
    	<dt><code>hyphenate-character: "="</code></dt>
    	<dd id="string" lang="en">Superc&shy;alifragilisticexpialidocious</dd>
    	<dt><code>hyphenate-character</code> не задано</dt>
    	<dd lang="en">Superc&shy;alifragilisticexpialidocious</dd>
    </dl>
    ```

=== "CSS"

    ```css
    dd {
    	width: 90px;
    	border: 1px solid black;
    	hyphens: auto;
    }

    dd#string {
    	-webkit-hyphenate-character: "=";
    	hyphenate-character: "=";
    }
    ```

В первом блоке вместо дефиса используется знак `=`. Второй блок ведёт себя как `hyphenate-character: auto`.

## Ссылки

-   Свойство [`hyphenate-character`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/hyphenate-character) <sup><small>MDN</small></sup>
-   [`hyphens`](hyphens.md)
-   [`overflow-wrap`](overflow-wrap.md)
-   [`hyphenate-limit-chars`](hyphenate-limit-chars.md)
-   [`hyphenate-limit-lines`](hyphenate-limit-lines.md)
