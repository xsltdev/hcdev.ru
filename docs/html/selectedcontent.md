---
description: Тег selectedcontent отображает содержимое выбранного пункта option внутри закрытого списка select и нужен для полностью настраиваемых списков
---

# &lt;selectedcontent&gt;

Тег **`<selectedcontent>`** отображает содержимое текущего выбранного [`<option>`](option.md) внутри закрытого [`<select>`](select.md). Элемент помещают в первую дочернюю кнопку списка и используют вместе с настраиваемыми списками выбора.

Браузер копирует в `<selectedcontent>` содержимое выбранного пункта с помощью `cloneNode()`. Когда выбор меняется, содержимое элемента заменяется клоном нового [`<option>`](option.md).

!!! warning "Ограниченная поддержка"

    Элемент относится к настраиваемым спискам `<select>` и поддерживается не во всех браузерах. Перед использованием в рабочем проекте проверьте таблицу совместимости.

## Поддержка браузерами

<p class="ciu_embed" data-feature="customizable-select" data-periods="future_1,current,past_1,past_2">
  <a href="http://caniuse.com/#feat=customizable-select">Can I Use customizable-select?</a> Data on support for the customizable-select feature across the major browsers from caniuse.com.
</p>

??? info "Формы"

    <div class="col4" markdown="1">

    - [button](button.md)
    - [datalist](datalist.md)
    - [fieldset](fieldset.md)
    - [form](form.md)
    - [input](input.md)
    - [label](label.md)
    - [legend](legend.md)
    - [meter](meter.md)
    - [optgroup](optgroup.md)
    - [option](option.md)
    - [output](output.md)
    - [progress](progress.md)
    - [select](select.md)
    - **selectedcontent**
    - [textarea](textarea.md)

    </div>

## Синтаксис

```html
<select>
    <button>
        <selectedcontent></selectedcontent>
    </button>
    <option>Пункт 1</option>
    <option>Пункт 2</option>
</select>
```

`<selectedcontent>` должен быть единственным содержимым [`<button>`](button.md), а сама кнопка — первым дочерним элементом [`<select>`](select.md). Остальные пункты задаются элементами [`<option>`](option.md) после этой пары.

Закрывающий тег обязателен.

## Атрибуты

Для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Как работает элемент

Кнопка внутри `<select>` по умолчанию инертна, поэтому содержимое `<selectedcontent>` нельзя сфокусировать или активировать отдельно.

Стили кнопки не меняют оформление клонированного пункта. Можно отдельно настроить, как выбранное значение выглядит в закрытом списке. Например, скрыть изображения в кнопке, оставив их в выпадающем перечне:

```css
selectedcontent img {
    display: none;
}
```

!!! warning "Предупреждение"

    Браузер обновляет `<selectedcontent>` только при смене выбранного пункта. Если после отрисовки изменить содержимое уже выбранного [`<option>`](option.md), клон сам не обновится. Это особенно заметно во фреймворках, которые меняют пункты списка после первой отрисовки.

Если кнопку или `<selectedcontent>` не указать, браузер создаст неявную кнопку для показа выбранного значения. Такую запасную кнопку нельзя выбрать селекторами `button` или `selectedcontent`.

## Спецификации

-   [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/form-elements.html#the-selectedcontent-element)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>selectedcontent</title>
        <style>
            select,
            select::picker(select) {
                appearance: base-select;
            }
            selectedcontent .icon {
                display: none;
            }
        </style>
    </head>
    <body>
        <form>
            <p>
                <label for="pet-select"
                    >Выберите питомца:</label
                >
                <select id="pet-select">
                    <button>
                        <selectedcontent></selectedcontent>
                    </button>
                    <option value="">
                        Выберите питомца
                    </option>
                    <option value="cat">
                        <span
                            class="icon"
                            aria-hidden="true"
                            >🐱</span
                        >
                        <span class="option-label"
                            >Кошка</span
                        >
                    </option>
                    <option value="dog">
                        <span
                            class="icon"
                            aria-hidden="true"
                            >🐶</span
                        >
                        <span class="option-label"
                            >Собака</span
                        >
                    </option>
                </select>
            </p>
        </form>
    </body>
</html>
```

В браузерах без поддержки настраиваемых списков конструкция `<button><selectedcontent></selectedcontent></button>` игнорируется, а список работает как обычный [`<select>`](select.md).

## Ссылки

-   Тег [`<selectedcontent>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/selectedcontent) <sup><small>MDN</small></sup>
-   Тег [`<select>`](select.md)
-   Тег [`<option>`](option.md)
