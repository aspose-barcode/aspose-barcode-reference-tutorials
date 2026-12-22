---
category: general
date: 2026-12-22
description: Изучите, как считывать штрихкоды с изображения в C#, используя полный
  пример считывателя штрихкодов, который обрабатывает поля Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: ru
lastmod: 2026-12-22
og_description: Считывайте штрихкоды с изображения на C# с помощью полного примера
  считывателя штрихкодов. Следуйте пошаговому руководству, чтобы декодировать Macro
  PDF417 и получить доступ к расширенным полям.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Считывание штрихкодов с изображения в C# – полный пример сканера штрихкодов
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Как считывать штрихкоды с изображения с помощью примера считывателя штрихкодов
  на C#
url: /ru/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как считывать штрихкоды с изображения с примером считывателя штрихкодов на C#

Если вам нужно **read barcodes from image** в .NET‑приложении, это руководство покажет готовый к запуску пример считывателя штрихкодов на C#. К концу урока у вас будет консольная программа, которая декодирует штрихкод Macro PDF417, выводит базовые данные и извлекает расширенные поля Macro PDF417.

Считывание штрихкодов с изображения — распространённая задача для систем учёта, оцифровки документов и мобильных сканирующих приложений. Подход, продемонстрированный здесь, работает с любым файлом изображения, поддерживаемым библиотекой штрихкодов, и может быть адаптирован под другие символьные наборы.

## Предварительные требования

Перед началом убедитесь, что у вас есть:

* .NET 6 SDK или более поздняя версия (код также компилируется с .NET Framework 4.7.2+)
* Среда разработки C#, например Visual Studio 2022, Visual Studio Code или Rider
* NuGet‑пакет **Aspose.BarCode for .NET** (предоставляет классы `BarCodeReader`, `DecodeType` и `BarCodeResult`)
* Файл изображения, содержащий штрихкод Macro PDF417 (например, `MacroPdf417.png`)

Добавьте библиотеку в проект следующей командой:

```bash
dotnet add package Aspose.BarCode
```

## Считывание штрихкодов с изображения – настройка считывателя

Создайте новый консольный проект и подключите библиотеку штрихкодов.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Откройте `Program.cs` и добавьте необходимые директивы `using`:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Эти пространства имён предоставляют `BarCodeReader`, `DecodeType` и классы‑результаты, которые вы будете использовать.

## Шаг 1: Инициализировать считыватель штрихкодов C# для изображения Macro PDF417

Создайте экземпляр `BarCodeReader`, указывающий путь к файлу изображения и сообщающий библиотеке, какой символьный набор искать.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Почему это важно*: указание `DecodeType.MacroPdf417` ограничивает сканирование форматом Macro PDF417, что повышает производительность и избавляет от ложных срабатываний от других типов штрихкодов.

## Шаг 2: Декодировать все штрихкоды, присутствующие на изображении

Одно изображение может содержать несколько символов Macro PDF417. Пройдитесь по коллекции, возвращаемой `ReadBarCodes()`, чтобы обработать каждый из них.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` возвращает `IEnumerable<BarCodeResult>`, который можно безопасно перечислять внутри блока `using`.

## Шаг 3: Вывести базовую информацию о штрихкоде

Внутри цикла выведите наиболее часто используемые поля: название типа и декодированный текст.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` сообщает точный символьный набор (например, “MacroPdf417”), а `CodeText` содержит необработанные данные, закодированные в штрихкоде.

## Шаг 4: Доступ к специфическим расширенным полям Macro PDF417

Macro PDF417 добавляет метаданные, помогающие восстанавливать много‑сегментные документы. SDK Aspose.BarCode предоставляет эти поля через свойство `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Почему эти поля полезны*  

* **MacroPdf417FileID** уникально идентифицирует логический файл во всех сегментах.  
* **MacroPdf417SegmentID** указывает порядковый номер текущего сегмента.  
* **MacroPdf417SegmentCount** показывает, сколько сегментов принадлежит файлу.  
* **MacroPdf417FileName** хранит оригинальное имя файла, которое можно использовать для восстановления.

## Полный рабочий пример

Ниже приведён полный файл `Program.cs`, объединяющий все шаги. Замените `YOUR_DIRECTORY` реальным путём к вашему изображению.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Что следует изучить дальше?


Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [How to decode PDF417 barcodes in C# and read barcode image C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}