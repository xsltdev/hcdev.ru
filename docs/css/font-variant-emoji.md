---
description: Свойство font-variant-emoji задаёт стиль отображения эмодзи: текстовый, эмодзи или по правилам Unicode.
---

# font-variant-emoji

Свойство **`font-variant-emoji`** задаёт стиль отображения эмодзи по умолчанию.

Раньше для этого к кодовой точке эмодзи добавляли селектор варианта: `U+FE0E` для текстового вида и `U+FE0F` для эмодзи. Свойство влияет только на эмодзи, которые входят в последовательности представления эмодзи Unicode.

## Синтаксис

```css
/* Ключевые слова */
font-variant-emoji: normal;
font-variant-emoji: text;
font-variant-emoji: emoji;
font-variant-emoji: unicode;

/* Общие значения */
font-variant-emoji: inherit;
font-variant-emoji: initial;
font-variant-emoji: revert;
font-variant-emoji: revert-layer;
font-variant-emoji: unset;
```

### Значения

`normal`

: Браузер сам выбирает способ отображения. Часто это следует настройке операционной системы.

`text`

: Эмодзи отображается так, как если бы использовался текстовый селектор варианта Unicode (`U+FE0E`).

`emoji`

: Эмодзи отображается так, как если бы использовался селектор варианта эмодзи Unicode (`U+FE0F`).

`unicode`

: Эмодзи отображается по свойствам представления Emoji. Если в тексте есть селектор `U+FE0E` или `U+FE0F`, он перекрывает это значение.

## Описание

При использовании эмодзи стоит учитывать доступность:

-   программы чтения с экрана произносят текстовое описание эмодзи, поэтому повтор и избыток эмодзи мешают восприятию; эмодзи предпочтительнее эмотиконов, которые читаются как знаки препинания;
-   цвета эмодзи должны сочетаться с фоном, особенно при смене светлой и тёмной темы;
-   эмодзи не стоит использовать вместо слов: смысл может отличаться у разных людей и в разных культурах.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#font-variant-emoji-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-variant-emoji"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section class="emojis">
    	<div class="emoji">
    		<h2>текстовое представление</h2>
    		<div class="text-presentation">☎</div>
    	</div>
    	<div class="emoji">
    		<h2>представление эмодзи</h2>
    		<div class="emoji-presentation">☎</div>
    	</div>
    </section>
    ```

=== "CSS"

    ```css
    .text-presentation {
    	font-variant-emoji: text;
    }

    .emoji-presentation {
    	font-variant-emoji: emoji;
    }
    ```

## Ссылки

-   Свойство [`font-variant-emoji`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant-emoji) <sup><small>MDN</small></sup>
-   [`font-variant`](font-variant.md)
-   [`font-variant-alternates`](font-variant-alternates.md)
-   [`font-variant-caps`](font-variant-caps.md)
-   [`font-variant-east-asian`](font-variant-east-asian.md)
-   [`font-variant-ligatures`](font-variant-ligatures.md)
-   [`font-variant-numeric`](font-variant-numeric.md)
