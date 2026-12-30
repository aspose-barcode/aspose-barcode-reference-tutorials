---
category: general
date: 2026-12-30
description: Быстро создайте изображение штрихкода в Python. Узнайте, как генерировать
  штрихкод с помощью генератора штрихкодов на Python и сохранять его в формате PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: ru
lastmod: 2026-12-30
og_description: Создайте изображение штрихкода в Python с помощью этого полного руководства.
  Узнайте, как генерировать штрихкод, настраивать строки и столбцы и сохранять его
  в формате PNG.
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: Создайте изображение штрих‑кода в Python — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: Создать изображение штрихкода в Python с помощью генератора штрихкодов
url: /ru/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# Создание изображения штрих‑кода в Python с помощью генератора штрих‑кодов

Если вам нужно **создать изображение штрих‑кода** в Python, это руководство покажет точные шаги. Вы увидите, как **генерировать штрих‑код** с помощью генератора штрих‑кодов на Python, настроить макет и записать результат в файл PNG.

Создание штрих‑кодов часто требуется при построении систем учёта, платформ для продажи билетов или любого приложения, которому нужны машинно‑читаемые идентификаторы. В этом руководстве вы узнаете, как:

* Установить необходимую библиотеку.
* Инициализировать генератор штрих‑кода для символьной схемы Databar Expanded Stacked.
* Задать пользовательский макет 3 строки × 5 столбцов.
* Сохранить полученное **изображение штрих‑кода** в файл PNG.

Предыдущий опыт работы с этой библиотекой не требуется — достаточно рабочей установки Python 3.

## Установка и импорт необходимых библиотек

Прежде чем писать код, добавьте библиотеку, предоставляющую `BarcodeGenerator`. Наиболее популярный выбор — **Aspose.BarCode for Python via .NET** (в примерах ниже используется пакет `aspose.barcode`). Установите её с помощью `pip`:

```bash
pip install aspose-barcode
```

Теперь импортируйте необходимые символы:

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*Почему этот импорт важен*: `BarcodeGenerator` создаёт объект штрих‑кода, `EncodeTypes` выбирает символьную схему, а `BarCodeImageFormat` указывает библиотеке, в каком формате сохранять изображение.

## Создание изображения штрих‑кода с помощью генератора штрих‑кодов на Python

Первый практический шаг — создать экземпляр генератора с нужной символьной схемой и текстом, который вы хотите закодировать. В этом примере мы используем тип **Databar Expanded Stacked**, который хорошо подходит для длинных числовых строк.

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

Константа `EncodeTypes.DatabarExpandedStacked` указывает движку создавать stacked‑штрих‑код, способный хранить больше данных, чем простая линейная версия. Второй аргумент — это человекочитаемый текст, который будет закодирован.

## Настройка строк и столбцов для макета штрих‑кода

Stacked‑штрих‑код можно расположить в виде сетки. Управление строками и столбцами позволяет разместить изображение в определённом пространстве метки или UI‑компонента.

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

Установка `rows = 3` и `columns = 5` создаёт матрицу 3 × 5 под‑полосок. Если нужна другая форма, просто измените эти два свойства. Библиотека проверяет комбинацию и выдаст информативное исключение, если такой макет не поддерживается.

## Сохранение штрих‑кода в виде PNG‑изображения

Наконец, запишите сгенерированное изображение на диск. PNG — без потерь и широко поддерживается, что делает его идеальным для дальнейшей обработки (например, встраивание в PDF или отправка по HTTP).

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

После завершения скрипта вы найдёте файл с именем `DatabarExpandedRows3Cols5.png` в указанной папке. При открытии файла вы увидите чёткий, контрастный штрих‑код, готовый к сканированию.

### Ожидаемый результат

Запуск полного скрипта выводит в консоль строку, похожую на:

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

А PNG‑файл выглядит так (концептуальная иллюстрация):

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

Точные размеры в пикселях зависят от DPI по умолчанию в библиотеке (обычно 300 dpi). При необходимости уменьшить файл, можно изменить DPI через `barcode_generator.save(..., resolution=200)`.

## Как генерировать штрих‑коды с альтернативными символьными схемами

Та же схема работает для любой символьной схемы, поддерживаемой Aspose.BarCode. Замените `EncodeTypes.DatabarExpandedStacked` другим константом, например `EncodeTypes.QR` для QR‑кодов или `EncodeTypes.Code128` для классических линейных штрих‑кодов.

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**Подсказка**: При переключении символьных схем свойства макета (`rows`, `columns`) могут не применяться. Всегда обращайтесь к документации API для выбранного типа.

## Распространённые ошибки и их устранение

| Симптом | Вероятная причина | Решение |
|--------|-------------------|---------|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | Используется устаревшая версия `aspose-barcode`. | Обновите с помощью `pip install --upgrade aspose-barcode`. |
| Сохранённое изображение пустое или полностью белое | Строка текста превышает ёмкость выбранной символьной схемы. | Укоротите данные или выберите схему с большей ёмкостью (например, `DatabarExpandedStacked`). |
| Размер PNG огромный | DPI по умолчанию равно 300. | Передайте более низкое значение `resolution` в `save()` (например, `resolution=150`). |
| Сканер не может прочитать штрих‑код | Контраст слишком низок для сканирующего устройства. | Убедитесь, что фон белый, а передний план чёрный; избегайте настроек сглаживания (anti‑aliasing). |

Решение этих проблем на ранних этапах экономит время при интеграции создания штрих‑кодов в более крупные рабочие процессы.

## Следующие шаги и связанные темы

Теперь, когда вы можете программно **создавать изображение штрих‑кода**, вы, возможно, захотите:

* **Встроить PNG в PDF‑отчёт** — см. наше руководство «How to add images to PDF with Python».
* **Генерировать штрих‑коды «на лету» в Flask API** — узнайте, как вернуть PNG в качестве HTTP‑ответа.
* **Пакетно обрабатывать список кодов продуктов из CSV** — проходите по строкам и вызывайте тот же генератор для каждой записи.

Все эти расширения используют тот же основной шаблон, который вы только что изучили: создать экземпляр генератора, настроить его и сохранить результат.

--- 

*Теперь вы знаете, как **генерировать изображения штрих‑кодов** в Python с помощью специализированного генератора штрих‑кодов. Экспериментируйте с различными настройками строк/столбцов, пробуйте другие символьные схемы и интегрируйте код в свои приложения.*

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, которые опираются на техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в собственных проектах.

- [Как сохранить PNG из примера генератора штрих‑кода в Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Генерация QR‑штрих‑кода и сохранение изображения с помощью Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [Как генерировать штрих‑код с Python, установить столбцы и строки](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)