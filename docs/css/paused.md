---
description: Псевдокласс :paused находит воспроизводимый элемент, например audio или video, когда он на паузе.
---

# :paused

Псевдокласс **`:paused`** находит воспроизводимый элемент, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), когда этот элемент на паузе, то есть не воспроизводится.

Ресурс считается на паузе, если пользователь явно поставил его на паузу или если он ещё не активирован либо находится в другом состоянии без воспроизведения, например «загружен, но ещё не запущен». Это отличается от [`:buffering`](buffering.md) и [`:stalled`](stalled.md): те состояния возникают, пока ресурс считается воспроизводимым.

## Синтаксис

```css
:paused {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-paused)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-paused)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.paused"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <video controls src="movie.mp4"></video>
    ```

=== "CSS"

    ```css
    :paused {
    	border: 5px solid orange;
    }
    ```

## Ссылки

-   Псевдокласс [`:paused`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:paused) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:muted`](muted.md)
-   [`:playing`](playing.md)
-   [`:seeking`](seeking.md)
-   [`:stalled`](stalled.md)
-   [`:volume-locked`](volume-locked.md)
