---
category: general
date: 2026-12-22
description: Узнайте, как генерировать штрих‑код в Python, используя символьный набор
  Planet. Этот пошаговый гид также показывает, как создать штрих‑код Planet с пустыми
  полосами.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: ru
lastmod: 2026-12-22
og_description: Как сгенерировать штрих‑код в Python, используя символьный набор Planet.
  Следуйте этому руководству, чтобы создать штрих‑код Planet с пользовательскими размерами
  и пустыми полосами.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Как сгенерировать штрих‑код Planet в Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Как сгенерировать штрих‑код с использованием Planet barcode в Python
url: /ru/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как сгенерировать штрих‑код Planet в Python

Если вам нужно узнать **как сгенерировать штрих‑код** в Python, это руководство проведет вас через весь процесс. Мы также покажем, как **создать штрих‑код Planet** с настраиваемыми размерами и пустыми полосами, а затем сохранить результат в виде PNG‑изображения.

Генерация штрих‑кодов программно устраняет необходимость ручного использования графического редактора и гарантирует, что каждый скан будет одинаковым. К концу этого руководства вы сможете:

* Установить необходимую библиотеку.
* Инициализировать генератор штрих‑кода Planet с вашими данными.
* Настроить X‑dimension для более детального изображения.
* Отрисовать штрих‑код с пустыми (не заполненными) полосами.
* Сохранить изображение на диск и проверить результат.

В примере используется библиотека **Aspose.BarCode for Python via .NET**, поддерживающая более 150 символогий штрих‑кодов, включая редко используемый формат Planet.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

| Требование | Причина |
|-------------|--------|
| Python 3.9 или новее | Библиотека ориентирована на .NET 6+, который доступен в Python через `pythonnet`. |
| `pip` (Python package manager) | Для установки пакета Aspose.BarCode. |
| Записываемый каталог для выходного изображения | Скрипт сохраняет PNG‑файл в этом месте. |

### Установите пакет Aspose.BarCode

```bash
pip install aspose-barcode
```

Если вы столкнётесь с `ImportError`, связанным с отсутствием .NET runtime, установите последнюю .NET 6 SDK с сайта Microsoft и убедитесь, что `dotnet` находится в вашем PATH.

## Как сгенерировать штрих‑код – полный пример на Python

Следующий скрипт — это автономный, исполняемый пример, который **создаёт штрих‑код Planet**, настраивает пустые полосы и сохраняет изображение как `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Почему каждый шаг важен**

1. **Создание генератора** – Класс `BarcodeGenerator` является точкой входа для любого типа штрих‑кода. Передавая `EncodeTypes.PLANET`, вы указываете библиотеке использовать символогию Planet, что идеально подходит для почтовых служб в некоторых странах.
2. **Установка X‑dimension** – Свойство `x_dimension.pixels` управляет шириной одного модуля. Значение `4` даёт штрих‑код более высокого разрешения, остающийся читаемым и предоставляющий больше визуальных деталей.
3. **Отрисовка пустых полос** – Установка `filled_bars` в `False` заставляет рендерер рисовать только контуры полос. Это полезно, когда требуется «полый» вид для брендинга или ограничений дизайна.
4. **Сохранение в PNG** – `BarCodeImageFormat.PNG` создаёт без потерь изображение, сохраняющее чёткие края, необходимые для надёжного сканирования.

### Ожидаемый результат

Запуск скрипта создаёт файл, похожий на показанный ниже (изображение является заглушкой для иллюстрации).

![Штрих‑код Planet с пустыми полосами, сгенерированный Python](/images/planet-empty-bars.png){: .align-center alt="Код Python, генерирующий штрих‑код Planet, сохранённый как PNG"}

Откройте `output/PlanetEmptyBars.png` в любом просмотрщике изображений; вы должны увидеть прямоугольный узор из незаполненных полос, представляющих числовую строку `123456`. Сканирование изображения сканером штрих‑кодов, поддерживающим Planet, вернёт исходные данные.

## Шаги для создания штрих‑кода Planet с пользовательскими параметрами

Если вам нужно дополнительно настроить штрих‑код, API Aspose.BarCode предоставляет множество дополнительных параметров. Ниже приведены распространённые варианты, с которыми вы можете столкнуться при **создании штрих‑кода Planet**.

### Настройка размера изображения и цвета фона

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Изменение цвета переднего плана

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Экспорт в другие форматы

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Обработка нечисловых данных

Штрих‑коды Planet принимают только до шести числовых символов. Попытка закодировать `"ABC123"` вызывает `ArgumentException`. Проверьте ввод перед вызовом `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Распространённые ошибки и профессиональные советы

| Проблема | Как избежать |
|----------|--------------|
| **Отсутствует .NET runtime** | Установите последнюю .NET 6 SDK и проверьте, что `dotnet --info` выполняется без ошибок. |
| **Неправильная длина данных** | Штрих‑коды Planet принимают максимум шесть цифр; при необходимости обрежьте или дополните строку. |
| **Ошибки прав доступа к файлам** | Убедитесь, что каталог, в который вы записываете, существует и у вас есть права записи. Используйте `os.makedirs(..., exist_ok=True)` как показано. |
| **Неожиданный размер изображения** | Размер изображения по умолчанию может быть слишком мал для печати; явно задайте `image.width` и `image.height`. |
| **Путаница с флагом `filled_bars`** | `True` рисует сплошные полосы; `False` — контуры. Дважды проверьте флаг для нужного визуального стиля. |

**Совет профессионала:** При генерации большого количества штрих‑кодов пакетно, переиспользуйте один экземпляр `BarcodeGenerator` и только обновляйте свойство `code_text`. Это уменьшает накладные расходы на создание объектов и ускоряет обработку.

## Проверьте работу штрих‑кода

После сохранения PNG вы можете использовать любое бесплатное приложение‑сканер штрих‑кодов (например, ZXing Companion), чтобы подтвердить данные:

1. Откройте приложение‑сканер на мобильном устройстве.
2. Направьте камеру на `PlanetEmptyBars.png`, отображаемый на вашем мониторе.
3. Приложение должно отобразить `123456` (или любые другие закодированные данные).

Если сканер сообщает об ошибке, проверьте следующее:

* Изображение не сжато (используйте PNG для безпотерьного качества).
* X‑dimension не установлен слишком низко (значения < 2 пикселей могут стать нечитаемыми).
* Данные штрих‑кода соответствуют правилу Planet о только числовом содержании.

## Заключение

В этом руководстве вы узнали **как сгенерировать штрих‑код** в Python и, конкретно, как **создать штрих‑код Planet** с пустыми полосами, пользовательским размером модуля и выводом в PNG. Полный, исполняемый пример демонстрирует каждый необходимый шаг — от установки пакета Aspose.BarCode до проверки конечного изображения.

Теперь вы можете расширить эту основу, чтобы:

* Создавать другие символогии (QR, Code128, DataMatrix), заменив `EncodeTypes.PLANET`.
* Интегрировать генерацию штрих‑кодов в веб‑сервис или конвейер пакетной обработки.
* Настраивать цвета, размеры и форматы изображений в соответствии с вашими брендовыми рекомендациями.

Счастливого кодинга, и пусть ваши сканы всегда будут безупречными!

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как создать PNG штрих‑кода Planet с помощью Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Как создать штрих‑код с текстом, используя формат Planet в Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Как создать штрих‑код Planet с заполненными и пустыми полосами](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}