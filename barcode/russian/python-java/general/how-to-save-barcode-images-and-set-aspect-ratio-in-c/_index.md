---
category: general
date: 2026-12-19
description: Узнайте, как сохранять изображения штрихкодов в C# и как задавать соотношение
  сторон для штрихкодов DataBar Stacked Omnidirectional с полным, исполняемым примером.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: ru
lastmod: 2026-12-19
og_description: Как сохранять изображения штрих‑кодов в C# и как установить соотношение
  сторон для штрих‑кодов DataBar Stacked Omnidirectional – пошаговое руководство с
  полным кодом.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Как сохранять изображения штрихкодов и задавать соотношение сторон в C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Как сохранять изображения штрихкодов и задавать соотношение сторон в C#
url: /ru/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как сохранять изображения штрих‑кодов и задавать соотношение сторон в C#

Если вам нужно знать **как сохранять изображения штрих‑кода** в C#, это руководство покажет точные шаги. Мы также расскажем **как задать соотношение сторон** для штрих‑кодов DataBar Stacked Omnidirectional, чтобы вы могли контролировать визуальную плотность генерируемых символов. К концу урока у вас будет два PNG‑файла — каждый с разным соотношением сторон — сохранённые в выбранную вами папку.

Это руководство предполагает, что у вас есть последняя версия библиотеки Aspose.BarCode для .NET и базовые знания C#. Внешние сервисы не требуются; всё работает локально. Вы узнаете, как:

* Безопасно определить каталог вывода.
* Сгенерировать штрих‑код DataBar Stacked Omnidirectional с примерными данными.
* Отрегулировать минимальную ширину полосы (X‑Dimension) для чёткого отображения.
* Изменить **соотношение сторон** символа DataBar.
* Сохранить штрих‑код как PNG‑файл, используя правильный формат изображения.

---

## Как сохранять изображения штрих‑кодов в C#

Первый шаг — подготовить окружение для сохранения файлов. Приведённый ниже код создаёт папку вывода, если она ещё не существует, а затем инициализирует генератор штрих‑кода.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Почему это важно:**  
*Создание папки программно* предотвращает `FileNotFoundException` при вызове `Save`. Параметр `XDimension` управляет минимальной шириной полосы, что напрямую влияет на читаемость сохранённого изображения.

---

## Как задать соотношение сторон для штрих‑кодов DataBar

Символика DataBar позволяет контролировать соотношение высоты к ширине через свойство **AspectRatio**. Изменение этого значения меняет «высоту» штрих‑кода без влияния на закодированные данные.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Зачем задавать соотношение сторон:**  
Соотношение сторон по умолчанию может давать штрих‑код, выглядящий слишком сжатым для некоторых сканеров или процессов печати. Регулируя коэффициент, вы можете:

* Увеличить вертикальное пространство для лучшей толерантности сканера (`AspectRatio = 30`).
* Сократить вертикальное пространство, когда нужен компактный ярлык (`AspectRatio = 15`).

**Подсказка для крайних случаев:** Значения вне диапазона 10–40 могут вызвать искажения или ошибки рендеринга. Всегда проверяйте полученное изображение на целевом сканере.

---

## Полный, готовый к запуску пример

Ниже представлен полный код программы, который можно скопировать, вставить и запустить. В нём присутствуют все необходимые директивы `using`, обработка папок, настройка штрих‑кода и логика сохранения.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Ожидаемый результат**

Запуск программы создаёт два PNG‑файла в `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` — относительно компактный штрих‑код.
* `DatabarAspectRatio30.png` — более высокий штрих‑код с большим вертикальным отступом.

Оба файла содержат одинаковые закодированные данные `(01)12345678901231` и могут быть считаны любым считывателем, поддерживающим DataBar.

---

## Распространённые ошибки и практические советы

| Проблема | Как избежать / исправить |
|----------|--------------------------|
| **Папка вывода не существует** | Используйте `Directory.CreateDirectory`, как показано; он идемпотентен. |
| **Недостаточно прав на запись** | Сохраняйте в пользовательскую директорию (например, Desktop или `Environment.SpecialFolder.MyDocuments`). |
| **Неправильный формат изображения** | `BarCodeImageFormat.Png` создаёт без потерь; переключайтесь на `Jpeg` только если важен размер файла. |
| **Соотношение сторон вне диапазона** | Держите значение между 10 и 40; протестируйте на своём сканере для оптимального результата. |
| **Штрих‑код выглядит размытым** | Увеличьте `XDimension.Pixels` (например, до 3 или 4) для более высокого разрешения, особенно для печати. |

---

## Заключение

Теперь вы знаете **как сохранять изображения штрих‑кода** в C# и **как задавать соотношение сторон** для символов DataBar Stacked Omnidirectional. Полный пример демонстрирует подготовку папки, создание штрих‑кода, изменение соотношения сторон и сохранение файла — всё в одной автономной программе.

Дальше вы можете исследовать:

* Генерацию других типов штрих‑кодов (`EncodeTypes.QR`, `EncodeTypes.Code128` и др.).
* Экспорт в дополнительные форматы (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Динамическую настройку `XDimension` в зависимости от требуемого разрешения.
* Интеграцию полученных изображений в PDF‑документы или отчёты.

Не бойтесь экспериментировать с различными соотношениями сторон и форматами изображений, чтобы подобрать оптимальные параметры под требования вашего проекта. Приятного кодинга!

## Что изучать дальше?

Следующие руководства охватывают близкие темы, расширяющие техники, продемонстрированные в этом пособии. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [How to generate barcode image in C# with DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [How to create barcode image and adjust its aspect ratio in C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [How to save barcode images in C# using the BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}