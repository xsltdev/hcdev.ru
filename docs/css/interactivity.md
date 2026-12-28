---
description: Свойство interactivity указывает, становятся ли элемент и его потомки инертными.
---

# interactivity

Свойство **`interactivity`** указывает, становятся ли элемент и его потомки инертными. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевые слова */
interactivity: auto;
interactivity: inert;

/* Общие значения */
interactivity: inherit;
interactivity: initial;
interactivity: revert;
interactivity: revert-layer;
interactivity: unset;
```

### Значения

`auto`

: Элементы остаются в состоянии инертности по умолчанию. Обычно это значит, что они интерактивны, но так бывает не всегда. Это значение по умолчанию.

`inert`

: Выбранные элементы и их потомки становятся инертными.

## Описание

Свойство `interactivity` задаёт, инертны ли элемент и его потомки. Подробности инертного состояния описаны у HTML-атрибута `inert`.

Типичный случай для `interactivity: inert` — постраничное содержимое вроде карусели, где взаимодействовать нужно только с видимой страницей. Случайный фокус на ссылке или кнопке за экраном ухудшает работу.

Если инертность задана и в HTML (атрибут `inert` или автоматическая настройка браузера), и в CSS, CSS не может перекрыть HTML-инертность. Например, кнопка `<button inert>` останется инертной даже при `interactivity: auto`.

Большинство элементов интерактивны по умолчанию, но не всегда:

-   предок может быть инертным из-за свойства `interactivity` или атрибута `inert`;
-   пока показан модальный [`<dialog>`](../html/dialog.md), остальная страница автоматически становится инертной.

По умолчанию нет визуального признака инертности. Нужно явно показывать, какие части содержимого активны, а какие нет.

## Спецификации

-   [CSS Basic User Interface Module Level 4](https://drafts.csswg.org/css-ui-4/#propdef-interactivity)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.interactivity"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p>
    	<label>
    		Это поле интерактивно:
    		<input type="text" name="one" value="можно редактировать" />
    	</label>
    </p>
    <p>
    	<label>
    		Это поле не интерактивно:
    		<input type="text" name="two" value="нельзя редактировать" class="inert" />
    	</label>
    </p>
    ```

=== "CSS"

    ```css
    .inert {
    	interactivity: inert;
    	background-color: lightpink;
    }
    ```

Второе поле нельзя сфокусировать или изменить в браузерах с поддержкой свойства.

## Ссылки

-   Свойство [`interactivity`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interactivity) <sup><small>MDN</small></sup>
-   [`<dialog>`](../html/dialog.md)
-   [`<input>`](../html/input.md)
