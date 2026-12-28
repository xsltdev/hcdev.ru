---
description: Свойство frame-sizing подстраивает ширину или высоту iframe под размер макета встроенного документа, если тот разрешил передавать эти сведения.
---

# frame-sizing

Свойство **`frame-sizing`** позволяет задать горизонтальный или вертикальный размер элемента [`<iframe>`](../html/iframe.md) равным размеру макета встроенного документа в том же измерении, но только если встроенный документ разрешил передавать сведения о своём размере. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
frame-sizing: auto;
frame-sizing: content-width;
frame-sizing: content-height;
frame-sizing: content-inline-size;
frame-sizing: content-block-size;

/* Общие значения */
frame-sizing: inherit;
frame-sizing: initial;
frame-sizing: revert;
frame-sizing: revert-layer;
frame-sizing: unset;
```

### Значения

`auto`

: Начальное значение. Размер `<iframe>` не зависит от размера макета встроенного документа.

`content-width`

: `width` элемента `<iframe>` становится равной ширине макета встроенного документа.

`content-height`

: `height` элемента `<iframe>` становится равной высоте макета встроенного документа.

`content-inline-size`

: `inline-size` элемента `<iframe>` становится равной размеру макета встроенного документа в строчном направлении.

`content-block-size`

: `block-size` элемента `<iframe>` становится равной размеру макета встроенного документа в блочном направлении.

## Описание

По соображениям безопасности и конфиденциальности [`<iframe>`](../html/iframe.md) по умолчанию не сообщает родительскому документу размер содержимого.

Чтобы включить адаптивный размер, во встроенный документ добавляют тег [`<meta name="responsive-embedded-sizing">`](../html/meta.md). После этого `frame-sizing` на `<iframe>` может принять горизонтальный или вертикальный размер содержимого. Содержимое тогда помещается во фрейм без лишних полос прокрутки.

Строчное и блочное направления определяются `writing-mode` самого `<iframe>`, а не содержимого. Чтобы обновлять размер при изменении макета, встроенный документ может вызвать метод `Window.requestResize()`.

## Спецификации

-   [CSS Box Sizing Module Level 4](https://drafts.csswg.org/css-sizing-4/#responsive-iframes)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.frame-sizing"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>Адаптивный iframe</h1>

    <iframe src="frame.html"></iframe>
    ```

=== "CSS"

    ```css
    iframe {
    	frame-sizing: content-block-size;
    	border: 2px solid gray;
    }
    ```

Во встроенном `frame.html` должен быть тег `<meta name="responsive-embedded-sizing" />`. Даже без явной `height` фрейм получает высоту содержимого без полос прокрутки.

## Ссылки

-   Свойство [`frame-sizing`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/frame-sizing) <sup><small>MDN</small></sup>
-   [`<iframe>`](../html/iframe.md)
-   [`<meta>`](../html/meta.md)
-   [`writing-mode`](writing-mode.md)
