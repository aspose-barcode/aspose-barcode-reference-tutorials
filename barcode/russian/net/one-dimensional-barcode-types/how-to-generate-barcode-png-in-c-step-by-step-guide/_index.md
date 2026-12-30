---
category: general
date: 2026-12-30
description: Узнайте, как генерировать PNG‑изображения штрихкодов в C# с помощью Aspose.BarCode.
  Этот учебник покажет, как быстро и надёжно создать изображение штрихкода в C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate barcode png
- create barcode image c#
- Aspose.BarCode C#
- MicroPdf417 barcode
- PNG barcode export
language: ru
lastmod: 2026-12-30
og_description: Сгенерируйте PNG штрих‑кода в C# с помощью Aspose.BarCode. Следуйте
  этому полному руководству, чтобы за считанные минуты создать изображение штрих‑кода
  в C#.
og_image_alt: Example of generate barcode PNG using C# code
og_title: Создание PNG‑штрихкода на C# – полное пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  headline: How to generate barcode PNG in C# – step‑by‑step guide
  type: TechArticle
- description: Learn how to generate barcode PNG in C# with Aspose.BarCode. This tutorial
    shows you how to create barcode image C# quickly and reliably.
  name: How to generate barcode PNG in C# – step‑by‑step guide
  steps:
  - name: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
    text: '**Cache the generator** – If you generate many barcodes with the same settings,
      reuse a single `BarcodeGenerator` instance to reduce memory allocation.'
  - name: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
    text: '**Use async I/O** – Replace `Save` with `SaveAsync` (available in newer
      versions) to avoid blocking UI threads in desktop or web apps.'
  - name: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
    text: '**Compress PNG further** – Pass a `PngOptions` object with `CompressionLevel
      = 9` for smaller files without visual loss.'
  - name: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
    text: '**Validate input length** – MicroPdf417 supports up to 1,500 characters.
      Trim or split longer strings before encoding.'
  type: HowTo
tags:
- barcode
- C#
- PNG
- Aspose
title: Как создать PNG‑изображение штрихкода в C# — пошаговое руководство
url: /ru/net/one-dimensional-barcode-types/how-to-generate-barcode-png-in-c-step-by-step-guide/
---

# Как генерировать PNG штрих‑кода в C# – пошаговое руководство

Если вам нужно **генерировать PNG штрих‑кода** из кода C#, это руководство покажет полное решение. Независимо от того, создаёте ли вы систему этикеток для доставки или сканер инвентаря, вы узнаете, как **создавать изображения штрих‑кода C#** проекты, которые генерируют чёткий PNG‑вывод всего несколькими строками кода.

В этом учебнике вы:

* Установите необходимый пакет NuGet.  
* Инициализируете `BarcodeGenerator` для формата MicroPdf417.  
* Настроите размер, количество колонок и другие параметры.  
* Сохраните результат в файл PNG.  
* Проверите вывод и обработаете распространённые граничные случаи.

## Требования

Перед началом убедитесь, что у вас есть:

* Visual Studio 2022 (или любая IDE, поддерживающая .NET 6+).  
* Установлен .NET 6 SDK.  
* Доступ в Интернет для загрузки пакета NuGet Aspose.BarCode.  
* Права записи в папку, куда планируется сохранять файл PNG.

Дополнительные файлы конфигурации не требуются — всё задаётся программно.

## Шаг 1: Добавьте пакет NuGet Aspose.BarCode

Первый шаг к **генерации PNG штрих‑кода** — подключить библиотеку, способную отрисовывать штрих‑коды. Aspose.BarCode — зрелый, полностью функциональный вариант.

```bash
dotnet add package Aspose.BarCode
```

Эта команда добавит последнюю стабильную версию (на данный момент 23.12) в ваш файл проекта. После завершения восстановления вы сможете использовать пространство имён `Aspose.BarCode` в ваших C#‑файлах.

> **Полезный совет:** Если вы ищете бесплатную альтернативу, обратите внимание на `ZXing.Net` или `BarcodeLib`. API отличается, но общий порядок действий (инициализация → настройка → сохранение) остаётся тем же.

## Шаг 2: Инициализируйте генератор для штрих‑кода MicroPdf417

Теперь можно создать экземпляр `BarcodeGenerator`, который **создаст изображение штрих‑кода C#** для вас. В примере ниже используется строка `"Åspóse.Barcóde©"` для демонстрации обработки Unicode.

```csharp
using Aspose.BarCode.Generation;

