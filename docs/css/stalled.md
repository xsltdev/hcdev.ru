---
description: Псевдокласс :stalled находит воспроизводимый элемент, например audio или video, когда воспроизведение застопорилось.
---

# :stalled

Псевдокласс **`:stalled`** находит воспроизводимый элемент, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), когда воспроизведение застопорилось.

Ресурс считается застопорившимся, если пользователь запросил воспроизведение с определённой позиции, но элемент какое-то время не получает данных. Это отличается от [`:buffering`](buffering.md): при застопоривании медиаэлемент неожиданно перестаёт загружать данные, например из-за сетевой ошибки, примерно на 3 секунды; точное время зависит от браузера.

!!!note "Примечание"

	Как и при совпадении с `:buffering`, элемент по-прежнему считается воспроизводимым. Если совпадает `:stalled`, совпадает и [`:playing`](playing.md).

## Синтаксис

```css
:stalled {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-stalled)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-stalled)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.stalled"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <audio controls src="track.mp3"></audio>
    ```

=== "CSS"

    ```css
    :stalled {
    	outline: 5px solid red;
    }

    audio:stalled {
    	background-color: red;
    }
    ```

## Ссылки

-   Псевдокласс [`:stalled`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:stalled) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:muted`](muted.md)
-   [`:paused`](paused.md)
-   [`:playing`](playing.md)
-   [`:seeking`](seeking.md)
-   [`:volume-locked`](volume-locked.md)
