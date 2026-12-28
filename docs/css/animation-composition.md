---
description: Свойство animation-composition задаёт операцию композиции, когда несколько анимаций одновременно влияют на одно и то же свойство.
---

# animation-composition

Свойство **`animation-composition`** задаёт операцию композиции, которая используется, когда несколько анимаций одновременно влияют на одно и то же свойство.

## Синтаксис

```css
/* Одна анимация */
animation-composition: replace;
animation-composition: add;
animation-composition: accumulate;

/* Несколько анимаций */
animation-composition: replace, add;
animation-composition: add, accumulate;
animation-composition: replace, add, accumulate;

/* Общие значения */
animation-composition: inherit;
animation-composition: initial;
animation-composition: revert;
animation-composition: revert-layer;
animation-composition: unset;
```

### Значения

`replace`

: Значение эффекта перекрывает нижележащее значение свойства. Это значение по умолчанию.

`add`

: Значение эффекта добавляется к нижележащему значению свойства. Для типов анимации, у которых сложение не коммутативно, порядок операндов такой: сначала нижележащее значение, затем значение эффекта.

`accumulate`

: Значение эффекта и нижележащее значение объединяются. Для типов анимации, у которых сложение не коммутативно, порядок операндов такой: сначала нижележащее значение, затем значение эффекта.

## Описание

Каждое свойство, на которое действует правило [`@keyframes`](keyframes.md), связано со стеком эффектов. Значение стека получается объединением *нижележащего значения* свойства в правиле CSS и *значения эффекта* этого свойства в ключевом кадре. Свойство `animation-composition` задаёт, как объединять эти два значения.

Например, в CSS ниже `blur(5px)` — нижележащее значение, а `blur(10px)` — значение эффекта:

```css
.icon:hover {
	filter: blur(5px);
	animation: 3s infinite pulse;
	animation-composition: add;
}

@keyframes pulse {
	0% {
		filter: blur(10px);
	}
	100% {
		filter: blur(20px);
	}
}
```

-   При `replace` в кадре `0%` значение `blur(10px)` заменяет `blur(5px)`.
-   При `add` составное значение в кадре `0%` будет `blur(5px) blur(10px)`.
-   При `accumulate` составное значение в кадре `0%` будет `blur(15px)`.

!!!note "Примечание"

	Операцию композиции можно задать и в ключевом кадре. Тогда указанная операция сначала применяется к каждому свойству внутри этого кадра, а затем к каждому свойству следующего кадра.

Если у свойства `animation-*` указано несколько значений через запятую, они применяются к анимациям в порядке имён из `animation-name`. Если число анимаций и значений композиции не совпадает, список `animation-composition` циклически повторяется, пока у каждой анимации не появится своё значение.

## Спецификации

-   [CSS Animations Level 2](https://drafts.csswg.org/css-animations-2/#animation-composition)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.animation-composition"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	replace
    	<div id="replace" class="target"></div>
    </div>
    <div class="container">
    	add
    	<div id="add" class="target"></div>
    </div>
    <div class="container">
    	accumulate
    	<div id="accumulate" class="target"></div>
    </div>
    ```

=== "CSS"

    ```css
    @keyframes slide {
    	50% {
    		transform: translateY(30px);
    	}
    	100% {
    		transform: translateX(150px);
    	}
    }

    .target {
    	transform: translateX(30px) rotate(45deg);
    	animation: slide 5s linear infinite;
    }
    #replace {
    	animation-composition: replace;
    }
    #add {
    	animation-composition: add;
    }
    #accumulate {
    	animation-composition: accumulate;
    }
    ```

Нижележащее значение `transform` во всех случаях равно `translateX(30px) rotate(45deg)`. При `replace` кадры полностью заменяют это значение. При `add` значение кадра дописывается после нижележащего. При `accumulate` переносы объединяются: в кадре `50%` получается `translate(30px, 30px)`, в кадре `100%` — `translateX(180px)`.

## Ссылки

-   Свойство [`animation-composition`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-composition) <sup><small>MDN</small></sup>
-   [`animation`](animation.md)
-   [`animation-timeline`](animation-timeline.md)
