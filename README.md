# Символ узбекского сума: шрифт UZS Sans v2

A font with a currency symbol for the Uzbek soʻm (UZS) at `U+E000`.

![Символ в четырёх начертаниях](preview.png)

Символ объединяет буквы U и Z. Шрифт содержит латиницу, кириллицу, узбекские буквы, цифры и сам символ. Начертания: Regular 400, Medium 500, Bold 700, Black 900.

Это авторский знак, а не официальный символ валюты. Отдельного кода в Unicode у него нет, поэтому он занимает код `U+E000` из области для частного использования и виден только там, где подключён этот шрифт.

## Сайт

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/hardforkman/my-usz-symbol@main/uzs-sans-v2.css">
```

Можно и без CDN: скопируйте на свой сервер `uzs-sans-v2.css` и папку `fonts`.

```css
body { font-family: "UZS Sans v2", sans-serif; }
```

```html
<span class="uzs">120 000</span>
<!-- или вручную -->
120 000&nbsp;&#xE000;
```

## Flutter

Скопируйте файлы `.ttf` в `assets/font/` и добавьте в `pubspec.yaml`:

```yaml
flutter:
  fonts:
    - family: UZS Sans v2
      fonts:
        - asset: assets/font/UZSSansV2-Regular.ttf
          weight: 400
        - asset: assets/font/UZSSansV2-Medium.ttf
          weight: 500
        - asset: assets/font/UZSSansV2-Bold.ttf
          weight: 700
        - asset: assets/font/UZSSansV2-Black.ttf
          weight: 900
```

```dart
Text('120 000\u00A0\uE000', style: TextStyle(fontFamily: 'UZS Sans v2'))
```

## Где символ не появится

В SMS, push-уведомлениях, мессенджерах и большинстве почтовых программ свой шрифт подключить нельзя. Пишите там `UZS` или `soʻm`.

## Файлы

| Файл | Что это |
|---|---|
| `fonts/` | шрифт в форматах `.ttf` и `.woff2` |
| `uzs-sans-v2.css` | подключение шрифта на сайте |
| `symbol.svg` | символ отдельно, в векторе |
| `index.html` | демонстрация |
| `source/original-symbol.svg` | первоначальный рисунок символа |

## Лицензия

Apache License 2.0, см. [LICENSE](LICENSE) и [NOTICE](NOTICE). Буквы и цифры взяты из шрифта Roboto 2.137 (Google), символ сума добавлен.
