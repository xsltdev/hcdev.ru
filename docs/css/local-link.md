---
description: Псевдокласс :local-link находит ссылку на тот же документ. Псевдокласс экспериментальный, браузеры его пока не поддерживают.
---

# :local-link

Псевдокласс **`:local-link`** находит ссылку на тот же документ: элемент, который является исходным якорем гиперссылки, чей абсолютный URL совпадает с URL документа этого элемента. Псевдокласс экспериментальный. Сейчас его не поддерживает ни один браузер.

```css
/* Находит любой <a>, который ведёт на текущий документ */
a:local-link {
	color: green;
}
```

## Синтаксис

```css
:local-link {
	/* ... */
}
```

## Спецификации

-   [Selectors Level 5](https://drafts.csswg.org/selectors-5/#local-link-pseudo)

## Поддержка браузерами

Данные о поддержке смотрите в MDN: ключ совместимости для этого псевдокласса пока не задан. По сведениям MDN, сейчас функцию не поддерживает ни один браузер.

## Пример

=== "HTML"

    ```html
    <a href="#target">Это ссылка на текущую страницу.</a><br />
    <a href="https://example.com">Это внешняя ссылка</a><br />
    ```

=== "CSS"

    ```css
    a:local-link {
    	color: green;
    }
    ```

## Ссылки

-   Псевдокласс [`:local-link`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:local-link) <sup><small>MDN</small></sup>
-   [`:link`](link.md)
-   [`:visited`](visited.md)
-   [`:hover`](hover.md)
-   [`:active`](active.md)
-   [`:any-link`](any-link.md)
