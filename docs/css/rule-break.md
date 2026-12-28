---
description: Экспериментальное сокращённое свойство rule-break задаёт разбиение линий столбцов и строк на сегменты в местах пересечения зазоров.
---

# rule-break

Экспериментальное сокращённое свойство **`rule-break`** задаёт поведение разбиения линий столбцов и строк на сегменты в местах пересечения зазоров строк и столбцов, устанавливая `column-rule-break` и [`row-rule-break`](row-rule-break.md) одним и тем же значением.

Свойство является сокращением для:

-   `column-rule-break`
-   [`row-rule-break`](row-rule-break.md)

## Синтаксис

```css
/* Ключевые слова */
rule-break: none;
rule-break: normal;
rule-break: intersection;

/* Общие значения */
rule-break: inherit;
rule-break: initial;
rule-break: revert;
rule-break: revert-layer;
rule-break: unset;
```

### Значения

`none`

: В местах пересечения линий строк и столбцов разрывов нет: непрерывное оформление рисуется от одного конца каждого зазора до другого.

`normal`

: В flex- и grid-контейнерах ведёт себя как `none`. В многоколоночной раскладке `column-rule-break` ведёт себя как `intersection`, а `row-rule-break` — как `none`. Это значение по умолчанию.

`intersection`

: Линии всегда разбиваются при пересечении зазора. Сегменты начинаются и заканчиваются на краях контейнера и зазоров.

## Описание

Оформление зазоров рисуется в зазоре как один или несколько сегментов между любыми двумя соседними элементами. В зависимости от типа контейнера сегменты по умолчанию могут заканчиваться на краю зазора, либо линии столбцов и строк могут тянуться на всю высоту и ширину контейнера.

При разрыве сегменты по умолчанию начинаются и заканчиваются на краю зазоров. Если размер зазора равен `0`, разрыв может быть незаметен. Свойство `rule-break` определяет, происходит ли разрыв. Размер промежутка на конце каждого сегмента можно изменить свойствами `rule-inset`. Если разрывов нет и линия непрерывна, свойства `rule-inset` влияют только на начало и конец линии у краёв контейнера. При наличии разрывов они влияют на начало и конец каждого сегмента.

В grid-контейнерах по умолчанию сегменты проходят через видимые пересечения. Значение `rule-break: intersection` заставляет сегменты разрываться там, где они иначе пересекались бы.

В flexbox при `flex-direction: row` или `row-reverse` линия строки непрерывна, а сегменты столбцов начинаются и заканчиваются на краю зазоров строк. При `column` или `column-reverse` непрерывна линия столбца, а сегменты строк начинаются и заканчиваются на краю зазоров столбцов. Значение `intersection` разбивает эти непрерывные линии на каждом пересечении.

В многоколоночных контейнерах поведение по умолчанию `normal` различается: сегменты линий столбцов начинаются и заканчиваются при пересечении зазора строки, как при `column-rule-break: intersection`, а линии строк не разбиваются при пересечении зазора столбца, как при `row-rule-break: none`.

## Спецификации

-   [CSS Gaps Module Level 1](https://drafts.csswg.org/css-gaps-1/#propdef-rule-break)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.rule-break"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <ul>
    	<li>1</li>
    	<li>2</li>
    	<li>3</li>
    	<li>4</li>
    	<li>5</li>
    	<li>6</li>
    	<li>7</li>
    	<li>8</li>
    	<li>9</li>
    	<li>10</li>
    	<li>11</li>
    	<li>12</li>
    	<li>13</li>
    	<li>14</li>
    	<li>15</li>
    	<li>16</li>
    </ul>
    ```

=== "CSS"

    ```css
    ul {
    	display: grid;
    	grid-template-columns: repeat(8, 1fr);
    	list-style-type: none;
    	gap: 20px;
    	row-rule: 20px solid palegoldenrod;
    	column-rule: 20px solid olive;
    	rule-break: intersection;
    }
    ```

## Ссылки

-   Свойство [`rule-break`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-break) <sup><small>MDN</small></sup>
-   [`row-rule-break`](row-rule-break.md)
-   [`rule-overlap`](rule-overlap.md)
-   [`rule-visibility-items`](rule-visibility-items.md)
-   [`rule`](rule.md)
