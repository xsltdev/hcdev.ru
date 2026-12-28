---
description: Свойство text-autospace задаёт автоматические пробелы между китайскими, японскими и корейскими символами и символами других письменностей.
---

# text-autospace

Свойство **`text-autospace`** задаёт пробелы между китайскими, японскими и корейскими (CJK) символами и символами других письменностей.

Во многих типографских соглашениях CJK между иероглифами и западными буквами или цифрами нужен небольшой пробел. Раньше авторы вручную вставляли пробельный символ, а `text-autospace` добавляет этот интервал на уровне механизма вёрстки, без лишних символов в тексте.

Размер пробела можно задать свойством [`text-autospace-size`](text-autospace-size.md).

## Синтаксис

```css
text-autospace: normal;
text-autospace: no-autospace;
text-autospace: ideograph-alpha;
text-autospace: ideograph-numeric;
text-autospace: punctuation;
text-autospace: insert;
text-autospace: replace;
text-autospace: ideograph-alpha ideograph-numeric punctuation;
text-autospace: ideograph-alpha ideograph-numeric;
text-autospace: ideograph-alpha ideograph-numeric insert;
text-autospace: auto;

/* Общие значения */
text-autospace: inherit;
text-autospace: initial;
text-autospace: revert;
text-autospace: revert-layer;
text-autospace: unset;
```

### Значения

`normal`

: Включает поведение по умолчанию: автоматические пробелы между CJK- и не-CJK-символами и вокруг пунктуации. По действию совпадает с одновременным применением `ideograph-alpha` и `ideograph-numeric`.

`no-autospace`

: Отключает автоматические пробелы между CJK- и не-CJK-символами.

`ideograph-alpha`

: Добавляет пробелы только между идеографическими символами (например, катаканой и иероглифами) и неиероглифическими буквами (например, латиницей). Между идеографическими символами и неиероглифическими цифрами пробелы не добавляются.

`ideograph-numeric`

: Добавляет пробелы только между идеографическими символами (например, катаканой и иероглифами) и неиероглифическими цифрами. Между идеографическими символами и неиероглифическими буквами пробелы не добавляются.

`punctuation`

: Добавляет неразрывные пробелы вокруг пунктуации согласно типографским соглашениям языка.

`insert`

: Добавляет заданные пробелы только если между идеографическими и неиероглифическими письменностями ещё нет пробелов.

`replace`

: Заменяет существующие пробелы (например, U+0020) между идеографическими и неиероглифическими символами заданным интервалом.

`auto`

: Позволяет браузеру выбрать типографически подходящий интервал. Интервал может различаться в разных браузерах и на разных платформах.

!!!note "Примечание"

	Если не указаны ни `insert`, ни `replace`, поведение совпадает с `insert`.

!!!note "Примечание"

	Свойство суммируется со свойствами [`word-spacing`](word-spacing.md) и [`letter-spacing`](letter-spacing.md). Интервал, заданный `letter-spacing`, добавляется к интервалу, который создаёт `text-autospace`. То же относится к `word-spacing`.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-text-autospace)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-autospace"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="normal" lang="zh">HTML超文本标记语言</p>
    <p class="none" lang="zh">HTML超文本标记语言</p>
    <p class="alpha" lang="zh">HTML超文本标记语言 2026</p>
    ```

=== "CSS"

    ```css
    p {
    	margin: 0;
    	font: 2rem sans-serif;
    }

    .normal {
    	text-autospace: normal;
    }

    .none {
    	text-autospace: no-autospace;
    }

    .alpha {
    	text-autospace: ideograph-alpha;
    }
    ```

В первом абзаце между «HTML» и китайскими символами появляется небольшой пробел. Во втором автоматические пробелы отключены. В третьем пробел добавляется только между латиницей и иероглифами, но не между цифрами и иероглифами.

## Ссылки

-   Свойство [`text-autospace`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-autospace) <sup><small>MDN</small></sup>
-   [`text-autospace-size`](text-autospace-size.md)
-   [`text-spacing-trim`](text-spacing-trim.md)
-   [`letter-spacing`](letter-spacing.md)
-   [`word-spacing`](word-spacing.md)
