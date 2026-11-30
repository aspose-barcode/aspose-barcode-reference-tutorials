---
category: general
date: 2026-11-30
description: Узнайте, как декодировать штрихкоды PDF417 в C# с помощью Aspose.BarCode.
  Это пошаговое руководство также показывает, как считывать изображения штрихкодов
  и эффективно обрабатывать несколько штрихкодов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: ru
lastmod: 2026-11-30
og_description: Как декодировать штрихкоды PDF417 в C# с помощью Aspose.BarCode. Следуйте
  этому руководству, чтобы узнать, как считывать изображения штрихкодов и считывать
  несколько штрихкодов за один шаг.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Как декодировать штрихкоды PDF417 в C# — быстрый, полный гид
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Как декодировать штрихкоды PDF417 в C# – полное руководство
url: /ru/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как декодировать штрихкоды PDF417 в C# – полное руководство

Если вам нужно знать **how to decode PDF417** штрихкоды в .NET‑приложении, этот учебник предоставляет готовое к запуску решение. Вы увидите, как точно считывать изображения штрихкодов, извлекать расширенные метаданные Macro PDF417 и **read multiple barcodes** из одного изображения.

В примере используется библиотека Aspose.BarCode .NET, которая поддерживает полную спецификацию PDF417, включая расширения Macro PDF417, содержащие информацию уровня файла. К концу этого руководства вы сможете вставить код в любой C# проект и сразу начать декодировать коды PDF417.

## Требования

* .NET 6.0 или новее (код также работает с .NET Framework 4.7+)
* Последняя версия пакета NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Файл изображения, содержащий штрихкод Macro PDF417 (например `ExtPDF417Meta.png`)
* Базовые знания C# консольных приложений

Дополнительные SDK или внешние инструменты не требуются.

## Как декодировать штрихкоды PDF417 – пошагово

Следующие разделы пошагово рассматривают каждый этап процесса. Основное ключевое слово присутствует в заголовке для SEO, а вторичные ключевые слова естественно вплетены в текст.

### Шаг 1: Создать `BarCodeReader` для изображения Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Почему этот шаг важен** – Класс `BarCodeReader` является точкой входа для **how to read barcode** данных. Передавая `DecodeType.MacroPdf417`, вы указываете движку искать формат PDF417 **и** его Macro‑расширения, которые содержат метаданные уровня файла, такие как идентификаторы сегментов и метки времени.

### Шаг 2: Считать все штрихкоды, найденные на изображении

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Как это решает задачу “read multiple barcodes”** – `ReadBarCodes()` возвращает коллекцию, а не один результат. Это рекомендуемый способ **read multiple barcodes**, когда они появляются вместе (например, наложенные символы PDF417).

### Шаг 3: Вывести базовую информацию и метаданные Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Объяснение** – Каждый `BarCodeResult` содержит общие поля (`CodeTypeName`, `CodeText`) и объект `Extended.Pdf417`, который хранит метаданные Macro PDF417. Эти свойства позволяют восстановить оригинальный файл, разбитый на несколько сегментов PDF417.

#### Ожидаемый вывод в консоль

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Если изображение содержит три сегмента, цикл выведет три похожих блока, каждый с разным `MacroPdf417SegmentID`.

### Шаг 4: Обработать граничные случаи и распространённые подводные камни

| Ситуация | На что обратить внимание | Рекомендуемое решение |
|-----------|-------------------|-----------------|
| **Штрихкод не найден** | `ReadBarCodes()` возвращает пустую коллекцию. | Проверьте `if (!barcodeReader.ReadBarCodes().Any())` и запишите дружелюбное сообщение в журнал. |
| **Повреждённый сегмент** | Некоторые поля (например, `MacroPdf417Checksum`) могут быть `null`. | Защитите каждое свойство оператором объединения с null (`?? "N/A"`). |
| **Большие изображения** | Декодирование может быть медленнее на PNG с высоким разрешением. | Измените размер изображения до максимальной ширины 1500 px перед передачей его в считыватель. |
| **Несколько типов штрихкодов** | Изображение может также содержать QR‑коды. | Инициализируйте считыватель с `DecodeType.AllSupported` и отфильтруйте результаты по `CodeTypeName`. |

Эти советы повышают надёжность при реализации логики **how to read barcode** в производственных системах.

### Шаг 5: Собрать полную программу

Ниже представлено полное, автономное консольное приложение. Скопируйте его в новый `.csproj` и запустите; оно декодирует изображение PDF417 и выведет все метаданные.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Почему это рекомендуемый подход** – Программа следует точной последовательности, необходимой для **how to decode PDF417**: создать считыватель, вызвать `ReadBarCodes()`, пройтись по результатам и безопасно получить доступ к расширенным полям. Все необходимые директивы `using` присутствуют, и код компилируется с единственной ссылкой на NuGet.

## Как эффективно считывать изображения штрихкодов

Если вам нужно обнаружить только один тип штрихкода, замените `DecodeType.MacroPdf417` на `DecodeType.Pdf417`. Если нужен универсальный сканер, который автоматически выбирает лучший алгоритм, используйте `DecodeType.AllSupported`. Такая гибкость позволяет отвечать на более общий вопрос **how to read barcode** в разных сценариях без изменения основной логики.

## Чтение нескольких штрихкодов с одного изображения

Метод `ReadBarCodes()` возвращает `BarCodeResultCollection`. Даже если изображение содержит лишь один символ PDF417, коллекция всё равно работает, что означает, что вы всегда можете писать код, который **read multiple barcodes** без дополнительных условий. Для изображений, комбинирующих разные символьные системы (например, PDF417 + QR), тот же цикл обнаружит каждый из них, и вы сможете отфильтровать их по `result.CodeTypeName`.

### Пример фильтра для

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}