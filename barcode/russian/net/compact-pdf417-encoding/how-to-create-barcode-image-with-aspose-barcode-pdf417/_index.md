---
category: general
date: 2026-11-30
description: Создайте изображение штрихкода с помощью Aspose.BarCode PDF417 в C#.
  Следуйте этому руководству по генерации штрихкодов для быстрого результата.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: ru
lastmod: 2026-11-30
og_description: Создайте изображение штрих‑кода с помощью Aspose.BarCode PDF417 на
  C#. Этот учебник по генерации штрих‑кодов покажет вам всё пошагово.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Как создать изображение штрихкода с помощью Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Как создать изображение штрихкода с помощью Aspose Barcode PDF417
url: /ru/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать изображение штрихкода с Aspose Barcode PDF417

Если вам нужно **создать изображение штрихкода** в .NET‑приложении, Aspose.BarCode делает эту задачу простой. Это руководство проведет вас через полный **урок по генерации штрихкодов**, который создает штрихкод Macro PDF417, сохраняет его как PNG и позволяет настроить все соответствующие метаданные.

Вы узнаете, как установить библиотеку, настроить параметры Macro PDF417 и проверить результат. Внешние инструменты не требуются — только актуальная среда выполнения .NET и пакет NuGet Aspose.BarCode.

## Предварительные требования

* .NET 6.0 SDK или более поздняя версия (код также работает с .NET Framework 4.6+).  
* Visual Studio 2022 (или любая IDE, поддерживающая C#).  
* Доступ к Интернету для загрузки пакета NuGet **Aspose.BarCode**.

Если чего‑то не хватает, установите это в первую очередь; остальная часть руководства предполагает рабочую среду разработки.

## Урок по генерации штрихкода: установка Aspose.BarCode

1. Откройте решение в Visual Studio.  
2. Щелкните правой кнопкой мыши по проекту → **Manage NuGet Packages…**.  
3. Найдите `Aspose.BarCode` и нажмите **Install**.  
4. После восстановления пакета добавьте необходимые директивы `using` в начало вашего файла:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Совет:** Выберите целевую платформу `net6.0` или выше, чтобы воспользоваться последними улучшениями производительности в Aspose.BarCode.

## Как создать изображение штрихкода с Aspose Barcode PDF417

Суть руководства — процесс из четырёх шагов, который повторяет оригинальный фрагмент кода, но добавляет контекст, обработку ошибок и комментарии.

### Шаг 1: Инициализация генератора штрихкода

Создайте экземпляр `BarcodeGenerator` для символьного набора `MacroPdf417` и передайте текст, который нужно закодировать. Конструктор автоматически настраивает генератор для штрихкодов типа PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*Почему это важно:* Перечисление `EncodeTypes.MacroPdf417` указывает Aspose использовать формат Macro PDF417, который поддерживает метаданные сегментации файлов, полезные для больших документов.

### Шаг 2: Установка базовых параметров внешнего вида

Настройте визуальный размер штрихкода. `XDimension.Pixels` управляет шириной отдельного модуля, а `Pdf417.Columns` задаёт количество столбцов в каждой строке.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*Почему это важно:* Меньшее значение `XDimension` дает изображение более высокого разрешения, но слишком маленькие значения могут сделать штрихкод нечитаемым на сканерах с низким DPI.

### Шаг 3: Определение метаданных Macro PDF417 (сегментация файла)

Macro PDF417 позволяет внедрять информацию, такую как ID файла, номер сегмента, общее количество сегментов и контрольную сумму. Эти поля необязательны, но необходимы, когда требуется разбить большой файл на несколько штрихкодов.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*Почему это важно:* Каждое свойство напрямую соответствует сегменту управляющего блока Macro PDF417. Когда сканер считывает штрихкод, он может восстановить исходный файл, используя эти значения.

### Шаг 4: Сохранение штрихкода как PNG‑изображения

Наконец, запишите сгенерированный штрихкод на диск. Параметр `BarCodeImageFormat.Png` создаёт без потерь изображение, сохраняющее резкие края.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Результат:** После запуска программы файл `ExtPDF417Meta.png` появляется в указанной папке. При открытии файла отображается контрастный штрихкод Macro PDF417, который кодирует как полезный текст, так и заданные вами метаданные.

## aspose barcode pdf417: проверка результата

Вы можете убедиться, что штрихкод содержит ожидаемые данные, используя любое приложение‑сканер PDF417 (существует множество бесплатных мобильных приложений). Сканируйте PNG и проверьте, что:

* Текст, читаемый человеком, совпадает с **Åspóse.Barcóde©**.  
* Поля метаданных (File ID, Segment ID и т.д.) отображаются в подробном виде сканера.

Если сканер сообщает об ошибках, проверьте следующее:

* `XDimension` не установлен ниже 1 пикселя.  
* Все числовые значения метаданных находятся в диапазонах, определённых спецификацией PDF417 (например, File ID ≤ 2³²‑1).  
* Путь к файлу доступен для записи; иначе будет выброшено `UnauthorizedAccessException`.

## Распространённые варианты и граничные случаи

| Situation | Adjustment |
|-----------|------------|
| **Unicode‑символы вызывают проблемы с кодировкой** | Убедитесь, что исходный файл сохранён в кодировке UTF‑8 и передайте `EncodeTypes.MacroPdf417` (который поддерживает Unicode). |
| **Большие файлы требуют более 20 сегментов** | Увеличьте `MacroPdf417SegmentsCount` соответственно; максимальное поддерживаемое значение — 999. |
| **Для печати требуется более высокое разрешение** | Увеличьте `XDimension.Pixels` до 4 или 5 и экспортируйте как `BarCodeImageFormat.Tiff` для вывода, совместимого с CMYK. |
| **Запуск на .NET Framework 4.6** | Тот же код работает; просто укажите соответствующую версию DLL Aspose.BarCode. |

## Полный, исполняемый пример

Скопируйте блок ниже в новый консольный проект (`dotnet new console`) и замените `YOUR_DIRECTORY` на действительный путь к папке на вашем компьютере.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

Запуск программы выводит строку подтверждения и создаёт PNG‑файл. Откройте изображение в любом просмотрщике, чтобы увидеть сгенерированный штрихкод.

## Заключение

В этом руководстве показано, как **создать изображение штрихкода** с использованием реализации **Macro PDF417** в Aspose.BarCode. Вы установили библиотеку, настроили внешний вид и метаданные, сохранили результат и проверили вывод.  

Отсюда вы можете изучать дополнительные **уроки по генерации штрихкодов**


## Что вам стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, опирающиеся на техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Создать PDF417 штрихкод в C# с использованием Aspose.BarCode – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [Как создать изображение PDF417 штрихкода в C# с опциями Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Как считывать штрихкоды с изображения в C# с помощью Aspose.BarCode – пошаговое руководство](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}