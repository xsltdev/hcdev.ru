---
description: Свойство text-autospace-size задаёт размер пробела, который text-autospace добавляет между CJK-символами и буквами или цифрами других письменностей. Свойство экспериментальное.
---

# text-autospace-size

Свойство **`text-autospace-size`** задаёт размер пробела, который свойство [`text-autospace`](text-autospace.md) добавляет между китайскими, японскими и корейскими (CJK) символами и буквами или цифрами других письменностей. Свойство экспериментальное.

## Синтаксис

```css
/* Числовые значения */
text-autospace-size: 0.125;
text-autospace-size: 0.25;
text-autospace-size: 0;

/* Общие значения */
text-autospace-size: inherit;
text-autospace-size: initial;
text-autospace-size: revert;
text-autospace-size: revert-layer;
text-autospace-size: unset;
```

### Значения

`<number>`

: Размер пробела как доля ширины CJK-иероглифа, которую представляет единица `ic`. Начальное значение — `0.125`. Отрицательные значения недопустимы.

## Описание

Свойство `text-autospace-size` задаёт размер пробела, который `text-autospace` добавляет между CJK-символами и буквами или цифрами других письменностей. Оно действует только когда браузер добавляет интервал между идеограммами и неиероглифическими буквами или цифрами, то есть пока `text-autospace` не равно `no-autospace`. Значение не влияет на пробелы вокруг пунктуации.

Значение — неотрицательное число, задающее размер добавляемого пробела относительно размера иероглифа. Начальное значение `0.125` добавляет `0.125ic`, то есть одну восьмую иероглифа между иероглифом и неиероглифическими буквами или цифрами. Отрицательные значения недопустимы, а `0` не добавляет пробела.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-text-autospace-size)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-autospace-size"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p lang="zh">HTML超文本标记语言</p>
    <p lang="zh" class="wide">HTML超文本标记语言</p>
    ```

=== "CSS"

    ```css
    p {
    	margin: 0;
    	text-autospace: normal;
    	font: 2rem sans-serif;
    }

    .wide {
    	text-autospace-size: 0.25;
    }
    ```

Оба абзаца содержат один и тот же смешанный текст и используют `text-autospace: normal`. Во втором абзаце `text-autospace-size: 0.25` удваивает пробел между «HTML» и китайскими символами по сравнению со значением по умолчанию `0.125`.

## Ссылки

-   Свойство [`text-autospace-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-autospace-size) <sup><small>MDN</small></sup>
-   [`text-autospace`](text-autospace.md)
-   [`text-spacing-trim`](text-spacing-trim.md)