// Step 2: Initialize the generator for a MicroPdf417 barcode with the desired text
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.MicroPdf417,
    "Åspóse.Barcóde©");
```

*Почему это важно:* Перечисление `EncodeTypes.MicroPdf417` указывает библиотеке использовать компактный вариант PDF417, идеальный для небольших этикеток. Конструктор также принимает данные, которые нужно закодировать, автоматически обрабатывая UTF‑8.

## Шаг 3: Установите X‑dimension (ширину модуля)

X‑dimension определяет ширину одного модуля штрих‑кода (самой маленькой полоски). Значение 2 пикселя даёт читаемое изображение без избыточного размера файла.

```csharp
// Step 3: Set the X‑dimension (module width) to 2 pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Увеличение количества пикселей делает штрих‑код крупнее и легче считываемым на дисплеях с низким разрешением, а уменьшение экономит место. Экспериментируйте со значениями от 1 до 4, чтобы подобрать оптимальное под DPI вашего принтера.

## Шаг 4: Выберите количество колонок для раскладки PDF417

MicroPdf417 может быть отрисован в 1‑4 колонках. Большее количество колонок даёт более квадратный штрих‑код, который может лучше вписаться в квадратную этикетку.

```csharp
// Step 4: Choose the number of columns (1‑4) for the PDF417 layout
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 4;
```

Если нужен более высокий штрих‑код, уменьшите количество колонок. Библиотека автоматически балансирует строки, чтобы вместить закодированные данные.

## Генерация PNG штрих‑кода с помощью Aspose.BarCode

Последний шаг — экспортировать штрих‑код в файл PNG. PNG сохраняет резкие края и поддерживает прозрачность, что делает его предпочтительным форматом для веба и печати.

```csharp
using System.IO;

// Define output directory and file name
string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
Directory.CreateDirectory(outputDir);               // Ensure the folder exists
string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

// Step 5: Save the generated barcode as a PNG image
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to: {outputPath}");
```

Перечисление `BarCodeImageFormat.Png` гарантирует безпотерянную компрессию, что критично для надёжного сканирования.

### Ожидаемый результат

После запуска программы вы должны увидеть файл с именем `MicroPdf417.png`, похожий на пример ниже:

![Generate barcode PNG example](placeholder.png){alt="Пример генерации PNG штрих‑кода с помощью кода C#"}

Откройте файл в любом просмотрщике изображений, чтобы убедиться, что штрих‑код чёткий и закодированный текст соответствует `"Åspóse.Barcóde©"`.

## Шаг 6: Программно проверьте штрих‑код (необязательно)

Если хотите автоматически убедиться, что сохранённый PNG можно декодировать, используйте `BarcodeReader` той же библиотеки:

```csharp
using Aspose.BarCode.BarCodeRecognition;

// Load the saved PNG and attempt to decode
using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
if (reader.Read())
{
    Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
}
else
{
    Console.WriteLine("Failed to decode the barcode.");
}
```

Запуск этого фрагмента должен вывести исходный текст, подтверждая, что процесс **генерации PNG штрих‑кода** завершён успешно от начала до конца.

## Обработка распространённых граничных случаев

