---
description: Псевдокласс :volume-locked находит элемент, способный воспроизводить звук, например audio или video, если громкость сейчас заблокирована пользователем.
---

# :volume-locked

Псевдокласс **`:volume-locked`** находит элемент, способный воспроизводить звук, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), если громкость медиаэлемента сейчас заблокирована пользователем.

Браузер может выставлять значения `muted` или `volume` по предпочтениям пользователя, например запоминать последнее значение между сеансами или для отдельного сайта. У элемента в состоянии `:volume-locked` нельзя отключить звук, включить его или изменить громкость через JavaScript. Блокировка задаётся настройкой операционной системы или браузера.

## Синтаксис

```css
:volume-locked {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-volume-locked)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-volume-locked)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.volume-locked"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <video controls src="movie.mp4"></video>
    ```

=== "CSS"

    ```css
    :volume-locked {
    	border: 5px solid green;
    }

    video:volume-locked {
    	border: 5px solid aqua;
    }
    ```

## Ссылки

-   Псевдокласс [`:volume-locked`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:volume-locked) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:muted`](muted.md)
-   [`:paused`](paused.md)
-   [`:playing`](playing.md)
-   [`:seeking`](seeking.md)
-   [`:stalled`](stalled.md)
