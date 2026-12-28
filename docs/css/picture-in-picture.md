---
description: Псевдокласс :picture-in-picture находит элемент, который сейчас находится в режиме «картинка в картинке».
---

# :picture-in-picture

Псевдокласс **`:picture-in-picture`** находит элемент, который сейчас находится в режиме «картинка в картинке».

## Синтаксис

```css
:picture-in-picture {
	/* ... */
}
```

## Описание

Псевдокласс позволяет автоматически менять размер, оформление или раскладку содержимого, когда видео переключается между режимом «картинка в картинке» и обычным показом.

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#pip-state)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.picture-in-picture"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h1>Демонстрация псевдокласса :picture-in-picture</h1>
    <p>
    	Этот пример использует псевдокласс <code>:picture-in-picture</code>,
    	чтобы менять оформление видео только средствами CSS.
    </p>
    <video id="pip-video"></video>
    ```

=== "CSS"

    ```css
    :picture-in-picture {
    	box-shadow: 0 0 0 5px red;
    }
    ```

У `<video>` с идентификатором `pip-video` появляется красная тень, только пока видео показано в плавающем окне «картинка в картинке».

## Ссылки

-   Псевдокласс [`:picture-in-picture`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:picture-in-picture) <sup><small>MDN</small></sup>
-   [`<video>`](../html/video.md)
