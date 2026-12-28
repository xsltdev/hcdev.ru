---
description: Свойство line-clamp ограничивает содержимое блока заданным числом строк и может добавить многоточие или свою строку в конце.
---

# line-clamp

Свойство **`line-clamp`** ограничивает содержимое блока заданным числом строк. Дополнительно оно может вставить содержимое в последнюю строку, чтобы показать, что текст обрезан.

## Синтаксис

```css
/* Ключевое слово */
line-clamp: none;

/* Только <integer> */
line-clamp: 3;
line-clamp: 10;

/* <integer> и значение block-ellipsis */
line-clamp: 3 no-ellipsis;
line-clamp: 10 "… (есть ещё содержимое)";

/* Только значение block-ellipsis */
line-clamp: no-ellipsis;
line-clamp: "… (есть ещё содержимое)";

/* Общие значения */
line-clamp: inherit;
line-clamp: initial;
line-clamp: revert;
line-clamp: revert-layer;
line-clamp: unset;
```

### Значения

`none`

: Содержимое не обрезается. Это ключевое слово нельзя сочетать с другими значениями. Это значение по умолчанию.

`integer`

: Число строк, после которого содержимое обрезается. Должно быть больше `0`.

`<'block-ellipsis'>`

: Содержимое, которое вставляется в последнюю строку:

-   `no-ellipsis` — многоточие (символ U+2026) не добавляется;
-   `auto` — при обрезке рисуется многоточие (U+2026);
-   `string` — в конце строки рисуется заданная строка. Браузер может обрезать слишком длинную строку. Пустая строка ведёт себя как `no-ellipsis`.

!!!note "Примечание"

	Если `<'block-ellipsis'>` задан без `<integer>`, он применяется только когда содержимое обрезается высотой контейнера.

## Описание

В большинстве случаев стоит также задать `overflow: hidden`, иначе содержимое не обрежется, хотя многоточие всё равно появится после указанного числа строк.

На элементах-ссылках обрезка может произойти в середине текста, а не обязательно в конце.

Для устаревшей поддержки свойство `-webkit-line-clamp` работает только вместе с `display: -webkit-box` или `display: -webkit-inline-box` и `-webkit-box-orient: vertical`. Несмотря на устаревание префиксов, эта связка трёх свойств остаётся заданным поведением и будет поддерживаться.

## Спецификации

-   [CSS Overflow Module Level 4](https://drafts.csswg.org/css-overflow-4/#propdef-line-clamp)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.line-clamp"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <section>
    	<div class="card">
    		<h2>число строк</h2>
    		<p class="integer">
    			В этой карточке число строк задано целым значением. Всё, что не
    			помещается, обрезается, и показывается многоточие.
    		</p>
    	</div>
    	<div class="card">
    		<h2>без многоточия</h2>
    		<p class="no-ellipsis">
    			В этой карточке заданы целое число и значение no-ellipsis. Текст
    			обрезается, многоточие не показывается.
    		</p>
    	</div>
    	<div class="card">
    		<h2>своя строка</h2>
    		<p class="string">
    			В этой карточке заданы целое число и строка. Вместо многоточия
    			показывается свой текст.
    		</p>
    	</div>
    </section>
    ```

=== "CSS"

    ```css
    .integer {
    	line-clamp: 2;
    	overflow: hidden;
    }
    .no-ellipsis {
    	line-clamp: 2 no-ellipsis;
    	overflow: hidden;
    }
    .string {
    	line-clamp: 2 "… (мой текст)";
    	overflow: hidden;
    }
    ```

## Ссылки

-   Свойство [`line-clamp`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/line-clamp) <sup><small>MDN</small></sup>
-   [`overflow`](overflow.md)
-   [`display`](display.md)
