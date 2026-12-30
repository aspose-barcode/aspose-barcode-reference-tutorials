---
category: general
date: 2026-12-30
description: Создайте изображение штрихкода в Python быстро — сгенерируйте штрихкод
  Databar Expanded Stacked с пользовательскими колонками, добавьте текст и узнайте,
  как сохранить штрихкод в формате PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: ru
lastmod: 2026-12-30
og_description: Создайте изображение штрихкода в Python с помощью этого руководства.
  Научитесь генерировать штрихкод с текстом, настраивать столбцы и сохранять штрихкод
  в формате PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Создайте изображение штрих‑кода в Python — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Как создать изображение штрихкода в Python и настроить столбцы
url: /ru/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Как создать изображение штрих‑кода в Python и настроить столбцы

Если вам нужно **создать изображение штрих‑кода** из кода Python, это руководство покажет, как это сделать. Мы сгенерируем штрих‑код Databar Expanded Stacked, включающий пользовательский текст, настроим количество столбцов и сохраним результат в файл PNG.  

Многие разработчики задаются вопросом, как **сгенерировать штрих‑код с текстом**, одновременно управляя деталями макета, такими как количество столбцов. Этот туториал отвечает на этот вопрос и предоставляет готовый к запуску пример.

Вы пройдёте каждый шаг, от установки необходимой библиотеки до настройки параметров штрих‑кода и окончательной записи изображения на диск. Никакой внешней документации не требуется — просто скопируйте код, запустите его, и у вас будет изображение штрих‑кода, которое можно вставлять в отчёты, этикетки или веб‑страницы.

## Предварительные требования

Перед началом убедитесь, что у вас есть:

* Python 3.8+ установлен.
* Доступ к пакету `python-barcode` или любой SDK для штрих‑кодов, предоставляющей класс `BarcodeGenerator` (в примере используется гипотетический API в стиле `aspose.barcode`, но концепции применимы к большинству библиотек).
* Разрешение на запись в каталог, в котором вы планируете сохранять изображение.

Если библиотека ещё не установлена, выполните:

```bash
pip install aspose-barcode
```

> **Pro tip:** Используйте виртуальное окружение (`python -m venv venv`), чтобы изолировать зависимости.

## Шаг 1: Импортировать классы штрих‑кода и создать генератор

Первое, что нужно сделать, чтобы **создать изображение штрих‑кода**, — это создать объект‑генератор с нужной символьностью и текстом, который требуется закодировать.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Почему это важно*: `BarcodeGenerator` связывает тип штрих‑кода (`EncodeTypes.DatabarExpandedStacked`) и человекочитаемый текст. Если пропустить аргумент текста, полученное изображение будет пустым или будет содержать данные по умолчанию, что лишает смысла **генерацию штрих‑кода с текстом**.

## Шаг 2: Как настроить столбцы для штрих‑кода

По умолчанию формат Databar Expanded Stacked использует один столбец. Чтобы изменить визуальную плотность, можно задать свойство `columns` в группе параметров `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Понимание настройки столбцов

* **Что делает:** Увеличение количества столбцов распределяет закодированные данные по большему числу вертикальных срезов, делая штрих‑код шире, но легче считываемым сканерами при печати большего размера.
* **Когда использовать:** Если на вашей этикетке достаточно горизонтального пространства или требуется более высокая надёжность сканирования, рекомендуется настроить столбцы.
* **Пограничный случай:** Установка `columns` в значение вне допустимого диапазона (обычно 1‑4) вызывает исключение. Всегда проверяйте значение, если оно поступает от пользователя.

## Шаг 3: Как сохранить штрих‑код в виде файла изображения

Теперь, когда генератор полностью настроен, вы можете **сохранить штрих‑код** в файл PNG (или любой поддерживаемый формат). Метод `save` принимает путь к файлу и перечисление формата изображения.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Почему это важно*: Операция `save` записывает растровое представление на диск, позволяя внедрять файл в PDF, HTML‑страницы или печатать его напрямую. Использование `BarCodeImageFormat.PNG` обеспечивает безпотерьную компрессию и широкую совместимость.

### Ожидаемый результат

Запуск трёх шагов выше создаёт файл с именем `DatabarExpandedCols4.png`. Открытие файла показывает **изображение штрих‑кода**, похожее на иллюстрацию ниже:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Созданный в Python штрих‑код Databar Expanded Stacked с 4 столбцами, сохранённый как PNG"}

Изображение содержит закодированный текст «Databar Expanded Stacked long» под полосами, подтверждая, что мы успешно **сгенерировали штрих‑код с текстом**.

## Полный, готовый к запуску пример

Объединив всё вместе, получаем самостоятельный скрипт, который можно скопировать в `create_barcode.py` и выполнить:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Запуск этого скрипта создаёт тот же PNG‑файл, описанный выше. Не стесняйтесь менять значение `columns`, перечисление `EncodeTypes` или строку текста под свои задачи.

## Часто задаваемые вопросы и устранение неполадок

| Вопрос | Ответ |
|----------|--------|
| **Можно ли генерировать другие типы штрих‑кодов?** | Да. Замените `EncodeTypes.DatabarExpandedStacked` на любое поддерживаемое значение перечисления, например `EncodeTypes.Code128` или `EncodeTypes.QR`. |
| **Что делать, если каталог не существует?** | Метод `save` бросит `FileNotFoundError`. Сначала создайте каталог (`os.makedirs(output_dir, exist_ok=True)`). |
| **Как изменить формат изображения?** | Передайте другое значение `BarCodeImageFormat`, например `BarCodeImageFormat.JPEG` или `BarCodeImageFormat.BMP`. |
| **Можно ли задать разрешение изображения?** | Да. Отрегулируйте `generator.parameters.image.resolution` перед вызовом `save`. |
| **Как встроить штрих‑код в PDF?** | Сначала сгенерируйте PNG, затем используйте библиотеку для работы с PDF (например, `reportlab`), чтобы вставить изображение. |

## Советы для продакшн‑использования

* **Проверяйте ввод** — всегда очищайте текст, передаваемый в генератор, чтобы избежать атак внедрения, если источник управляется пользователем.
* **Кешируйте сгенерированные изображения** — если один и тот же штрих‑код запрашивается часто, сохраняйте PNG и обслуживайте его с диска или CDN.
* **Пакетная обработка** — оберните логику создания в цикл, чтобы генерировать несколько штрих‑кодов за один запуск, переиспользуя один экземпляр `BarcodeGenerator` для повышения производительности.

## Заключение

Теперь вы знаете, как **создать изображение штрих‑кода** в Python, **сгенерировать штрих‑код с текстом**, **настроить столбцы** и **сохранить штрих‑код** в PNG. Следуя трёхшаговому процессу — инициализации генератора, настройке количества столбцов и записи изображения — вы сможете внедрять штрих‑коды в любой Python‑ориентированный рабочий процесс, от систем учёта запасов до автоматической генерации отчётов.

Готовы исследовать дальше? Попробуйте генерировать QR‑коды, менять цвета или интегрировать результат напрямую в PDF с помощью `reportlab`. Все эти расширения опираются на те же фундаментальные принципы, изложенные здесь, обеспечивая плавную кривую обучения.

Удачной разработки!
## Что вам стоит изучить дальше?


Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом гайде. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to create barcode image in Python with Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [How to create QR barcode and export it as a PNG image](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [How to create postal barcode image with Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)