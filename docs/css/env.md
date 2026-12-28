---
description: Функция env() подставляет значение переменной окружения, заданной браузером, или динамическое значение для внешнего SVG.
---

# env()

Функция **`env()`** подставляет в CSS значение переменной окружения, заданной браузером. Её также можно использовать для динамических значений во внешних SVG-файлах, которые обновляются свойством `link-parameters`.

## Синтаксис

```css
/* Без запасного значения */
env(safe-area-inset-top);
env(titlebar-area-width);
env(viewport-segment-right 0 0);

/* С запасным значением */
env(safe-area-inset-right, 1em);
env(titlebar-area-y, 40px);
env(viewport-segment-width 0 0, 40%);
```

### Значения

`<environment-variable>`

: Имя переменной окружения. Для массивоподобных переменных после имени указываются целочисленные индексы. Имена чувствительны к регистру. Среди них: `safe-area-inset-*`, `safe-area-max-inset-*`, `titlebar-area-*`, `keyboard-inset-*`, `preferred-text-scale` и `viewport-segment-*`.

`<dashed-ident>`

: Пользовательская переменная, которую можно обновлять функцией `param()`.

`<fallback>`

: Запасное значение, если переменная не существует. Всё после первой запятой считается запасным значением.

## Описание

Функцию `env()` можно использовать как значение свойства или как часть значения, в том числе в медиазапросах. Запасное значение может быть другой функцией `env()`.

Имена `safe-area-inset-*` задают безопасные отступы от краёв области просмотра, чтобы содержимое не обрезалось формой экрана. Имена `titlebar-area-*` описывают область заголовка в настольных PWA с Window Controls Overlay. Имена `viewport-segment-*` описывают сегменты складных устройств: после имени указываются горизонтальный и вертикальный индексы, начиная с `0 0`.

Переменная `preferred-text-scale` отражает пользовательский коэффициент масштаба шрифта. Если в документе задан `<meta name="text-scale" content="scale">`, одновременное использование `env(preferred-text-scale)` с относительными единицами может применить масштабирование дважды.

## Спецификации

-   [CSS Environment Variables Module Level 1](https://drafts.csswg.org/css-env/#env-function)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.env"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <main>Основное содержимое приложения</main>
    <footer>
    	<button>Сюда</button>
    	<button>Или сюда</button>
    </footer>
    ```

=== "CSS"

    ```css
    body {
    	display: flex;
    	flex-direction: column;
    	min-height: 100vh;
    	font: 1em system-ui;
    }

    main {
    	flex: 1;
    	padding: 1em;
    }

    footer {
    	position: sticky;
    	bottom: 0;
    	display: flex;
    	gap: 1em;
    	background: black;
    	padding: 1em 1em calc(1em + env(safe-area-inset-bottom));
    }

    button {
    	padding: 1em;
    	width: 100%;
    	border: none;
    }
    ```

Нижний отступ учитывает `safe-area-inset-bottom`, чтобы кнопки не перекрывались системными уведомлениями.

## Ссылки

-   Функция [`env()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/env) <sup><small>MDN</small></sup>
-   [`var()`](var.md)
