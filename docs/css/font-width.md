---
description: Свойство font-width выбирает обычное, узкое или широкое начертание шрифта. Это современная замена устаревшего font-stretch.
---

# font-width

Свойство **`font-width`** выбирает обычное, узкое или широкое начертание из семейства шрифта.

!!!note "Примечание"

	`font-width` — современная замена [`font-stretch`](font-stretch.md), который остаётся устаревшим псевдонимом. Спецификация предпочитает имя `font-width`, но у `font-stretch` пока шире поддержка браузеров.

## Синтаксис

```css
/* Ключевые слова */
font-width: normal;
font-width: ultra-condensed;
font-width: extra-condensed;
font-width: condensed;
font-width: semi-condensed;
font-width: semi-expanded;
font-width: expanded;
font-width: extra-expanded;
font-width: ultra-expanded;

/* Процентные значения */
font-width: 50%;
font-width: 100%;
font-width: 200%;

/* Общие значения */
font-width: inherit;
font-width: initial;
font-width: revert;
font-width: revert-layer;
font-width: unset;
```

### Значения

`normal`

: Обычное по ширине начертание.

`semi-condensed`, `condensed`, `extra-condensed`, `ultra-condensed`

: Более узкое начертание, чем обычное; самое узкое — `ultra-condensed`.

`semi-expanded`, `expanded`, `extra-expanded`, `ultra-expanded`

: Более широкое начертание, чем обычное; самое широкое — `ultra-expanded`.

`<percentage>`

: Процент от `50%` до `200%` включительно. Отрицательные значения недопустимы.

Соответствие ключевых слов и процентов:

| Ключевое слово | Процент |
|----|----|
| `ultra-condensed` | 50% |
| `extra-condensed` | 62.5% |
| `condensed` | 75% |
| `semi-condensed` | 87.5% |
| `normal` | 100% |
| `semi-expanded` | 112.5% |
| `expanded` | 125% |
| `extra-expanded` | 150% |
| `ultra-expanded` | 200% |

## Описание

Некоторые семейства шрифтов содержат начертания уже обычного (*condensed*) или шире обычного (*expanded*). Если таких начертаний нет, свойство не действует.

Если точного совпадения нет, значения меньше `100%` выбирают узкое начертание, а значения `100%` и больше — широкое. Inconsolata как вариативный шрифт покрывает диапазон от `50%` до `200%`. Anek Malayalam поддерживает ширины от `75%` до `125%`; значения вне диапазона выбирают ближайшее начертание.

Пока поддержка `font-width` ограничена, можно указать [`font-stretch`](font-stretch.md) перед `font-width` как запасной вариант.

## Спецификации

-   [CSS Fonts Module Level 4](https://drafts.csswg.org/css-fonts/#propdef-font-width)

## Поддержка браузерами

<bndby-browser-compat feature="css.properties.font-width"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <p class="condensed">слон и ящерица</p>
    <p class="normal">слон и ящерица</p>
    <p class="expanded">слон и ящерица</p>
    ```

=== "CSS"

    ```css
    @font-face {
    	src: url("/shared-assets/fonts/LeagueMono-VF.ttf") format("truetype");
    	font-family: "LeagueMonoVariable";
    	font-style: normal;
    }

    p {
    	font: 1.5rem "LeagueMonoVariable", sans-serif;
    }

    .condensed {
    	font-width: 50%;
    }

    .normal {
    	font-width: 100%;
    }

    .expanded {
    	font-width: 200%;
    }
    ```

## Ссылки

-   Свойство [`font-width`](https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-width) <sup><small>MDN</small></sup>
-   [`font-stretch`](font-stretch.md)
-   [`font-style`](font-style.md)
-   [`font-weight`](font-weight.md)
-   [`@font-face`](font-face.md)
