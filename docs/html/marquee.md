---
description: Тег marquee создаёт область с прокручивающимся текстом или другим содержимым
status: deprecated
---

# &lt;marquee&gt;

Тег **`<marquee>`** создаёт область с прокручивающимся текстом. Атрибуты задают направление, скорость и поведение содержимого у краёв области.

!!! error "Не используйте этот элемент"

    Элемент устарел. Для плавной анимации используйте [CSS-анимации](../css/animation.md) и [трансформации](../css/transform.md). Добавьте медиавыражение `prefers-reduced-motion`, чтобы останавливать движение по желанию пользователя.

## Синтаксис

```html
<marquee>текст</marquee>
```

Закрывающий тег обязателен.

## Атрибуты

`behavior`

: Способ прокрутки: `scroll`, `slide` или `alternate`. По умолчанию `scroll`.

`bgcolor`

: Цвет фона именем или шестнадцатеричным значением.

`direction`

: Направление: `left`, `right`, `up` или `down`. По умолчанию `left`.

`height`

: Высота в пикселях или процентах.

`hspace`

: Горизонтальный отступ.

`loop`

: Число проходов. По умолчанию `-1` — бесконечная прокрутка.

`scrollamount`

: Сдвиг за один шаг в пикселях. По умолчанию `6`.

`scrolldelay`

: Пауза между шагами в миллисекундах. По умолчанию `85`. Значения меньше `60` игнорируются, если не задан `truespeed`.

`truespeed`

: Разрешает значения `scrolldelay` меньше `60`.

`vspace`

: Вертикальный отступ.

`width`

: Ширина в пикселях или процентах.

## Спецификации

-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/obsolete.html#marquee)

## Описание и примеры

```html
<marquee>Этот текст поедет справа налево</marquee>

<marquee direction="up"
    >Этот текст поедет снизу вверх</marquee
>

<marquee behavior="alternate" class="outlined">
    Этот текст будет двигаться туда и обратно
</marquee>
```

## См. также

-   [`animation`](../css/animation.md)
-   [`transform`](../css/transform.md)

## Ссылки

-   Тег [`<marquee>`](https://developer.mozilla.org/ru/docs/Web/HTML/Element/marquee) <sup><small>MDN (рус.)</small></sup>
