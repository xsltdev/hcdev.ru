---
description: Свойство position-visibility позволяет условно скрывать якорно позиционированный элемент, например если он переполняет контейнер или область просмотра.
---

# position-visibility

Свойство **`position-visibility`** позволяет условно скрывать якорно позиционированный элемент, например если он переполняет содержащий элемент или область просмотра.

## Синтаксис

```css
/* Одиночные значения */
position-visibility: always;
position-visibility: anchor-valid;
position-visibility: anchor-visible;
position-visibility: no-overflow;

/* Общие значения */
position-visibility: inherit;
position-visibility: initial;
position-visibility: revert;
position-visibility: revert-layer;
position-visibility: unset;
```

### Значения

`always`

: Позиционированный элемент всегда отображается.

`anchor-valid`

: Если значение `position-anchor` не указывает на действительный якорный элемент, позиционированный элемент сильно скрывается.

`anchor-visible`

: Если якорь полностью скрыт — из-за переполнения содержащего элемента или области просмотра либо из-за перекрытия другими элементами, — позиционированный элемент сильно скрывается.

`no-overflow`

: Если позиционированный элемент начинает переполнять содержащий элемент или область просмотра, он сильно скрывается.

## Описание

Иногда якорно позиционированный элемент лучше не показывать. Например, если якорь ушёл за край экрана, а связанный элемент всё ещё частично виден, может быть неясно, к чему он относится.

Когда элемент скрыт из-за `position-visibility`, его называют сильно скрытым: он и его потомки ведут себя так, будто у них задано `visibility: hidden`, независимо от фактического значения `visibility`.

`position-visibility` стоит использовать, когда предпочтительно полностью скрыть позиционированный элемент. Чаще разумнее изменить размещение при переполнении с помощью `position-try-fallbacks` и правила `@position-try`.

## Спецификации

-   [CSS Anchor Positioning Module Level 1](https://drafts.csswg.org/css-anchor-position-1/#position-visibility)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.position-visibility"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="anchor">⚓︎</div>

    <div class="infobox">
    	<p>Это информационный блок.</p>
    </div>
    ```

=== "CSS"

    ```css
    .anchor {
    	anchor-name: --my-anchor;
    }

    .infobox {
    	position-anchor: --my-anchor;
    	position: fixed;
    	position-area: top span-all;
    	margin-bottom: 5px;
    	position-visibility: always;
    }
    ```

При `always` элемент не скрывается. При `anchor-visible` он виден, только пока якорь хотя бы частично на экране. При `no-overflow` элемент скрывается, как только начинает переполнять область просмотра.

## Ссылки

-   Свойство [`position-visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position-visibility) <sup><small>MDN</small></sup>
-   [`position-anchor`](position-anchor.md)
-   [`position-area`](position-area.md)
-   [`position`](position.md)
-   [`position-try-fallbacks`](position-try-fallbacks.md)
