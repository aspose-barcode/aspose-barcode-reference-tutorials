---
category: barcode
date: 2026-12-30
description: Быстро генерируйте штрих‑код PDF417 на C#. Узнайте, как включить компактный
  режим, задать количество столбцов и сохранить результат в виде PNG‑изображения.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: ru
lastmod: 2026-12-30
og_description: Создайте штрих‑код PDF417 на C# с помощью Aspose.BarCode. Это руководство
  показывает, как включить компактный режим, задать количество столбцов и создать
  PNG‑изображение.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Генерация штрихкода PDF417 в C# – учебник по компактному режиму
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Создание штрих‑кода PDF417 в C# в компактном режиме – пошаговое руководство
url: /ru/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Генерация штрих‑кода PDF417 в C# в компактном режиме – пошаговое руководство

Если вам нужно **создать штрих‑код PDF417 в C#**, это руководство проведёт вас через полное, готовое к запуску решение. Вы увидите, как библиотека Aspose.BarCode создаёт компактный символ PDF417, настраивает размер модуля и сохраняет результат в виде PNG‑файла.

Создание штрих‑кода PDF417 часто требуется, когда нужно закодировать большие объёмы данных для билетов, посадочных талонов или этикеток инвентаря. К концу этого руководства у вас будет отдельная консольная программа, генерирующая изображение компактного штрих‑кода PDF417 всего несколькими строками кода.

## Что покрывает это руководство

* Установка пакета NuGet **Aspose.BarCode**.  
* Настройка X‑dimension (размера модуля) и количества колонок.  
* Включение компактного режима путём усечения символа.  
* Сохранение штрих‑кода в виде PNG‑изображения и проверка результата.  

**Требования**: .NET 6+ SDK, IDE, совместимая с C# (Visual Studio, VS Code, Rider), и подключение к интернету для установки пакета NuGet. Предыдущий опыт работы со штрих‑кодами не требуется.

## Шаг 1: Установите библиотеку Aspose.BarCode

Откройте терминал в папке проекта и выполните:

```bash
dotnet add package Aspose.BarCode
```

Пакет `Aspose.BarCode` предоставляет `BarcodeGenerator`, `EncodeTypes` и перечисление `BarCodeImageFormat`, используемые в примере.

## Шаг 2: Создайте каркас консольного приложения

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Почему каждая строка важна

* **Инициализация генератора** – `EncodeTypes.Pdf417` выбирает символьный набор PDF417. Пример текста демонстрирует поддержку Unicode; PDF417 может кодировать любой 8‑битный набор символов.  
* **X‑dimension** – Управляет физическим размером каждого модуля (самый маленький чёрный или белый квадрат). Значение `2` пикселя даёт чёткое изображение, подходящее для большинства экранов.  
* **Columns** – Регулирует ширину штрих‑кода. Меньшее количество колонок делает символ уже, но увеличивает количество строк.  
* **Compact mode** – Установка `Truncate = true` удаляет лишние строки‑заполнители, создавая более компактный символ.  
* **Save** – Метод `Save` записывает изображение на диск. `BarCodeImageFormat.Png` обеспечивает сжатие без потерь, идеально подходящее для дальнейшей обработки или печати.

## Дополнительные настройки PDF417, которые могут быть полезны

| Настройка | Описание | Типичное значение |
|----------|----------|-------------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Максимальное количество строк; `0` позволяет библиотеке вычислять автоматически. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Уровень коррекции ошибок (0‑8). Более высокие значения увеличивают избыточность. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Количество кодовых слов коррекции ошибок. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Белый отступ вокруг штрих‑кода (пиксели). | `10` |

Экспериментируйте с этими значениями, чтобы соответствовать требованиям конкретных сканеров или визуальным ограничениям.

## Как работает компактный режим – подробный разбор

Компактный режим работает за счёт **усечения** символа после последней строки данных. Библиотека определяет минимальное количество строк, необходимое для хранения вашего полезного нагрузки, и отбрасывает любые пустые строки‑заполнители. Это уменьшает общую высоту, что особенно полезно для мобильных билетов, где экранное пространство ограничено.

> **Полезный совет:** При включении `Truncate` всегда тестируйте штрих‑код на целевом сканере. Некоторые устаревшие сканеры ожидают символ полного размера и могут отклонять усечённые версии. Современные сканеры, однако, без проблем работают с компактным PDF417.

## Динамический расчёт количества колонок

Если вам нужен штрих‑код, который помещается в определённую ширину, вычислите количество колонок исходя из желаемого размера модуля:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Регулировка количества колонок во время выполнения позволяет генерировать штрих‑коды, адаптирующиеся к различным размерам этикеток или элементам интерфейса.

## Ожидаемый результат

Запуск программы создаёт файл с именем **CompactPdf417.png** в папке проекта. Изображение выглядит аналогично иллюстрации ниже:

![Компактный штрих‑код PDF417, отрисованный как PNG‑изображение](https://example.com/placeholder.png){: .center-image alt="Компактный штрих‑код PDF417, отрисованный как PNG‑изображение"}

Штрих‑код содержит строку Unicode `"Åspóse.Barcóde©"` и отрисован в компактном режиме, поэтому занимает меньше строк, чем стандартный символ PDF417.

## Распространённые подводные камни и как их избежать

1. **Unicode‑символы не отображаются** – Убедитесь, что исходная строка закодирована в UTF‑8. Конструктор `BarcodeGenerator` обрабатывает это автоматически, но если вы читаете текст из файла, откройте его с `Encoding.UTF8`.  
2. **Слишком маленькая X‑dimension** – Значения ниже `1` пикселя могут давать размытый вывод на принтерах с высоким разрешением. Используйте `1` px или больше.  
3. **Несовместимость сканера с компактным режимом** – Тестируйте на реальном оборудовании. Если сканер не справляется, установите `Truncate = false` как запасной вариант.  
4. **Проблемы с путём к файлу** – Используйте абсолютный путь или `Path.Combine(Environment.CurrentDirectory, "output.png")`, чтобы избежать ошибок доступа.

## Полный перечень исходного кода



## Что вам стоит изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Создать штрих‑коды PDF417 с Aspose.BarCode для .NET – Компактное кодирование PDF417](/barcode/english/net/compact-pdf417-encoding/)
- [Создать штрих‑код PDF417 в виде PNG в C# – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Как создать микроштрих‑код PDF417 в C# – пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)