| Ситуация                                 | На что обратить внимание                                   | Рекомендованное решение |
|------------------------------------------|------------------------------------------------------------|--------------------------|
| Unicode‑символы искажены                | Ввод содержит символы за пределами BMP (например, эмодзи). | Убедитесь, что исходный файл сохранён как UTF‑8 и задайте `barcodeGenerator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8;`. |
| PNG‑файл пустой или повреждённый        | Папка назначения не существует или нет прав записи.      | Вызовите `Directory.CreateDirectory(Path.GetDirectoryName(outputPath));` перед `Save`. |
| Штрих‑код слишком мал для сканирования   | X‑dimension установлен в 1 пиксель на принтере с низким разрешением. | Увеличьте `XDimension.Pixels` до 3‑4 или переключитесь на формат с более высоким разрешением, например TIFF. |
| Слишком много колонок вызывает “Data exceeds capacity” | Вы выбрали 4 колонки для очень длинной строки данных.    | Уменьшите количество колонок или разбейте данные на несколько штрих‑кодов. |

Предвидя эти сценарии, вы сделаете своё решение **создания изображения штрих‑кода C#** надёжным в производственной среде.

## Полезные советы для готовой к продакшену реализации

1. **Кешируйте генератор** — если генерируете много штрих‑кодов с одинаковыми настройками, переиспользуйте один экземпляр `BarcodeGenerator`, чтобы снизить расход памяти.  
2. **Используйте асинхронный ввод‑вывод** — замените `Save` на `SaveAsync` (доступно в новых версиях), чтобы не блокировать UI‑потоки в настольных или веб‑приложениях.  
3. **Дополнительная компрессия PNG** — передайте объект `PngOptions` с `CompressionLevel = 9` для уменьшения размера файлов без потери качества.  
4. **Проверяйте длину ввода** — MicroPdf417 поддерживает до 1 500 символов. Обрезайте или разбивайте более длинные строки перед кодированием.

## Полный рабочий пример

Ниже представлено автономное консольное приложение, объединяющее все шаги. Скопируйте код в новый `.csproj` и запустите — он создаст `MicroPdf417.png` в папке `Barcodes` вашего проекта.

```csharp
using System;
using System.IO;
using System.Text;
using Aspose.BarCode.Generation;
using Aspose.BarCode.BarCodeRecognition;

class Program
{
    static void Main()
    {
        // 1️⃣ Define output path and ensure the directory exists
        string outputDir = Path.Combine(Directory.GetCurrentDirectory(), "Barcodes");
        Directory.CreateDirectory(outputDir);
        string outputPath = Path.Combine(outputDir, "MicroPdf417.png");

        // 2️⃣ Initialize generator with Unicode text
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
        generator.Parameters.Barcode.CodeTextEncoding = Encoding.UTF8; // guarantee proper encoding

        // 3️⃣ Configure size and layout
        generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
        generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

        // 4️⃣ Save as PNG
        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to: {outputPath}");

        // 5️⃣ Optional verification
        using var reader = new BarcodeReader(outputPath, DecodeType.MicroPdf417);
        if (reader.Read())
        {
            Console.WriteLine($"Decoded text: {reader.GetCodeText()}");
        }
        else
        {
            Console.WriteLine("Failed to decode the generated barcode.");
        }
    }
}
```

Запуск программы создаёт PNG‑файл и выводит декодированный текст, подтверждая, что процесс **генерации PNG штрих‑кода** работает безупречно.

## Заключение

Теперь вы знаете, как **генерировать PNG штрих‑кода** в C# и как **создавать изображения штрих‑кода C#**, которые надёжны, настраиваемы и готовы к продакшену. Установив Aspose.BarCode, инициализировав генератор, настроив размеры, выбрав раскладку колонок и сохранив в PNG, вы получаете высококачественный штрих‑код с минимальным объёмом кода.

**Следующие шаги, которые стоит изучить**

* Создавать изображения штрих‑кода C# для других символьных систем, таких как QR, Code128 или DataMatrix.  
* Интегрировать генерацию PNG в ASP.NET

## Что вам стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Как создать микросхему pdf417 и сгенерировать PNG в C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)
- [Генерация PDF417 штрих‑кода в виде PNG в C# – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Создание изображения штрих‑кода и сохранение в формате PNG в C# с Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)