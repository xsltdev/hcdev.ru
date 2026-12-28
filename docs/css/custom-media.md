---
description: Правило @custom-media задаёт псевдонимы для длинных или сложных медиазапросов. Правило экспериментальное.
---

# @custom-media

Правило **`@custom-media`** задаёт псевдонимы для длинных или сложных медиазапросов. Вместо повторения одного и того же `<media-query-list>` в нескольких правилах [`@media`](media.md) условие можно определить один раз и ссылаться на него по имени. Правило экспериментальное.

## Синтаксис

```css
@custom-media <extension-name> [ <media-query-list> | true | false ];

@custom-media --media-query-name (width < 1200px);
@custom-media --media-query-name (width < 1200px), (orientation: portrait);
```

### Значения

`<extension-name>`

: Имя пользовательского медиазапроса в виде `dashed-ident`.

Представляемое значение

: Значение, на которое ссылается псевдоним. Возможные варианты:

-   `<media-query-list>` — список значений `<media-query>` через запятую;
-   `true` — условие всегда истинно;
-   `false` — условие всегда ложно.

## Описание

В адаптивных интерфейсах одно и то же медиаусловие часто повторяется в нескольких правилах `@media`, иногда в разных файлах. Дублирование повышает риск ошибок и усложняет правки: при изменении условия приходится искать и обновлять каждое вхождение.

`@custom-media` позволяет объявить условие один раз и дальше использовать псевдоним. Чтобы изменить точку останова, достаточно правки в одном месте.

Пользовательские медиазапросы можно составлять из других, ссылаясь на их имена внутри условий. Запрос не может ссылаться сам на себя и не может входить в циклическую цепочку. Любая циклическая зависимость, прямая или косвенная, делает недействительными все запросы в этом цикле.

Если несколько правил `@custom-media` задают одно и то же имя `<dashed-ident>`, используется правило, которое находится в области видимости в момент вычисления `@media`. Более ранние ссылки не обновляются задним числом, когда позже объявляется новое правило с тем же именем.

Пользовательские медиазапросы принимают полный набор логических операторов CSS: `not`, `and` и `or`, в том числе запятую как вариант `or`.

```css
@custom-media --no-script not (scripting);

@media (--no-script) {
}

@custom-media --medium-screen (min-width: 40em) and (max-width: 60em);

@media (--medium-screen) {
}

@custom-media --screen-or-print screen, print;
@custom-media --narrow-or-tall (width < 600px) or (height > 800px);

@media (--screen-or-print) {
}

@media (--narrow-or-tall) {
}
```

## Спецификации

-   [Media Queries Level 5](https://drafts.csswg.org/mediaqueries-5/#at-ruledef-custom-media)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.custom-media"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="container">Содержимое</div>
    ```

=== "CSS"

    ```css
    @custom-media --mobile-screen (width < 480px);
    @custom-media --laptop-screen (width < 1024px);
    @custom-media --widescreen (width > 1441px);

    .container {
    	padding: 1rem;
    }

    @media (--mobile-screen) {
    	.container {
    		padding: 0.5rem;
    	}
    }

    @media (--laptop-screen) {
    	.container {
    		max-width: 1200px;
    	}
    }

    @media (--widescreen) {
    	.container {
    		max-width: 1400px;
    		padding: 2rem;
    	}
    }
    ```

Точки останова собраны в одном месте: при изменении условия достаточно обновить соответствующее правило `@custom-media`.

!!!note "Примечание"

	Поведение переопределения `@custom-media` ещё обсуждается в спецификации CSS и может измениться.

## Ссылки

-   Правило [`@custom-media`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@custom-media) <sup><small>MDN</small></sup>
-   [`@media`](media.md)
-   [`@import`](import.md)
