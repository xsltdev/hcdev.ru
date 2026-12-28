---
description: Свойство forced-color-adjust позволяет исключить отдельные элементы из режима принудительных цветов и вернуть управление цветом CSS.
---

# forced-color-adjust

Свойство **`forced-color-adjust`** позволяет исключить отдельные элементы из режима принудительных цветов. Тогда управление этими значениями снова переходит к CSS.

## Синтаксис

```css
forced-color-adjust: auto;
forced-color-adjust: none;
forced-color-adjust: preserve-parent-color;

/* Общие значения */
forced-color-adjust: inherit;
forced-color-adjust: initial;
forced-color-adjust: revert;
forced-color-adjust: revert-layer;
forced-color-adjust: unset;
```

### Значения

`auto`

: В режиме принудительных цветов цвета элемента корректирует браузер. Это значение по умолчанию.

`none`

: Браузер не корректирует цвета элемента автоматически в режиме принудительных цветов.

`preserve-parent-color`

: В режиме принудительных цветов, если свойство `color` наследуется от родителя (нет каскадного значения либо заданы `currentColor`, `inherit` или другое наследуемое ключевое слово), оно вычисляется в используемый цвет `color` родителя. Во всех остальных случаях ведёт себя как `none`.

## Описание

Свойство стоит использовать только для изменений, которые поддерживают требования пользователя к цвету и контрасту. Например, если оптимизация цветов браузером ухудшает вид в режиме высокой контрастности или тёмной темы. Свойство нельзя применять, чтобы обойти выбор пользователя.

## Спецификации

-   [CSS Color Adjustment Module Level 1](https://drafts.csswg.org/css-color-adjust/#forced-color-adjust-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.forced-color-adjust"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box">
    	<p>Этот блок должен использовать ваши цветовые предпочтения.</p>
    </div>

    <div class="box forced">
    	<p>Этот блок должен сохранить цвета, заданные сайтом.</p>
    </div>
    ```

=== "CSS"

    ```css
    .box {
    	border: 5px solid grey;
    	background-color: #cccccc;
    	width: 300px;
    	margin: 20px;
    	padding: 10px;
    }

    @media (forced-colors: active) {
    	.forced {
    		forced-color-adjust: none;
    	}
    }
    ```

Первый блок следует схеме пользователя. Второй сохраняет цвета класса `.box`.

## Ссылки

-   Свойство [`forced-color-adjust`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/forced-color-adjust) <sup><small>MDN</small></sup>
-   [`print-color-adjust`](print-color-adjust.md)
-   [`color`](color.md)
-   [`color-scheme`](color-scheme.md)
