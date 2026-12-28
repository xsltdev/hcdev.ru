---
description: Свойство interpolate-size разрешает анимации и переходы между длиной или процентом и внутренним размером, например fit-content или max-content.
---

# interpolate-size

Свойство **`interpolate-size`** позволяет включить анимации и переходы между значением `<length-percentage>` и внутренним размером, `fit-content` или `max-content`. Свойство экспериментальное.

Обычно его используют, чтобы анимировать `width` и/или `height` контейнера между длиной и полным размером содержимого, когда анимация свойства вне блочной модели, например `transform`, не подходит.

!!!note "Примечание"

	Поведение `interpolate-size` нельзя включить по умолчанию для всего веба: многие сайты рассчитаны на то, что внутренние размеры нельзя анимировать.

## Синтаксис

```css
/* Ключевые слова */
interpolate-size: allow-keywords;
interpolate-size: numeric-only;

/* Общие значения */
interpolate-size: inherit;
interpolate-size: initial;
interpolate-size: revert;
interpolate-size: revert-layer;
interpolate-size: unset;
```

### Значения

`allow-keywords`

: Разрешает интерполяцию между значением `length-percentage` и внутренним размером.

`numeric-only`

: Поведение по умолчанию: внутренние размеры не интерполируются.

## Описание

`interpolate-size: allow-keywords` не разрешает анимацию между двумя внутренними размерами. Один конец анимации должен быть `<length-percentage>`.

Значение наследуется, поэтому анимацию к внутреннему размеру можно включить для всего документа:

```css
:root {
	interpolate-size: allow-keywords;
}
```

Чтобы ограничить область, свойство задают на контейнере, например на `<main>`.

Возвращаемые значения функции `calc-size()` тоже можно интерполировать. По сути, наличие `calc-size()` в значении автоматически применяет `interpolate-size: allow-keywords` к выборке. Но из-за наследования `interpolate-size` обычно предпочтительнее. `calc-size()` стоит использовать, только если нужны ещё и вычисления.

Сейчас можно включить анимацию таких внутренних значений:

-   `auto`
-   `min-content`
-   `max-content`
-   `fit-content`
-   `content` (для контейнеров с размером через `flex-basis`)

## Спецификации

-   [CSS Box Sizing Module Level 4](https://drafts.csswg.org/css-sizing-4/#propdef-interpolate-size)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.interpolate-size"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section tabindex="0">
    	<header>
    		<h2>Tanuki</h2>
    	</header>
    	<main>
    		<p>Tanuki — тихий призрак MDN.</p>
    		<ul>
    			<li><strong>Рост</strong>: 3.03m</li>
    			<li><strong>Вес</strong>: 160kg</li>
    			<li><strong>Tech Fu</strong>: 7</li>
    			<li><strong>Плохие шутки</strong>: 9</li>
    		</ul>
    	</main>
    </section>
    ```

=== "CSS"

    ```css
    :root {
    	interpolate-size: allow-keywords;
    }

    section {
    	height: 2.5rem;
    	overflow: hidden;
    	transition: height ease 1s;
    }

    section:hover,
    section:focus {
    	height: max-content;
    }
    ```

При наведении или фокусе блок плавно раскрывается до полной высоты содержимого.

## Ссылки

-   Свойство [`interpolate-size`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/interpolate-size) <sup><small>MDN</small></sup>
-   [`overflow`](overflow.md)
