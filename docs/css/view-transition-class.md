---
description: Свойство view-transition-class задаёт выбранным элементам один или несколько идентифицирующих классов для стилизации их переходов представления.
---

# view-transition-class

Свойство **`view-transition-class`** задаёт выбранным элементам один или несколько идентифицирующих классов (`custom-ident`) и даёт дополнительный способ стилизовать переходы представления этих элементов.

## Синтаксис

```css
/* Примеры значений <custom-ident> */
view-transition-class: card;
view-transition-class: card fast-slide;

/* Ключевое слово */
view-transition-class: none;

/* Общие значения */
view-transition-class: inherit;
view-transition-class: initial;
view-transition-class: revert;
view-transition-class: revert-layer;
view-transition-class: unset;
```

### Значения

`<custom-ident>`

: Идентифицирующее имя, по которому выбирают псевдоэлементы перехода представления для стилизации. В отличие от [`view-transition-name`](view-transition-name.md), класс не обязан быть уникальным и не заставляет элемент участвовать в отдельной группе перехода представления.

`none`

: К именованным псевдоэлементам перехода представления, созданным для этого элемента, класс не применяется.

## Описание

Значение `view-transition-class` даёт крючок для стилизации, похожий на имя класса CSS: одни и те же стили можно применить к нескольким псевдоэлементам перехода представления. Оно не помечает элемент для захвата снимка. Каждому элементу по-прежнему нужно собственное уникальное `view-transition-name`; `view-transition-class` используется только как дополнительный способ стилизовать элементы, у которых уже есть `view-transition-name`.

Свойство `view-transition-class` применяет стили через псевдоэлементы перехода представления, включая `::view-transition-group()`, `::view-transition-image-pair()`, `::view-transition-old()` и `::view-transition-new()`. Это отличается от `view-transition-name`, которое сопоставляет переходы представления между элементом в старом состоянии и соответствующим элементом в новом состоянии.

Пока свойство `view-transition-class` не поддерживается во всех браузерах с переходами представления, для каждого элемента стоит включать собственный `::view-transition-group()`.

## Спецификации

-   [CSS View Transitions Module Level 2](https://drafts.csswg.org/css-view-transitions-2/#view-transition-class-prop)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.view-transition-class"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="card" id="card1">Card 1</div>
    <div class="card" id="card2">Card 2</div>
    <div class="card" id="card3">Card 3</div>
    ```

=== "CSS"

    ```css
    /* У каждого элемента должно быть уникальное view-transition-name */
    #card1 {
    	view-transition-name: card-1;
    }

    #card2 {
    	view-transition-name: card-2;
    }

    #card3 {
    	view-transition-name: card-3;
    }

    /* Но все они могут иметь один и тот же view-transition-class */
    .card {
    	view-transition-class: card;
    }

    /* Одно правило стилизует переходы всех трёх карточек */
    ::view-transition-group(.card) {
    	animation-duration: 0.5s;
    	animation-timing-function: ease-in-out;
    }
    ```

Три карточки имеют уникальные `view-transition-name` (это нужно для сопоставления старого и нового состояний), но общий `view-transition-class`. Так одно правило стилизует все их переходы сразу. В отличие от `view-transition-name`, класс не обязан быть уникальным.

## Ссылки

-   Свойство [`view-transition-class`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/view-transition-class) <sup><small>MDN</small></sup>
-   [`view-transition-name`](view-transition-name.md)
-   [`view-transition-scope`](view-transition-scope.md)
