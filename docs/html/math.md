---
description: Тег math является корневым элементом MathML и позволяет встроить математическую формулу прямо в HTML-документ
---

# &lt;math&gt;

Тег **`<math>`** — корневой элемент MathML. Любая корректная формула MathML должна быть обёрнута в этот элемент. Вкладывать один `<math>` в другой нельзя, а остальные элементы MathML внутри него допустимы в любом количестве.

В HTML элемент позволяет показать формулу без картинки: браузер сам выстраивает дроби, индексы, корни и другие конструкции.

## Синтаксис

```html
<math>
    ...
</math>
```

Закрывающий тег обязателен.

## Атрибуты

`display`

: Режим отображения: `inline` для формулы в строке или `block` для формулы отдельным блоком.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

## Спецификации

-   [MathML Core](https://w3c.github.io/mathml-core/#the-top-level-math-element)
-   [HTML Living Standard](https://html.spec.whatwg.org/multipage/embedded-content.html#mathml)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>math</title>
    </head>
    <body>
        <p>
            Формула площади круга:
            <math>
                <mi>S</mi>
                <mo>=</mo>
                <mi>π</mi>
                <msup>
                    <mi>r</mi>
                    <mn>2</mn>
                </msup>
            </math>
        </p>
        <math display="block">
            <mfrac>
                <mrow>
                    <mo>−</mo>
                    <mi>b</mi>
                    <mo>±</mo>
                    <msqrt>
                        <msup>
                            <mi>b</mi>
                            <mn>2</mn>
                        </msup>
                        <mo>−</mo>
                        <mn>4</mn>
                        <mi>a</mi>
                        <mi>c</mi>
                    </msqrt>
                </mrow>
                <mrow>
                    <mn>2</mn>
                    <mi>a</mi>
                </mrow>
            </mfrac>
        </math>
    </body>
</html>
```

## Ссылки

-   Тег [`<math>`](https://developer.mozilla.org/en-US/docs/Web/MathML/Reference/Element/math) <sup><small>MDN</small></sup>
