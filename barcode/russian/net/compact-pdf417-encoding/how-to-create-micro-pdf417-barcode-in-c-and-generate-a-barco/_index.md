---
category: general
date: 2026-11-30
description: Узнайте, как создать микросканер PDF417 в C# и создать изображение штрихкода
  в C# с полным, исполняемым примером.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: ru
lastmod: 2026-11-30
og_description: Создайте микробаркод PDF417 в C# и изображение штрихкода в C# с помощью
  этого полного руководства, включающего полный исходный код и рекомендации по лучшим
  практикам.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Создание микро‑PDF417 штрих‑кода в C# – пошаговое руководство
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Как создать микробаркод PDF417 в C# и сгенерировать изображение штрихкода
url: /ru/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать микросхему PDF417 в C# и сгенерировать изображение штрих‑кода

Если вам нужно **создать микросхему PDF417** в .NET‑приложении, это руководство покажет, как это сделать, и как **создать изображение штрих‑кода C#** файлы, которые можно использовать в отчетах, этикетках или мобильных приложениях. Вы увидите полностью готовый к запуску пример, поймёте, почему каждый параметр важен, и научитесь адаптировать код под разные требования.

В руководстве рассматривается:

* Настройка библиотеки генерации штрих‑кодов  
* Конфигурация X‑размера и количества колонок для символа Micro PDF417  
* Сохранение результата в файл PNG  
* Советы по работе с Unicode‑символами и масштабированию изображения  

Никакой внешней документации не требуется — просто скопируйте код, запустите его, и у вас появится изображение штрих‑кода на диске.

## Требования

Прежде чем начать, убедитесь, что у вас есть:

* .NET 6.0 или новее (код также работает с .NET Framework 4.7+)  
* Ссылка на библиотеку генерации штрих‑кодов, поддерживающую Micro PDF417, например **Aspose.BarCode for .NET** или **GroupDocs.Barcode**. В примере используется пространство имён Aspose, но вызовы API похожи и в других библиотеках.  
* IDE или редактор, с которым вам удобно работать (Visual Studio, Rider или VS Code)

## Шаг 1: Установите библиотеку штрих‑кодов

Добавьте пакет NuGet в ваш проект:

```bash
dotnet add package Aspose.BarCode
```

Пакет предоставляет класс `BarcodeGenerator`, перечисление `EncodeTypes` и перечисление `BarCodeImageFormat`, используемые далее.

## Шаг 2: Инициализируйте генератор и выберите формат Micro PDF417

Создание **Micro PDF417 штрих‑кода** начинается с конструктора `BarcodeGenerator`. Вы передаёте значение перечисления `EncodeTypes.MicroPdf417` и текст, который нужно закодировать.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Почему это важно*: `EncodeTypes.MicroPdf417` указывает библиотеке генерировать компактную версию PDF417, что идеально подходит для небольших этикеток или мобильных экранов. Строка данных может содержать Unicode‑символы; генератор автоматически выбирает подходящий режим кодирования.

## Шаг 3: Установите X‑размер (ширину модуля) в пикселях

X‑размер определяет, насколько широким будет каждый модуль штрих‑кода. Значение 2 пикселя даёт чёткое, сканируемое изображение при небольшом общем размере.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Совет**: Если нужен более крупный штрих‑код для печати на плакате, увеличьте это значение до 4 или 5 пикселей. Уменьшение ниже 1 пикселя может сделать штрих‑код нечитаемым большинством сканеров.

## Шаг 4: Выберите количество колонок

Micro PDF417 позволяет указать, сколько колонок должно быть у символа. Четыре колонки обеспечивают баланс читаемости и компактности для большинства сценариев.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Особый случай**: При кодировании очень длинных строк библиотека может автоматически увеличить количество колонок. Вы можете переопределить это поведение, также задав `Rows`, если требуется фиксированная раскладка.

## Шаг 5: Сохраните штрих‑код в виде PNG‑изображения

Наконец, запишите штрих‑код в файл. PNG сохраняет чёткие границы, необходимые для надёжного сканирования.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

После выполнения программы вы найдёте `MicroPdf417.png` на рабочем столе. Открытие файла покажет чистый символ Micro PDF417, который кодирует исходный Unicode‑текст.

## Полный, готовый к запуску пример

Объединив все части, получаем полный исходный файл, который можно скопировать в новый консольный проект:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Ожидаемый вывод

Запуск программы выводит строку подтверждения:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Открытие PNG‑файла отображает компактный Micro PDF417 штрих‑код, который кодирует строку `Åspóse.Barcóde©`.

## Часто задаваемые вопросы и способы их решения

| Вопрос | Ответ |
|----------|--------|
| **Могу ли я генерировать другие форматы изображений?** | Да. Замените `BarCodeImageFormat.Png` на `Jpeg`, `Bmp` или `Gif` в зависимости от ваших downstream‑требований. |
| **Что делать, если штрих‑код выглядит слишком маленьким на экранах с высоким DPI?** | Увеличьте `XDimension.Pixels` или задайте `generator.Parameters.Barcode.YDimension.Pixels` для контроля вертикального масштабирования. |
| **Нужно ли вручную задавать уровень коррекции ошибок?** | Micro PDF417 использует встроенную коррекцию ошибок; библиотека автоматически выбирает оптимальный уровень в зависимости от длины ваших данных. |
| **Как встроить PNG в PDF‑отчёт?** | Используйте PDF‑библиотеку (например, iText7), чтобы добавить поток изображения, возвращаемый `generator.GenerateBarCodeImage()`, вместо сохранения его на диск. |
| **Безопасен ли Unicode‑текст для всех сканеров?** | Большинство современных сканеров поддерживают UTF‑8 в PDF417. Если возникнут проблемы совместимости, замените специальные символы их ASCII‑эквивалентами перед кодированием. |

## Профессиональный совет: переиспользуйте генератор для пакетной обработки

Если нужно создать множество штрих‑кодов (например, для каталога продукции), создайте экземпляр `BarcodeGenerator` один раз, меняйте `generator.CodeText` для каждого элемента и вызывайте `Save` многократно. Это избавит от накладных расходов на повторное создание объекта и ускорит пакетные задачи.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Заключение

Теперь вы знаете, как **создать микросхему PDF417** в C# и **создать изображение штрих‑кода C#**, готовые к печати, встраиванию или цифровому распространению. Пример демонстрирует основные шаги — инициализацию генератора, настройку X‑размера и колонок, а также сохранение PNG‑изображения — а также охватывает распространённые варианты, такие как разные форматы изображений, масштабирование и пакетная обработка.

### Что изучать дальше

* **Отсканировать штрих‑код** с помощью мобильного SDK (например, ZXing.Net), чтобы проверить читаемость.  
* **Сгенерировать другие 2‑D символы** такие как QR Code или Data Matrix, используя тот же класс `BarcodeGenerator`.  
* **Настроить цвета**, задав `generator.Parameters.Barcode.ForeColor` и `BackColor`.  
* **Интегрировать с ASP.NET Core**, чтобы по запросу через API‑конечную точку отдавать изображения штрих‑кодов.

Экспериментируйте с настройками, заменяйте примерный текст и внедряйте код в свои проекты. Приятного кодинга!

## Что следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в собственных проектах.

- [Как создать микросхему PDF417 и конвертировать её в PNG в C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Создать PNG штрих‑кода в C# – полный гид по GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [Как создать микросхему PDF417 в C# – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}