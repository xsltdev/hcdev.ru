---
description: Свойство text-wrap-style задаёт способ выбора точек переноса текста внутри элемента: баланс строк, более качественную типографику или стабильность при редактировании.
---

# text-wrap-style

Свойство **`text-wrap-style`** управляет тем, как текст внутри элемента переносится на новые строки, и предлагает разные способы выбрать места разрыва, чтобы содержимое поместилось в блочный элемент.

## Синтаксис

```css
/* Ключевые слова */
text-wrap-style: auto;
text-wrap-style: balance;
text-wrap-style: pretty;
text-wrap-style: stable;

/* Общие значения */
text-wrap-style: inherit;
text-wrap-style: initial;
text-wrap-style: revert;
text-wrap-style: revert-layer;
text-wrap-style: unset;
```

### Значения

`auto`

: Текст переносится наиболее производительным для браузера способом и не учитывает число символов.

`balance`

: Текст переносится так, чтобы лучше сбалансировать число символов в каждой строке и улучшить качество вёрстки и читаемость. Поскольку подсчёт символов и их распределение по нескольким строкам вычислительно дороги, это значение поддерживается только для блоков текста с ограниченным числом строк (не больше шести в Chromium и не больше десяти в Firefox).

`pretty`

: Текст переносится более медленным алгоритмом, который предпочитает качество вёрстки скорости. Значение предназначено для основного текста, когда хорошая типографика важнее производительности, например чтобы уменьшить число висячих строк.

`stable`

: Текст переносится так, что при редактировании содержимого строки выше редактируемой остаются на месте, а не пересобирается весь блок текста.

Спецификация также определяет значение `avoid-orphans`, при котором браузеры учитывают больше одной строки при выборе разрывов, чтобы избежать слишком коротких последних строк. Это значение пока не поддерживает ни один браузер.

## Описание

Свойство `text-wrap-style` подсказывает браузеру, как вставлять мягкие переносы строк, когда перенос разрешён. Каждое значение задаёт свой подход к переносу, балансируя скорость, качество, стиль вёрстки и стабильность.

Когда перенос разрешён — обычное поведение, потому что значение по умолчанию свойства [`text-wrap-mode`](text-wrap-mode.md) равно `wrap`, — одиночное ключевое слово `text-wrap-style` задаёт, _как_ автор хочет переносить текст. Значения не влияют на то, где существует точка мягкого переноса, а только на то, как браузер выбирает среди них. Если `text-wrap-mode` равно `nowrap`, это свойство не действует.

### Выбор значения

Выбор значения `text-wrap-style` зависит от ожидаемого числа строк, от того, является ли текст `contenteditable`, и от того, что важнее: внешний вид или производительность.

Когда оформляемое содержимое ограничено небольшим числом строк, например заголовки, подписи и цитаты, можно добавить `text-wrap-style: balance`, чтобы сбалансировать число символов в строках. Поскольку браузеры ограничивают число строк, на которые действует это свойство, влияние на производительность невелико.

Для более длинных фрагментов текста можно использовать `text-wrap-style: pretty`. Значение `pretty` снижает производительность, поэтому его стоит применять к длинным блокам текста только когда вёрстка важнее скорости.

Значение `stable` улучшает работу с содержимым `contenteditable`: при правке предыдущие строки в редактируемой области остаются стабильными.

## Спецификации

-   [CSS Text Module Level 4](https://drafts.csswg.org/css-text-4/#text-wrap-style)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.text-wrap-style"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <h2>Unbalanced</h2>
    <p>
    	Lorem ipsum dolor sit amet consectetur adipisicing elit. Velit, ad. Impedit
    	adipisci rerum modi praesentium atque aperiam vitae nesciunt consectetur
    	assumenda deleniti repudiandae perferendis sed odio doloremque, aliquid natus
    	laboriosam?
    </p>
    <h2>Balanced</h2>
    <p class="balanced">
    	Lorem ipsum dolor sit amet consectetur adipisicing elit. Velit, ad. Impedit
    	adipisci rerum modi praesentium atque aperiam vitae nesciunt consectetur
    	assumenda deleniti repudiandae perferendis sed odio doloremque, aliquid natus
    	laboriosam?
    </p>
    ```

=== "CSS"

    ```css
    p {
    	max-width: 60ch;
    }

    .balanced {
    	text-wrap-style: balance;
    }
    ```

Первый абзац использует значение по умолчанию `auto`, второй — `balance`, поэтому строки второго абзаца ближе по длине.

## Ссылки

-   Свойство [`text-wrap-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-wrap-style) <sup><small>MDN</small></sup>
-   [`text-wrap`](text-wrap.md)
-   [`text-wrap-mode`](text-wrap-mode.md)
-   [`hyphens`](hyphens.md)
-   [`hyphenate-limit-chars`](hyphenate-limit-chars.md)
