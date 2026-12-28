---
description: Псевдокласс :playing находит воспроизводимый элемент, например audio или video, когда он воспроизводится.
---

# :playing

Псевдокласс **`:playing`** находит воспроизводимый элемент, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), когда этот элемент воспроизводится.

Элемент считается воспроизводимым, если он сейчас проигрывает медиаресурс или временно остановился по причинам, не связанным с намерением пользователя, например из-за [`:buffering`](buffering.md) или [`:stalled`](stalled.md).

## Синтаксис

```css
:playing {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-playing)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-playing)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.playing"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <audio controls src="track.mp3"></audio>
    ```

=== "CSS"

    ```css
    :playing {
    	border: 5px solid green;
    }
    ```

## Ссылки

-   Псевдокласс [`:playing`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:playing) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:muted`](muted.md)
-   [`:paused`](paused.md)
-   [`:seeking`](seeking.md)
-   [`:stalled`](stalled.md)
-   [`:volume-locked`](volume-locked.md)
