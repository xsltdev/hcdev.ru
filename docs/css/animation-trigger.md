---
description: Свойство animation-trigger задаёт, являются ли анимации элемента триггерными, какой триггер ими управляет и как они ведут себя при активации и деактивации.
---

# animation-trigger

Свойство **`animation-trigger`** задаёт, являются ли CSS-анимации элемента триггерными, какой триггер ими управляет и как они ведут себя, когда триггер становится активным или неактивным. Свойство используют для scroll-triggered анимаций. Оно экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
animation-trigger: none;

/* Один триггер */
animation-trigger: --my-trigger play;
animation-trigger: --my-other-trigger play-once;
animation-trigger: --my-trigger play-forwards play-backwards;
animation-trigger: --my-other-trigger play reset;

/* Несколько значений */
animation-trigger:
	none,
	--my-trigger play-forwards play-backwards,
	--my-other-trigger play reset;

/* Общие значения */
animation-trigger: inherit;
animation-trigger: initial;
animation-trigger: revert;
animation-trigger: revert-layer;
animation-trigger: unset;
```

### Значения

`none`

: Связанная анимация не является триггерной.

`<dashed-ident>`

: Имя триггера, который будет запускать анимацию.

`<animation-action>`

: Одно из ключевых слов `none`, `play`, `play-forwards`, `play-backwards`, `play-once`, `pause`, `replay` или `reset`.

## Описание

Значение, отличное от `none`, превращает анимацию в scroll-triggered. Триггер идентифицируется значением `<dashed-ident>`, которое задают в свойстве `timeline-trigger-name` отслеживаемого элемента.

```css
.animated {
	animation: rotate 3s infinite linear both;
	animation-trigger: --my-trigger play;
}

.trigger {
	timeline-trigger: --my-trigger view();
}
```

Если на элементе есть анимация и `animation-trigger`, но нет элемента с тем же `timeline-trigger-name`, у анимации нет триггера, и она никогда не воспроизведётся.

После имени триггера указывают одно или два действия. Первое выполняется при активации, второе — при деактивации. Если указано одно действие, при деактивации ничего не происходит.

Сочетание `play-forwards play-backwards` часто используют, чтобы «ввести» элемент при появлении в области просмотра и «вывести» его при уходе. Действие `play-once` обычно задают отдельно или вместе с `pause`: анимация проигрывается один раз, а при повторной активации после паузы продолжается с места остановки.

Чтобы одна и та же анимация реагировала на несколько триггеров, её объявляют несколько раз и каждому экземпляру дают свой триггер.

Свойство входит в сокращение [`animation`](animation.md) только как сбрасываемое: сокращение возвращает `animation-trigger` к `none`. Поэтому `animation-trigger` объявляют после `animation` или в правиле с большей специфичностью.

Если задано несколько имён анимации и одно значение `animation-trigger`, оно применяется ко всем анимациям. Несколько значений через запятую циклически сопоставляются с анимациями.

## Спецификации

-   [CSS Animation Triggers Level 1](https://drafts.csswg.org/animation-triggers-1/#propdef-animation-trigger)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-trigger"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="animated">Я анимируюсь</div>
    <p>Текст, чтобы страница прокручивалась.</p>
    <div class="trigger">Я создаю триггер</div>
    <p>Ещё текст после триггера.</p>
    ```

=== "CSS"

    ```css
    .animated {
    	position: fixed;
    	top: 25px;
    	left: 25px;
    	width: 100px;
    	height: 100px;
    	background: orange;
    	border: 5px solid black;
    	animation: rotate 3s infinite linear both;
    	animation-trigger: --t play pause;
    }

    .trigger {
    	height: 100px;
    	background: wheat;
    	border: 5px solid black;
    	timeline-trigger-name: --t;
    	timeline-trigger-source: view();
    }

    @keyframes rotate {
    	from {
    		rotate: 0deg;
    	}
    	to {
    		rotate: 360deg;
    	}
    }
    ```

Пока любая часть `.trigger` видна в области просмотра, анимация воспроизводится. Когда триггер полностью уходит за край, анимация ставится на паузу.

## Ссылки

-   Свойство [`animation-trigger`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-trigger) <sup><small>MDN</small></sup>
-   [`animation`](animation.md)
-   [`animation-timeline`](animation-timeline.md)
