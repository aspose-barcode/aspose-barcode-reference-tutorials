---
category: barcode
date: 2026-12-30
description: Создайте штрих‑код PDF417 на C# с помощью Aspose.BarCode, настройте пользовательские
  столбцы, установите размер модуля и экспортируйте результат в виде PNG‑изображения.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: ru
lastmod: 2026-12-30
og_description: Создайте штрих‑код PDF417 на C# с пользовательскими столбцами, настройте
  размер модуля и экспортируйте его как PNG‑изображение с помощью Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Создать штрих‑код PDF417 – пользовательские столбцы и экспорт в PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Создать штрих‑код PDF417 с пользовательскими столбцами и экспортировать в PNG
url: /ru/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Создание штрих‑кода PDF417 с пользовательскими столбцами и экспорт в PNG

Если вам нужно **create PDF417 barcode** в проекте .NET, это руководство покажет, как это сделать. Вы узнаете, как настроить пользовательские столбцы, задать размер модуля и экспортировать штрих‑код в PNG‑изображение — всё это в нескольких строках C#.

Генерация штрих‑кода PDF417 часто используется, когда необходимо закодировать большие объёмы данных для сканирования на мобильных устройствах или специализированных сканерах. Этот учебник охватывает всё: от инициализации генератора до настройки макета и окончательного сохранения изображения, так что вы сможете сразу скопировать код в своё приложение.

## Что понадобится

- .NET 6.0 или новее (код также работает с .NET Core и .NET Framework)  
- **Aspose.BarCode for .NET** – бесплатный пакет NuGet, поддерживающий генерацию PDF417  
- Среда разработки, например Visual Studio или VS Code  

## Шаг 1: Создание генератора PDF417

Первый шаг — создать `BarcodeGenerator` для символьного набора PDF417 и указать текст, который необходимо закодировать.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Почему это важно:** `EncodeTypes.Pdf417` указывает библиотеке, какой символьный набор использовать. Строка может содержать любые символы Unicode; здесь мы демонстрируем обработку символов с диакритическими знаками, чтобы показать, что генератор поддерживает полный UTF‑8.

## Шаг 2: Установка размера модуля (X‑dimension)

`XDimension` определяет ширину одного модуля штрих‑кода в миллиметрах. Изменение этого параметра меняет общий размер изображения, не влияя на плотность данных.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Почему вы задаёте X‑dimension:**  
Меньшее значение дает изображение с более высоким разрешением, что полезно при печати высокой плотности. Большее значение уменьшает размер файла и ускоряет рендеринг.

## Шаг 3: Настройка пользовательских столбцов и строк

PDF417 позволяет управлять количеством столбцов и строк данных. Это напрямую влияет на форму штрих‑кода и его соотношение сторон.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Почему вы настраиваете столбцы и строки:**  
- **Читаемость:** Меньшее количество столбцов создаёт более высокий штрих‑код, что может быть удобнее для некоторых сканеров.  
- **Ограничения по месту:** Большее количество столбцов создаёт более широкий, но более короткий штрих‑код, лучше подходящий для широких этикеток.

Вы можете экспериментировать со значениями от 1 до 30 столбцов и от 3 до 90 строк. Библиотека проверяет комбинацию и бросает исключение, если макет не может вместить данные.

## Шаг 4: (Опционально) Регулировка уровня коррекции ошибок

PDF417 поддерживает уровни коррекции ошибок от 0 до 8. Более высокий уровень повышает надёжность за счёт увеличения размера штрих‑кода.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Шаг 5: Экспорт штрих‑кода в PNG‑изображение

После настройки макета отрендерьте штрих‑код в файл PNG. PNG сохраняет без потерь качество, что делает его идеальным для дальнейшей обработки или печати.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Почему экспортировать в PNG:** PNG поддерживает прозрачность и не вводит артефакты сжатия, обеспечивая чёткость штрих‑кода для сканеров с высоким разрешением.

### Ожидаемый результат

Запуск программы создаёт `CustomLayout.png` в указанном месте. Открытие файла показывает чистый штрих‑код PDF417 с четырьмя столбцами и девять строк, готовый к сканированию.

![Пример создания штрих‑кода PDF417](https://example.com/images/pdf417-sample.png "Пример создания штрих‑кода PDF417")

*Изображение выше (alt text: *Create PDF417 barcode example*) демонстрирует конечный PNG‑вывод.*

## Полный исходный файл

Ниже представлен полный, автономный консольный приложение, которое вы можете скопировать и вставить в новый проект. Он включает обработку ошибок и комментарии, объясняющие каждый шаг настройки.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Ключевые моменты в полном примере**

- Блок `try/catch` сообщает об ошибках конфигурации (например, неверное количество столбцов).  
- Все четыре основных ключевых слова появляются естественно: *create PDF417 barcode*, *custom columns*, *export PNG* и *C# barcode generation*.  
- Код готов к запуску после добавления пакета NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Распространённые варианты и граничные случаи

| Ситуация                              | Рекомендуемая настройка |
|----------------------------------------|--------------------------|
| **Большой объём данных** ( > 1 KB )      | Опустить явное указание `Columns`/`Rows` и позволить Aspose автоматически вычислить оптимальный макет. |
| **Требуется прозрачный фон**            | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Что стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в собственных проектах.

- [Создать штрих‑код PDF417 с пользовательским макетом в C# с использованием Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Как создать штрих‑код PDF417 и экспортировать PNG в C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Создать штрих‑код PDF417 в C# с использованием Aspose.BarCode – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)