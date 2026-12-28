---
description: Функция image-set() позволяет браузеру выбрать наиболее подходящее изображение из набора, в первую очередь для экранов с высокой плотностью пикселей.
---

# image-set()

Функция **`image-set()`** позволяет браузеру выбрать наиболее подходящее CSS-изображение из заданного набора, в первую очередь для экранов с высокой плотностью пикселей.

Разрешение и пропускная способность зависят от устройства и сети. Автор передаёт варианты с указанием разрешения или типа, а браузер выбирает подходящий. На медленном соединении устройство с экраном высокого разрешения может предпочесть изображение меньшего разрешения.

## Синтаксис

```css
/* Выбор по разрешению */
image-set(
	"image1.jpg" 1x,
	"image2.jpg" 2x
);

image-set(
	url("image1.jpg") 1x,
	url("image2.jpg") 2x
);

/* Выбор градиента по разрешению */
image-set(
	linear-gradient(blue, white) 1x,
	linear-gradient(blue, green) 2x
);

/* Выбор по поддерживаемому формату */
image-set(
	url("image1.avif") type("image/avif"),
	url("image2.jpg") type("image/jpeg")
);
```

### Значения

`<image>`

: Любой тип изображения, кроме набора изображений. Функцию `image-set()` нельзя вкладывать в другую `image-set()`.

`<string>`

: URL изображения.

`<resolution>`

: Разрешение: `x` или `dppx`, `dpi`, `dpcm`. У каждого изображения в наборе должно быть уникальное разрешение.

`type(<string>)`

: Строка MIME-типа, например `"image/jpeg"`.

## Описание

Браузеры не передают вспомогательным технологиям специальных сведений о фоновых изображениях. Если изображение несёт важную информацию, её лучше описать в документе семантически.

## Спецификации

-   [CSS Images Module Level 4](https://drafts.csswg.org/css-images-4/#image-set-notation)

## Поддержка браузерами

<bndby-browser-compat feature="css.types.image.image-set"></bndby-browser-compat>

## Пример

=== "HTML"

    ```html
    <div class="box"></div>
    ```

=== "CSS"

    ```css
    .box {
    	width: 400px;
    	height: 200px;
    	background-repeat: no-repeat;
    	background-size: cover;
    	background-image: image-set(
    		url("balloons-small.jpg") 1x,
    		url("balloons-landscape.jpg") 2x
    	);
    }
    ```

На обычном экране браузер выберет вариант `1x`, на экране с удвоенной плотностью — `2x`.

## Ссылки

-   Функция [`image-set()`](https://developer.mozilla.org/docs/Web/CSS/Reference/Values/image/image-set) <sup><small>MDN</small></sup>
-   [`image()`](image.md)
-   [`element()`](element.md)
-   [`cross-fade()`](cross-fade.md)
-   [`url()`](url.md)
-   [`background-image`](background-image.md)
