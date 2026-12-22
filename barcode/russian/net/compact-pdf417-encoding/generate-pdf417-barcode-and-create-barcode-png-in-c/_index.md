---
category: barcode
date: 2026-12-22
description: Создайте штрих‑код PDF417 на C# и узнайте, как создать PNG‑изображение
  с пользовательским макетом — быстрый гид по генерации штрих‑кодов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: ru
lastmod: 2026-12-22
og_description: Создайте штрих‑код PDF417 на C# и узнайте, как создать PNG‑изображение
  с пользовательским макетом. Следуйте полному примеру, чтобы получить готовый к использованию
  файл штрих‑кода.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Создание штрих‑кода PDF417 и генерация PNG‑изображения штрих‑кода в C# –
  пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Генерация штрих‑кода PDF417 и создание PNG‑изображения штрих‑кода в C#
url: /ru/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создание PDF417 штрих‑кода и PNG‑изображения штрих‑кода в C#

Если вам нужно **создать PDF417 штрих‑код** для посадочного талона, билета или бирки инвентаря, это руководство покажет, как сделать это в C#. В первых нескольких строках вы увидите полностью готовый, исполняемый пример, который создает PDF417 штрих‑код и сохраняет его как PNG‑изображение. Вы также узнаете **как создать PDF417** с пользовательским макетом, чтобы штрих‑код соответствовал требуемому размеру.

В этом руководстве рассматривается всё, что вам нужно:

* Необходимый пакет NuGet и пространства имён.  
* Пошаговый код, который инициализирует генератор, настраивает столбцы, строки и коррекцию ошибок, и записывает PNG‑файл.  
* Советы по работе с большими строками данных, настройке разрешения изображения и встраиванию штрих‑кода в PDF‑документ.

Предыдущий опыт работы с библиотеками штрих‑кодов не требуется — достаточно базовой среды разработки .NET.

## Требования

* .NET 6.0 SDK или новее (код также работает с .NET Core 3.1+).  
* Visual Studio 2022, VS Code или любой IDE, поддерживающий C#.  
* Пакет NuGet **Aspose.BarCode for .NET** (или любая библиотека, предоставляющая `BarcodeGenerator` с `EncodeTypes.Pdf417`). Установите его с помощью:

```bash
dotnet add package Aspose.BarCode
```

## Шаг 1: Инициализация генератора PDF417 штрих‑кода

Первая строка создаёт экземпляр `BarcodeGenerator`, указывает библиотеке использовать символьность PDF417 и передаёт данные, которые необходимо закодировать.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Почему это важно** – `EncodeTypes.Pdf417` выбирает 2‑D стандарт PDF417, который может хранить до 1 800 символов. Конструктор также проверяет длину данных, поэтому вы получаете исключение сразу, если строка слишком длинная.

## Шаг 2: Настройка пользовательского макета (столбцы, строки и коррекция ошибок)

PDF417 позволяет управлять количеством столбцов и строк, что напрямую влияет на ширину и высоту штрих‑кода. Регулирование этих параметров помогает разместить штрих‑код в заранее заданном размере этикетки.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Почему вы можете изменить эти настройки**  

* **Columns** (Столбцы) влияют на горизонтальный размер; меньше столбцов делает штрих‑код уже.  
* **Rows** (Строки) влияют на вертикальный размер; больше строк увеличивает высоту, но улучшает читаемость на сканерах с низким разрешением.  
* **ErrorLevel** (Уровень ошибки) добавляет избыточные данные, полезные, когда штрих‑код может быть повреждён или напечатан на низкокачественном носителе.

## Шаг 3: Сохранение штрих‑кода как PNG‑изображения

PNG — формат без потерь, что делает его идеальным для печати и отображения на экране. Метод `Save` записывает сгенерированное изображение на диск.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Что вы увидите** – В папке проекта появится файл `CustomPdf417.png`. При открытии вы увидите чистый PDF417 штрих‑код, который кодирует указанный вами URL.

## Полный, исполняемый пример

Создайте новый консольный проект (`dotnet new console`), замените сгенерированный `Program.cs` кодом ниже и запустите его. Программа создаст PNG‑файл в той же папке, что и исполняемый файл.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Ожидаемый вывод в консоль**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Откройте PNG‑файл в любом просмотрщике изображений, чтобы убедиться, что штрих‑код сгенерирован корректно.

## Обработка больших строк данных

PDF417 может кодировать до 1 800 символов, но настройки столбцов/строк по умолчанию могут быть недостаточными для очень длинных строк. Если вы получаете `ArgumentException` о недостаточном количестве строк, позвольте библиотеке вычислить оптимальный размер:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Установка `AutoSize` в `true` позволяет Aspose автоматически выбирать комбинацию столбцов/строк, подходящую под данные, устраняя необходимость ручной настройки.

## Встраивание штрих‑кода в PDF (необязательно)

Если вам нужен штрих‑код внутри PDF‑отчёта, вы можете сохранить его в `MemoryStream` и добавить в документ Aspose.PDF без создания промежуточного файла:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Этот подход сохраняет всё в памяти, что быстрее для веб‑служб, генерирующих PDF‑файлы «на лету».

## Распространённые ошибки и как их избежать

| Проблема | Причина | Решение |
|----------|---------|---------|
| Штрих‑код выглядит размытым при печати | PNG сохранён с низким DPI | Установите `generator.Parameters.ImageResolution = 300;` перед `Save`. |
| Сканер не может прочитать штрих‑код | Недостаточная коррекция ошибок | Увеличьте `ErrorLevel` (0‑8). |
| Исключение File‑not‑found | Неверный путь вывода | Используйте `Path.Combine(Directory.GetCurrentDirectory(), ...)` или укажите абсолютный путь. |
| Данные усечены | Данные превышают 1 800 символов | Разделите данные на несколько штрих‑кодов или переключитесь на символьность с большей ёмкостью (например, QR). |

## Совет: Добавление читаемого человеком текста

Если вы хотите, чтобы закодированное значение отображалось под штрих‑кодом, включите подпись:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Текст будет отрисован автоматически при сохранении изображения.

## Заключение

Теперь вы знаете, как **создать PDF417 штрих‑код** в C# и **создавать PNG‑файлы штрих‑кода** с пользовательским макетом. Полный пример охватывает инициализацию, настройку макета, настройку коррекции ошибок, разрешение изображения и сохранение файла. Optional sections

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как создать PDF417 штрих‑код с помощью Aspose – Полное руководство](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Создать PDF417 штрих‑код с пользовательским макетом в C# с использованием Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Как создать PDF417 штрих‑код в C# – компактный пример](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}