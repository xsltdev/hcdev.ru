---
description: Псевдоэлемент ::file-selector-button представляет кнопку элемента input с type="file".
---

# ::file-selector-button

Псевдоэлемент **`::file-selector-button`** представляет кнопку элемента [`<input>`](../html/input.md) с `type="file"`.

## Синтаксис

```css
::file-selector-button {
	/* ... */
}
```

## Спецификации

-   [CSS Pseudo-Elements Module Level 4](https://drafts.csswg.org/css-pseudo/#file-selector-button-pseudo)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.file-selector-button"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <form>
    	<label for="fileUpload">Загрузить файл</label>
    	<input type="file" id="fileUpload" />
    </form>
    ```

=== "CSS"

    ```css
    form {
    	display: flex;
    	gap: 1em;
    	align-items: center;
    }

    input[type="file"]::file-selector-button {
    	border: 2px solid #6c5ce7;
    	padding: 0.2em 0.4em;
    	border-radius: 0.2em;
    	background-color: #a29bfe;
    	transition: 1s;
    }

    input[type="file"]::file-selector-button:hover {
    	background-color: #81ecec;
    	border: 2px solid #00cec9;
    }
    ```

`::file-selector-button` ведёт себя как целый элемент и поэтому совпадает с правилами таблицы стилей браузера. В частности, шрифты и цвета не обязательно наследуются от элемента `input`.

## Ссылки

-   Псевдоэлемент [`::file-selector-button`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::file-selector-button) <sup><small>MDN</small></sup>
-   [`<input>`](../html/input.md)
