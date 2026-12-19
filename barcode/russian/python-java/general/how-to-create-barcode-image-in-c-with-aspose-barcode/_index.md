---
category: general
date: 2026-12-19
description: Узнайте, как создать изображение штрихкода в C# — сгенерировать штрихкод,
  задать столбцы, задать строки и сохранить PNG‑файлы с помощью Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: ru
lastmod: 2026-12-19
og_description: Быстро создавайте изображение штрихкода в C#. Этот учебник показывает,
  как генерировать штрихкод, задавать столбцы, задавать строки и сохранять PNG‑файлы
  с помощью Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Создайте изображение штрих‑кода в C# — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Как создать изображение штрихкода в C# с помощью Aspose.BarCode
url: /ru/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать изображение штрих‑кода в C# с помощью Aspose.BarCode

Если вам нужно **создать изображение штрих‑кода** в приложении .NET, это руководство покажет вам полное, готовое к запуску решение. Вы увидите, как **генерировать штрих‑код**, настроить количество столбцов, изменить количество строк и сохранить результаты в виде PNG‑файлов — всё с помощью библиотеки Aspose.BarCode для C#.

Создание штрих‑кодов — распространённая потребность для систем учёта, платформ продажи билетов и точек продаж. К концу этого руководства у вас будет два PNG‑файла (`DatabarCols4.png` и `DatabarRows3.png`), демонстрирующие, как управлять макетом штрих‑кода DataBar Expanded Stacked.

## Требования

* .NET 6.0 SDK или новее (код также работает с .NET Framework 4.6+)
* Visual Studio 2022 или любой IDE, совместимый с C#
* Ссылка NuGet на **Aspose.BarCode** (бесплатная пробная версия подходит для разработки)

Вы можете добавить пакет из командной строки:

```bash
dotnet add package Aspose.BarCode
```

> **Подсказка:** Если вы планируете генерировать множество штрих‑кодов пакетно, переиспользуйте один экземпляр `BarcodeGenerator` и меняйте только параметры, которые отличаются. Это уменьшает выделения памяти.

## Шаг 1: Настройка папки вывода

Сначала определите, куда будут записываться PNG‑файлы. Приведённый ниже код создаёт каталог, если он не существует.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Шаг 2: Создание генератора штрих‑кода и генерация базового штрих‑кода

Шаг **как сгенерировать штрих‑код** использует `EncodeTypes.DatabarExpandedStacked`. Этот тип поддерживает настройку столбцов и строк, которые мы изменим позже.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Шаг 3: Как задать столбцы – настройка 4 столбцов

Штрих‑код DataBar может быть разбит на несколько столбцов. По умолчанию используется 1 столбец, но вы можете изменить его с помощью свойства `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Почему столбцы важны:** Большее количество столбцов распределяет данные по горизонтали, что может быть полезно, когда штрих‑код должен помещаться на широкой этикетке или когда сканирующее устройство ожидает определённый макет.

## Шаг 4: Как задать строки – настройка 3 строк

После сохранения изображения с настроенными столбцами вы можете изменить количество строк. Шаг **как задать строки** демонстрирует это.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Почему строки важны:** Добавление строк складывает штрих‑код вертикально, что может уменьшить общую ширину изображения и улучшить читаемость на узких поверхностях.

## Шаг 5: Полный исходный код для быстрого копирования

Ниже представлен полный, автономный пример программы. Скопируйте его в новый консольный проект (`dotnet new console`) и запустите. Два PNG‑файла появятся в папке `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Ожидаемый вывод

Запуск программы выводит сообщения в консоль, похожие на:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Откройте два PNG‑файла, чтобы увидеть визуальную разницу:

* **DatabarCols4.png** – одна строка, разбитая на четыре горизонтальных столбца.  
* **DatabarRows3.png** – те же данные, сложенные в три вертикальные строки.

Оба изображения являются корректными **изображениями штрих‑кода**, которые могут быть считаны любым стандартным считывателем DataBar.

## Часто задаваемые вопросы и особые случаи

| Question | Answer |
|----------|--------|
| *Можно ли использовать другой тип штрих‑кода?* | Да. Замените `EncodeTypes.DatabarExpandedStacked` на любой поддерживаемый тип (например, `EncodeTypes.Code128`). Настройки столбцов/строк применимы только к семействам DataBar. |
| *Что делать, если нужен другой формат изображения?* | Измените `BarCodeImageFormat.Png` на `Jpeg`, `Bmp` или `Gif`. Метод `Save` автоматически обрабатывает конвертацию. |
| *Нужно ли освобождать генератор?* | `BarcodeGenerator` реализует `IDisposable`. В длительно работающем сервисе оберните его в блок `using` или вызовите `Dispose()` после завершения. |
| *Как задать размер изображения?* | Используйте `barcodeGenerator.Parameters.Image.Width` и `Height` перед вызовом `Save`. |
| *Достаточна ли бесплатная пробная версия для продакшна?* | Пробная версия отключает водяной знак и подходит для разработки. Для продакшн‑использования приобретите лицензию. |

## Заключение

Теперь вы знаете, как **создавать файлы изображений штрих‑кода** в C# с помощью Aspose.BarCode, как **генерировать штрих‑код**, как **задать столбцы** и как **задать строки**. Полный пример демонстрирует весь процесс от настройки проекта до сохранённых PNG‑файлов.

Далее вы можете изучить:

* Добавление пользовательских **цветов штрих‑кода** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Встраивание штрих‑кода в PDF с помощью Aspose.PDF
* Генерацию нескольких штрих‑кодов в цикле для массовой маркировки инвентаря

Удачной разработки, и не стесняйтесь экспериментировать с другими символьными системами штрих‑кодов и настройками изображений!

## Что стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как задать столбцы и строки штрих‑кода с помощью C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Как сгенерировать штрих‑код с пользовательским размером и сохранить изображение в C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Как создать изображение штрих‑кода с Aspose.Barcode в C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}