---
description: Свойство dynamic-range-limit задаёт максимальную яркость содержимого с расширенным динамическим диапазоном (HDR).
---

# dynamic-range-limit

Свойство **`dynamic-range-limit`** задаёт максимальную яркость, допустимую для содержимого с расширенным динамическим диапазоном (HDR).

## Синтаксис

```css
/* Ключевые слова */
dynamic-range-limit: standard;
dynamic-range-limit: no-limit;
dynamic-range-limit: constrained;

/* Функция dynamic-range-limit-mix() */
dynamic-range-limit: dynamic-range-limit-mix(standard 70%, no-limit 30%);

/* Общие значения */
dynamic-range-limit: inherit;
dynamic-range-limit: initial;
dynamic-range-limit: revert;
dynamic-range-limit: revert-layer;
dynamic-range-limit: unset;
```

### Значения

`standard`

: Максимальная яркость равна опорному белому HDR, то есть CSS-цвету `white`.

`no-limit`

: Максимальная яркость значительно выше опорного белого HDR. Точный уровень не задан. Это начальное значение.

`constrained`

: Максимальная яркость немного выше опорного белого HDR, чтобы смесь содержимого SDR и HDR можно было комфортно смотреть вместе. Точный уровень не задан.

`dynamic-range-limit-mix()`

: Задаёт пользовательский предел как комбинацию ключевых слов пропорционально указанным процентам. Функция принимает две или больше пар: ключевое слово `dynamic-range-limit` или вложенный вызов `dynamic-range-limit-mix()` и процент.

## Описание

Динамический диапазон — это разница яркости между самыми светлыми и самыми тёмными участками содержимого. Его измеряют в фотографических ступенях: увеличение на одну ступень означает удвоение яркости.

Обычное веб-содержимое использует стандартный динамический диапазон (SDR), где самый яркий цвет совпадает с CSS-цветом `white`. В HDR яркость может превышать этот белый. Стандартный CSS-`white` в терминологии HDR называют опорным белым HDR.

Насколько пиковая яркость белого может превысить опорный белый HDR, называют запасом HDR (*HDR headroom*). У SDR-содержимого этот запас равен `0`. Старые мониторы тоже могут иметь запас `0`, новые — больше нуля.

Яркость HDR может быть резкой, особенно если на странице смешаны HDR и SDR. Свойство `dynamic-range-limit` позволяет ограничить яркость: например, миниатюры в галерее можно привести к `standard` или `constrained`, либо задать пользовательский предел через `dynamic-range-limit-mix()`. При просмотре одного изображения можно вернуть `no-limit`.

## Спецификации

-   [CSS Color HDR Module Level 1](https://drafts.csswg.org/css-color-hdr/#the-dynamic-range-limit-property)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.dynamic-range-limit"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <img
    	src="https://mdn.github.io/shared-assets/images/examples/ultra-hdr.jpg"
    	alt="Платформа станции метро с яркими белыми потолочными светильниками"
    	tabindex="0" />
    ```

=== "CSS"

    ```css
    img {
    	dynamic-range-limit: standard;
    	transition: dynamic-range-limit 0.6s;
    }

    img:hover,
    img:focus {
    	dynamic-range-limit: no-limit;
    }
    ```

По умолчанию изображение ограничено яркостью SDR. При наведении или фокусе оно переходит к полной HDR-яркости, если дисплей это позволяет.

## Ссылки

-   Свойство [`dynamic-range-limit`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/dynamic-range-limit) <sup><small>MDN</small></sup>
-   [`color`](color.md)
