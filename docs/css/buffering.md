---
description: Псевдокласс :buffering находит воспроизводимый элемент, например audio или video, пока он буферизует медиаресурс.
---

# :buffering

Псевдокласс **`:buffering`** находит воспроизводимый элемент, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), когда элемент буферизует медиаресурс.

Элемент считается буферизующимся, если он не может продолжить воспроизведение: данные ещё загружаются, и их пока недостаточно, чтобы начать или продолжить проигрывание.

!!!note "Примечание"

	Во время буферизации элемент по-прежнему считается воспроизводимым. Если совпадает `:buffering`, совпадает и [`:playing`](playing.md).

## Синтаксис

```css
:buffering {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-buffering)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-buffering)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.buffering"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <video controls src="movie.mp4"></video>
    ```

=== "CSS"

    ```css
    :buffering {
    	outline: 5px solid red;
    }

    video:buffering {
    	outline: 5px solid blue;
    }
    ```

## Ссылки

-   Псевдокласс [`:buffering`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:buffering) <sup><small>MDN</small></sup>
-   [`:muted`](muted.md)
-   [`:paused`](paused.md)
-   [`:playing`](playing.md)
-   [`:seeking`](seeking.md)
-   [`:stalled`](stalled.md)
-   [`:volume-locked`](volume-locked.md)
