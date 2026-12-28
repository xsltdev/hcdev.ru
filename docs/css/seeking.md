---
description: Псевдокласс :seeking находит воспроизводимый элемент, например audio или video, пока он переходит к новой позиции воспроизведения.
---

# :seeking

Псевдокласс **`:seeking`** находит воспроизводимый элемент, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), когда элемент ищет позицию воспроизведения в медиаресурсе.

Ресурс считается в состоянии поиска, если пользователь запросил воспроизведение с определённой позиции, но медиаэлемент ещё не достиг этой позиции.

Поиск отличается от [`:buffering`](buffering.md): медиаэлемент в этот момент не загружает данные, а переходит к новой позиции в ресурсе.

## Синтаксис

```css
:seeking {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-seeking)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-seeking)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.seeking"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <video controls src="movie.mp4"></video>
    ```

=== "CSS"

    ```css
    :seeking {
    	outline: 5px solid red;
    }

    video:seeking {
    	outline: 5px solid blue;
    }
    ```

## Ссылки

-   Псевдокласс [`:seeking`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:seeking) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:muted`](muted.md)
-   [`:paused`](paused.md)
-   [`:playing`](playing.md)
-   [`:stalled`](stalled.md)
-   [`:volume-locked`](volume-locked.md)
