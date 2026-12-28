---
description: Свойство hyphenate-limit-lines ограничивает число подряд идущих строк, которые заканчиваются переносом слова.
---

# hyphenate-limit-lines

Свойство **`hyphenate-limit-lines`** задаёт максимальное число подряд идущих строк с переносом в элементе. Свойство экспериментальное.

## Синтаксис

```css
/* Ключевое слово */
hyphenate-limit-lines: no-limit;

/* Значения <integer> */
hyphenate-limit-lines: 2;
hyphenate-limit-lines: 1;
hyphenate-limit-lines: 0;

/* Общие значения */
hyphenate-limit-lines: inherit;
hyphenate-limit-lines: initial;
hyphenate-limit-lines: revert;
hyphenate-limit-lines: revert-layer;
hyphenate-limit-lines: unset;
```

### Значения

`no-limit`

: Число подряд идущих строк с переносом не ограничено. Это значение по умолчанию.

`integer`

: Неотрицательное целое (`0` или больше) — максимум подряд идущих строк, которые могут заканчиваться перенесённым словом.

## Описание

В узком или выключенном по ширине тексте браузер может переносить слова на нескольких строках подряд. Длинная «лестница» переносов ухудшает чтение, поэтому руководства часто советуют ограничивать её двумя-тремя строками.

Значение `2` допускает не больше двух подряд идущих строк с переносом. Значение `0` запрещает любой строке заканчиваться переносом и фактически отключает переносы. Отрицательные значения недопустимы.

После достижения лимита следующая строка разрывается в обычной точке, например по пробелу. Если строка заполняется раньше разрыва, текст может выйти за контейнер. После строки без переноса счёт начинается заново.

Свойство действует только при включённых переносах, например при `hyphens: auto` или мягких переносах (`&shy;`) вместе с `hyphens: manual`.

Если [`overflow-wrap`](overflow-wrap.md) равно `break-word` или `anywhere`, слово, которое не помещается, всё ещё может быть разорвано даже после достижения лимита. В этом случае браузер может разорвать слово без дефиса или проигнорировать ограничение.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#propdef-hyphenate-limit-lines)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.hyphenate-limit-lines"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">
    	<p class="no-limit" lang="en">
    		The word pneumonoultramicroscopicsilicovolcanoconiosis names a lung disease.
    	</p>
    	<p class="limit-1" lang="en">
    		The word pneumonoultramicroscopicsilicovolcanoconiosis names a lung disease.
    	</p>
    </div>
    ```

=== "CSS"

    ```css
    .container {
    	display: flex;
    	flex-wrap: wrap;
    	gap: 1rem;
    }

    p {
    	margin: 0;
    	padding: 0.5rem;
    	border: 2px dashed #999999;
    	font-size: 1.25rem;
    	width: 10em;
    	hyphens: auto;
    }

    .no-limit {
    	hyphenate-limit-lines: no-limit;
    }

    .limit-1 {
    	hyphenate-limit-lines: 1;
    }
    ```

При `no-limit` длинное слово переносится столько раз, сколько нужно. При `1` после первого переноса остаток слова выходит за контейнер.

## Ссылки

-   Свойство [`hyphenate-limit-lines`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/hyphenate-limit-lines) <sup><small>MDN</small></sup>
-   [`hyphens`](hyphens.md)
-   [`hyphenate-character`](hyphenate-character.md)
-   [`hyphenate-limit-chars`](hyphenate-limit-chars.md)
-   [`overflow-wrap`](overflow-wrap.md)
