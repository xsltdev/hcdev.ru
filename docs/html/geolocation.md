---
description: Тег geolocation создаёт элемент управления, с помощью которого пользователь может передать странице данные о своём местоположении
---

# &lt;geolocation&gt;

Тег **`<geolocation>`** создаёт интерактивный элемент управления, через который пользователь может передать странице данные о своём местоположении.

Элемент даёт готовый интерфейс браузера, сам запрашивает нужное разрешение и предоставляет API для чтения координат, статуса разрешения и ошибок.

!!! warning "Experimental: Это экспериментальная технология"

    Спецификация этой технологии ещё не стабилизировалась. Перед использованием в рабочем проекте смотрите таблицу совместимости. Синтаксис и поведение экспериментальной технологии могут измениться вслед за спецификацией.

## Поддержка браузерами

Элемент экспериментальный. По данным MDN, поддержка появилась в Chrome 144; в Firefox и Safari элемента пока нет. Актуальная таблица: [MDN Browser compatibility](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/geolocation#browser_compatibility).

??? info "Интерактивные элементы"

    <div class="col4" markdown="1">

    - [details](details.md)
    - [dialog](dialog.md)
    - **geolocation**
    - [menu](menu.md)
    - [summary](summary.md)

    </div>

## Синтаксис

```html
<geolocation>
    <button>Использовать местоположение</button>
</geolocation>
```

Внутрь можно поместить запасное содержимое, например обычную кнопку. Браузеры без поддержки `<geolocation>` покажут это содержимое.

Закрывающий тег обязателен.

## Атрибуты

[`autolocate`](#autolocate)

: Сразу запрашивает координаты при отрисовке элемента, если разрешение уже выдано.

[`watch`](#watch)

: Обновляет координаты при каждом изменении положения устройства.

Также для этого элемента доступны [универсальные атрибуты](uni-attr.md).

### `autolocate`

Логический атрибут. Если разрешение на геолокацию уже выдано, браузер сразу получает координаты при появлении элемента на странице. Если атрибут отсутствует или равен `false`, данные запрашиваются только после действия пользователя. Пока разрешение не выдано, атрибут ни на что не влияет.

### `watch`

Логический атрибут. При значении `true` браузер обновляет координаты каждый раз, когда меняется положение устройства. При значении `false` данные запрашиваются один раз.

## Описание

`<geolocation>` относится к элементам разрешений: браузер сам показывает кнопку и диалог доступа. Если пользователь ранее отказал в доступе или закрыл диалог, кнопку можно нажать снова и изменить решение.

Интерфейс `HTMLGeolocationElement` даёт доступ к координатам, текущему статусу разрешения и ошибкам, а также к событиям получения данных и смены разрешения.

!!! note "Примечание"

    На одной странице допускается не больше трёх элементов `<geolocation>`. Если лимит превышен, все такие элементы на странице перестают работать.

По умолчанию браузер запрашивает координаты один раз, как при вызове `Geolocation.getCurrentPosition()`. Если задан атрибут `watch`, данные обновляются при перемещении устройства, как при `Geolocation.watchPosition()`.

При успешном запросе координаты доступны в свойстве `position`. Если получить данные не удалось, сведения об ошибке доступны в свойстве `error`.

## Спецификации

-   [HTML Geolocation Element](https://wicg.github.io/PEPC/geolocation-element.html#elementdef-geolocation)

## Описание и примеры

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <title>geolocation</title>
    </head>
    <body>
        <geolocation>
            <button id="fallback">
                Использовать местоположение
            </button>
        </geolocation>
        <p id="output"></p>
        <script>
            const outputElem =
                document.querySelector('#output');

            if (
                typeof HTMLGeolocationElement ===
                'function'
            ) {
                const geo =
                    document.querySelector(
                        'geolocation'
                    );
                geo.addEventListener(
                    'location',
                    () => {
                        if (geo.position) {
                            outputElem.textContent += `(${geo.position.coords.latitude}, ${geo.position.coords.longitude}) `;
                        } else if (geo.error) {
                            outputElem.textContent += `${geo.error.message} `;
                        }
                    }
                );
            } else {
                const fallback =
                    document.querySelector(
                        '#fallback'
                    );
                fallback.addEventListener(
                    'click',
                    () => {
                        navigator.geolocation.getCurrentPosition(
                            (position) => {
                                outputElem.textContent += `(${position.coords.latitude}, ${position.coords.longitude}) `;
                            },
                            (error) => {
                                outputElem.textContent += `${error.message} `;
                            }
                        );
                    }
                );
            }
        </script>
    </body>
</html>
```

## Ссылки

-   Тег [`<geolocation>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/geolocation) <sup><small>MDN</small></sup>
-   [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) <sup><small>MDN</small></sup>
