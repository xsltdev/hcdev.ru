---
description: Правило @layer объявляет каскадный слой и задаёт порядок приоритета, если слоёв несколько.
---

# @layer

Правило **`@layer`** объявляет каскадный слой и может задавать порядок приоритета, если каскадных слоёв несколько.

## Синтаксис

```css
/* Инструкции */
@layer layer-name;
@layer layer-name, layer-name, layer-name;

/* Блоки */
@layer {
	/* правила */
}
@layer layer-name {
	/* правила */
}
```

`layer-name`

: Имя каскадного слоя.

## Описание

Правила внутри каскадного слоя участвуют в каскаде вместе, что даёт больше контроля над порядком применения стилей. Стили вне слоёв всегда перекрывают стили именованных и безымянных слоёв.

Порядок приоритета среди обычных объявлений: слой, объявленный первым, имеет наименьший приоритет, а объявленный последним — наибольший. Для объявлений с `!important` порядок слоёв обратный.

Правило `@layer` создаёт слой тремя способами.

Первый способ — блок с именем:

```css
@layer utilities {
	.padding-sm {
		padding: 0.5rem;
	}

	.padding-lg {
		padding: 0.8rem;
	}
}
```

Второй способ — инструкция, которая объявляет один или несколько слоёв без стилей:

```css
@layer utilities;
@layer theme, layout, utilities;
```

Начальный порядок объявления слоёв задаёт приоритет. Если конфликтующие правила есть в `theme` и `utilities`, победит правило из `utilities`, даже если у него меньшая специфичность. После установки порядка слоёв специфичность и порядок появления уже не решают конфликт между слоями.

!!!note "Примечание"

	После объявления имён слоёв можно снова указать то же имя и добавить правила. Стили дописываются в слой, а порядок слоёв не меняется.

Третий способ — безымянный слой:

```css
@layer {
	p {
		margin-block: 1rem;
	}
}
```

Безымянные слои получают приоритет в порядке создания. Их нельзя позже дополнить по имени.

Слои можно вкладывать. Вложенный слой записывают через точку: `framework.layout`.

## Спецификации

-   [CSS Cascading and Inheritance Level 5](https://drafts.csswg.org/css-cascade-5/#layering)

## Поддержка браузерами

<bndby-browser-compat feature="css.at-rules.layer"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="alert">Осторожно: зомби</p>
    ```

=== "CSS"

    ```css
    @layer module, state;

    @layer state {
    	.alert {
    		background-color: brown;
    	}

    	p {
    		border: medium solid limegreen;
    	}
    }

    @layer module {
    	.alert {
    		border: medium solid violet;
    		background-color: yellow;
    		color: white;
    	}
    }
    ```

Слой `state` объявлен позже `module`, поэтому его `background-color` побеждает, даже если правила модуля идут ниже в таблице стилей.

## Ссылки

-   Правило [`@layer`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@layer) <sup><small>MDN</small></sup>
-   [`!important`](important.md)
-   [`@import`](import.md)
