---
category: general
date: 2026-12-22
description: Узнайте, как сохранять штрих‑код и задавать его размеры при создании
  штрих‑кода Planet с помощью простого генератора на Python.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: ru
lastmod: 2026-12-22
og_description: 'Как быстро сохранить штрих‑код: это руководство показывает, как задать
  размеры и сгенерировать штрих‑код Planet с помощью Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Как сохранить штрих‑код и задать размеры с помощью генератора Planet
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Как сохранить штрих‑код и задать размеры с помощью генератора Planet
url: /ru/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как сохранить штрих‑код и задать размеры с помощью генератора Planet

**Как сохранить штрих‑код** — это распространённая задача при программной генерации штрих‑кодов. В этом руководстве вы узнаете, **как задать размеры** и **создать изображения штрих‑кода Planet** с помощью Aspose.BarCode Python API, а затем сохранить их как PNG‑файлы на диск.

Вы пройдёте каждый шаг — от установки SDK до настройки X‑dimension и, наконец, сохранения изображения. В конце у вас будет полностью готовый, исполняемый скрипт, который можно добавить в любой проект на Python. Внешняя документация не требуется; руководство полностью автономно и работает с Aspose.BarCode 22.9 (последняя версия на момент написания).

## Prerequisites

Прежде чем начать, убедитесь, что у вас есть:

* Python 3.8 или новее.
* Действующая лицензия Aspose.BarCode for Python (или 30‑дневный оценочный ключ).
* Базовые знания импорта модулей в Python и объектно‑ориентированного кода.

Если необходимо установить SDK, выполните:

```bash
pip install aspose-barcode
```

> **Pro tip:** Используйте виртуальное окружение (`python -m venv .venv`), чтобы изолировать зависимости.

## Step 1: Import the library and instantiate a Planet barcode generator

Первое, что нужно сделать, когда вы хотите **создать изображения штрих‑кода Planet**, — это создать объект `BarcodeGenerator`. Конструктор принимает два аргумента: тип штрих‑кода (`EncodeTypes.Planet`) и данные, которые нужно закодировать.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Why this matters:* Объект `BarcodeGenerator` является ядром, содержащим все настройки штрих‑кода. Указывая `EncodeTypes.Planet`, вы сообщаете библиотеке использовать символьную систему Planet, которая оптимальна для почтовых приложений.

## Step 2: How to set dimensions – adjusting the X‑dimension (module width)

Штрих‑коды Planet автоматически рассчитывают высоту на основе X‑dimension. Установка X‑dimension в конкретное значение пикселей позволяет контролировать общий размер без ручного вычисления высоты.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Explanation:*  
* `generator.parameters.barcode.x_dimension` — это группа свойств, управляющая шириной одного модуля штрих‑кода.  
* Присвоив значение `4` пикселя, вы задаёте ширину каждой полосы (или пробела) в 4 px. Библиотека затем пропорционально масштабирует высоту штрих‑кода, сохраняя правильное соотношение сторон для символов Planet.

> **Common question:** *What if I need a larger barcode?*  
> Увеличьте значение пикселей (например, `8` или `12`). Высота автоматически подстроится, и отдельная логика высоты не требуется.

## Step 3: How to save barcode – persisting the image as PNG

Теперь, когда генератор настроен, вы можете **сохранить штрих‑код** в файл. Метод `save` принимает путь к файлу и перечисление формата изображения.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Why you’ll want this:* PNG обеспечивает безпотерьное сжатие, делая штрих‑код чётким для печати или веб‑отображения. Если нужен другой формат (JPEG, BMP, TIFF), замените `BarCodeImageFormat.Png` на соответствующее значение перечисления.

### Expected output

Запуск скрипта создаёт файл `PostalPlanetAutoHeight.png` в папке `YOUR_DIRECTORY`. При открытии изображения вы увидите чистый штрих‑код Planet, кодирующий `123456`, где каждый модуль имеет ширину 4 px, а высота вычислена автоматически.

## Full, runnable example

Ниже приведена полная программа, которую можно скопировать в файл `generate_planet_barcode.py` и выполнить:

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

Запуск `python generate_planet_barcode.py` выводит:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

Полученное изображение теперь можно использовать в почтовых этикетках, логистическом программном обеспечении или любой системе, принимающей штрих‑коды Planet.

## Advanced usage (optional)

### Changing the image format

Если ваш процесс требует JPEG для веб‑доставки, измените вызов `save`:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Adding a border or background color

Объект `parameters` генератора предлагает множество визуальных настроек:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Эти параметры полезны, когда штрих‑код должен отображаться на цветных формах.

### Handling errors gracefully

При написании кода production‑уровня оберните операцию сохранения в блок try‑except, чтобы отлавливать ошибки ввода‑вывода:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Frequently asked questions

| Question | Answer |
|----------|--------|
| **Do I need to specify height manually?** | Нет. Для штрих‑кодов Planet высота выводится из X‑dimension, поэтому достаточно задать `x_dimension.pixels`. |
| **Can I encode longer strings?** | Символика Planet поддерживает до 12 цифровых символов. При превышении возникает `ArgumentException`. |
| **Is the generated PNG suitable for printers?** | Да. PNG — это безпотерьный формат, а разрешение определяется X‑dimension. Увеличьте значение пикселей для вывода с более высоким DPI. |
| **What other barcode types can I generate?** | Тот же класс `BarcodeGenerator` поддерживает QR, Code128, DataMatrix и многие другие — просто замените `EncodeTypes.Planet` на нужное значение перечисления. |

## Conclusion

Теперь вы знаете, **как сохранять изображения штрих‑кодов**, **как задавать размеры** и **как создавать символы штрих‑кода Planet** с помощью библиотеки Aspose.BarCode для Python. Полный скрипт демонстрирует **использование генератора штрих‑кодов** от начала до конца, и вы можете расширять его для других форматов, цветов или сценариев обработки ошибок по мере необходимости.

### Next steps

* Исследуйте другие `EncodeTypes` для генерации QR‑кодов или штрих‑кодов Code128.  
* Поэкспериментируйте с `generator.parameters` для настройки цветов, отступов и подписей.  
* Интегрируйте генератор в веб‑службу Flask или Django для создания штрих‑кодов «по запросу».

Счастливого кодинга и наслаждайтесь чёткими, готовыми к печати штрих‑кодами, которые теперь можно генерировать всего несколькими строками Python!

## What Should You Learn Next?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}