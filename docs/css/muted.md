---
description: Псевдокласс :muted находит элемент, способный воспроизводить звук, например audio или video, если звук у него отключён.
---

# :muted

Псевдокласс **`:muted`** находит элемент, способный воспроизводить звук, например [`<audio>`](../html/audio.md) или [`<video>`](../html/video.md), если звук у него отключён.

Состояние «без звука» отличается от [`:volume-locked`](volume-locked.md): автор страницы управляет тем, можно ли отключить или включить звук у медиаэлемента. Браузер может выставить значение `muted` по предпочтениям пользователя, например запомнить последнее значение между сеансами или для отдельного сайта. У элемента в состоянии `:volume-locked` нельзя отключить звук, включить его или изменить громкость через JavaScript из-за настройки операционной системы или браузера.

## Синтаксис

```css
:muted {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 4](https://drafts.csswg.org/selectors/#selectordef-muted)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/semantics-other.html#selector-muted)

## Поддержка браузерами

<bndby-browser-compat feature="css.selectors.muted"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <video
    	controls
    	muted
    	src="https://archive.org/download/BigBuckBunny_124/Content/big_buck_bunny_720p_surround.mp4"
    	width="620">
    	Ваш браузер не поддерживает встроенное видео.
    </video>
    ```

=== "CSS"

    ```css
    video {
    	margin: 5px;
    }

    video:muted {
    	outline: 5px solid red;
    }

    video:not(:muted) {
    	outline: 5px solid green;
    }
    ```

Если у `<video>` звук отключён, вокруг него рисуется красная обводка; если звук включён — зелёная. Переключите значок звука в элементах управления, чтобы увидеть смену состояния. То же поведение действует для `<audio>`.

## Ссылки

-   Псевдокласс [`:muted`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:muted) <sup><small>MDN</small></sup>
-   [`:buffering`](buffering.md)
-   [`:paused`](paused.md)
-   [`:playing`](playing.md)
-   [`:seeking`](seeking.md)
-   [`:stalled`](stalled.md)
-   [`:volume-locked`](volume-locked.md)
