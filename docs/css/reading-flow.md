---
description: Экспериментальное свойство reading-flow меняет порядок чтения и последовательной навигации дочерних элементов блочного, flex- или grid-контейнера.
---

# reading-flow

Экспериментальное свойство **`reading-flow`** позволяет изменить порядок чтения дочерних элементов блочного, flex- или grid-контейнера. Это влияет на порядок озвучивания и на последовательную навигацию, например переход по ссылкам и кнопкам клавишей Tab.

## Синтаксис

```css
/* Ключевые слова */
reading-flow: normal;
reading-flow: flex-visual;
reading-flow: flex-flow;
reading-flow: grid-columns;
reading-flow: grid-rows;
reading-flow: grid-order;
reading-flow: source-order;

/* Общие значения */
reading-flow: inherit;
reading-flow: initial;
reading-flow: revert;
reading-flow: revert-layer;
reading-flow: unset;
```

### Значения

`normal`

: Значение по умолчанию. Порядок чтения совпадает с порядком элементов в DOM.

`flex-visual`

: Действует только на flex-контейнеры. Порядок чтения следует визуальному порядку flex-элементов с учётом `writing-mode`. Поэтому в английском документе с `flex-direction: row-reverse` и `reading-flow: flex-visual` порядок чтения будет слева направо.

`flex-flow`

: Действует только на flex-контейнеры. Порядок чтения следует направлению `flex-flow`.

`grid-columns`

: Действует только на grid-контейнеры. Порядок чтения следует визуальному порядку элементов сетки по столбцам с учётом режима письма.

`grid-rows`

: Действует только на grid-контейнеры. Порядок чтения следует визуальному порядку элементов сетки по строкам с учётом режима письма.

`grid-order`

: Действует только на grid-контейнеры. Если к дочерним элементам применено свойство `order`, порядок чтения следует изменённому порядку элементов. Если `order` не задан, `grid-order` ведёт себя как `normal`.

`source-order`

: Действует на grid-, flex- и блочные контейнеры. Само по себе свойство не меняет порядок: контейнер по-прежнему читается в порядке DOM, но дочерним элементам можно задать `reading-order`.

## Описание

Если `reading-flow` задано значением, отличным от `normal`, контейнер называют контейнером потока чтения.

По умолчанию содержимое читается в исходном порядке DOM. Обычно этот порядок должен совпадать с визуальным. Иногда визуальный порядок или порядок Tab отличается от исходного, например когда flexbox или grid меняют раскладку через медиазапросы. В таком случае `reading-flow` помогает согласовать порядок чтения и перехода с визуальным порядком.

Для более точной настройки внутри контейнера потока чтения можно задать `reading-order` дочерним элементам: они попадут в порядковые группы и будут читаться по возрастанию номера группы.

### Взаимодействие с `tabindex`

Если обычно нефокусируемые дочерние элементы контейнера потока чтения сделать фокусируемыми через `tabindex="0"`, их порядок чтения меняется свойствами `reading-flow` и `reading-order` так же, как у интерактивных элементов вроде [`<a>`](../html/a.md) и [`<button>`](../html/button.md).

Попытки изменить порядок Tab положительными значениями `tabindex` игнорируются: их перекрывают `reading-flow` и `reading-order`. Такие значения `tabindex` обычно не стоит использовать. Свойства `reading-flow` и `reading-order` дают более подходящий способ изменить порядок перехода.

## Спецификации

-   [CSS Display Module Level 4](https://drafts.csswg.org/css-display-4/#reading-flow)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.reading-flow"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <form>
    	<label for="reading-flow">Выберите поток чтения:</label>
    	<select id="reading-flow">
    		<option>normal</option>
    		<option>flex-visual</option>
    		<option>flex-flow</option>
    	</select>
    </form>
    <div class="wrapper">
    	<a href="#">Элемент 1</a>
    	<a href="#">Элемент 2</a>
    	<a href="#">Элемент 3</a>
    </div>
    ```

=== "CSS"

    ```css
    .wrapper {
    	display: flex;
    	flex-direction: row-reverse;
    	reading-flow: normal;
    	gap: 1em;
    }

    a:first-child {
    	order: 1;
    }
    ```

=== "JavaScript"

    ```js
    const selectElem = document.getElementById("reading-flow");
    const wrapperElem = document.querySelector(".wrapper");

    selectElem.addEventListener("change", () => {
    	wrapperElem.style.readingFlow = selectElem.value;
    });
    ```

Визуальный порядок слева направо: «Элемент 1», «Элемент 3», «Элемент 2». При `normal` переход идёт в порядке DOM: 1, 2, 3. При `flex-visual` переход совпадает с визуальным порядком: 1, 3, 2. При `flex-flow` переход следует направлению `row-reverse`: 2, 3, 1.

## Ссылки

-   Свойство [`reading-flow`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/reading-flow) <sup><small>MDN</small></sup>
-   [`reading-order`](reading-order.md)
-   [`order`](order.md)
-   [`flex-direction`](flex-direction.md)
-   [`writing-mode`](writing-mode.md)
