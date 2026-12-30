---
category: general
date: 2026-12-30
description: Учебник по генерации штрихкодов на Python показывает, как сгенерировать
  штрихкод Planet, создать пустые полосы и сохранить изображение штрихкода в формате
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: ru
lastmod: 2026-12-30
og_description: Генератор штрихкодов на Python позволяет создавать штрихкод Planet,
  настраивать пустые полосы и сохранять изображение штрихкода. Следуйте этому пошаговому
  руководству, чтобы освоить создание штрихкодов в Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Генератор штрихкодов Python – полное руководство по созданию штрихкода Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Генератор штрихкодов Python: создать штрихкод Planet'
url: /ru/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Генератор штрихкодов python: создать штрихкод Planet

Если вам нужно **создать штрихкод Planet** из кода Python, **barcode generator python** делает это простым. В этом руководстве показано, как **создать штрихкод Planet** с пустыми полосами и как **barcode image save** результат в файл PNG.

Вы узнаете, как:

* Установить библиотеку Aspose.BarCode для Python.
* Создать **planet barcode** с помощью генератора.
* Настроить ширину полос и переключиться на пустые (не заполненные) полосы.
* Сохранить изображение штрихкода с помощью метода **barcode image save**.
* Расширить пример для разных размеров, форматов или пользовательских данных.

Руководство предполагает базовые знания Python и рабочую среду разработки (рекомендовано Python 3.8+).

---

## Требования

| Требование | Почему это важно |
|-------------|----------------|
| Python 3.8 или новее | Пакет Aspose.BarCode для Python ориентирован на Python 3.8+. |
| `pip` (менеджер пакетов Python) | Необходим для установки библиотеки штрихкодов. |
| Разрешение на запись в папку, где будет храниться PNG | Шаг **barcode image save** записывает файл на диск. |

Если вы удовлетворяете этим требованиям, вы готовы начать.

---

## Шаг 1 – установить библиотеку штрихкодов

Самый надёжный способ получить **barcode generator python** — через PyPI. Выполните следующую команду в терминале:

```bash
pip install aspose-barcode
```

Пакет `aspose-barcode` включает класс `BarcodeGenerator`, используемый во всём этом руководстве. После установки вы можете импортировать необходимые символы:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Совет:** Используйте виртуальное окружение (`python -m venv venv`), чтобы изолировать зависимости от других проектов.

---

## Шаг 2 – создать штрихкод Planet с помощью barcode generator python

Теперь, когда библиотека доступна, создайте экземпляр генератора с форматом **planet barcode** и данными, которые нужно закодировать:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* указывает генератору использовать символогию Planet, которая обычно применяется в почтовых службах. Второй аргумент — это строка исходных данных; вы можете заменить `"123456"` любой числовой строкой, соответствующей спецификациям Planet.

---

## Шаг 3 – как создать пустой штрихкод – настройка пустых (не заполненных) полос

Обычный штрихкод Planet печатает сплошные полосы, но многие почтовые системы требуют **empty bars** (полосы, которые не заполнены). Следующая строка переключает это поведение:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Установка `filled_bars` в `False` инструктирует рендерер рисовать только контуры каждой полосы, оставляя внутреннюю часть прозрачной. Это и есть основа **how to create empty barcode** в формате Planet.

---

## Шаг 4 – установить ширину полос (пиксели) для лучшей читаемости

Вы можете контролировать визуальный вес каждой полосы с помощью свойства `x_dimension`. Значение `4` пикселя хорошо подходит для большинства экранов:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Если нужен более тонкий или более толстый вид, скорректируйте целочисленное значение соответственно. Большие числа дают более толстые полосы, что может быть полезно при печати на принтерах с низким разрешением.

---

## Шаг 5 – barcode image save – экспорт штрихкода в PNG

Наконец, запишите сгенерированное изображение на диск. Метод **barcode image save** принимает путь назначения и желаемый формат изображения:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Убедитесь, что каталог `output` существует перед запуском скрипта, иначе Python выдаст `FileNotFoundError`. Папку можно создать программно:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

Полученный PNG‑файл содержит пустой штрихкод Planet, выглядящий примерно так (только для иллюстрации):

![пример вывода barcode generator python, показывающий пустой штрихкод Planet в формате PNG](https://example.com/planet-empty.png "Пустой штрихкод Planet, сгенерированный с помощью barcode generator python")

*Alt text: пример вывода barcode generator python, показывающий пустой штрихкод Planet в формате PNG.*

---

## Полный рабочий пример

Объединив всё вместе, получаем полностью рабочий скрипт, демонстрирующий **how to generate planet barcode**, **create planet barcode** с пустыми полосами и **barcode image save** результат:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Запуск `python full_example.py` создаёт `output/PostalPlanetEmptyBars.png`. Откройте файл в любом просмотрщике изображений, чтобы убедиться, что штрихкод отрисован корректно.

---

## Часто задаваемые вопросы и обработка граничных случаев

| Вопрос | Ответ |
|----------|--------|
| **Могу ли я создать заполненный штрихкод Planet?** | Установите `filled=True` (или опустите строку), чтобы использовать сплошные полосы. |
| **Какие форматы поддерживаются для `barcode image save`?** | Aspose.BarCode поддерживает PNG, JPEG, BMP, GIF, TIFF и SVG. Измените `BarCodeImageFormat.PNG` на другое значение перечисления. |
| **Что если мои данные содержат нечисловые символы?** | Штрихкод Planet принимает только числовые данные. Передача букв вызовет ошибку проверки. |
| **Как изменить размер изображения, не влияя на ширину полос?** | Отрегулируйте свойства `generator.parameters.image.width` и `height`; полосы масштабируются пропорционально. |
| **Можно ли добавить читаемую человеком подпись?** | Используйте `generator.parameters.caption.visible = True` и задайте `generator.parameters.caption.text = "Your text"` перед сохранением. |

---

## Советы для использования в продакшене

* **Кешировать генератор**, если нужно создать множество штрихкодов с одинаковыми настройками; повторное использование экземпляра уменьшает накладные расходы.
* **Проверять входные данные** перед вызовом `generate_planet_barcode`, чтобы избежать исключений во время выполнения.
* **Пакетная обработка**: перебирайте список строк данных и сохраняйте каждый PNG в файл с уникальным именем.
* **Производительность**: для больших пакетов рассмотрите

---

## Что следует изучить дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Полный учебник по генератору штрихкодов для создания штрихкода Planet на Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Как сохранить PNG из примера генератора штрихкодов в Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Как создать штрихкод с текстом, используя формат Planet в Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)