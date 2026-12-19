---
category: general
date: 2026-12-19
description: Узнайте, как задать высоту штрих‑кода с помощью генератора штрих‑кодов
  C# и создавать изображения штрих‑кода Planet. Полное пошаговое руководство с полным
  кодом.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: ru
lastmod: 2026-12-19
og_description: Генератор штрихкодов C# позволяет создавать изображения штрихкода
  Planet и управлять высотой полос. Следуйте этому руководству, чтобы установить точные
  высоты и сохранить файлы PNG.
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: Генератор штрихкодов C# – создание штрихкодов Planet и RM4SCC
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: Как использовать генератор штрихкодов C# для штрихкодов Planet и RM4SCC
url: /ru/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как использовать генератор штрих‑кодов C# для штрих‑кодов Planet и RM4SCC

Если вам нужен **barcode generator C#**, позволяющий генерировать изображения штрих‑кода Planet и управлять точной высотой полос, этот учебник покажет вам, как это сделать. Вы увидите как автоматическое масштабирование, так и техники фиксированной высоты, а также обоснование каждого параметра.

Генератор штрих‑кодов C# полезен для почтовых приложений, систем учёта и любых сценариев, где необходимо внедрять машинно‑читаемые данные в документ. К концу этого руководства вы сможете:

* Программно генерировать штрих‑коды Planet и RM4SCC.  
* Выбирать между автоматическим расчётом высоты и пользовательской высотой 100 px.  
* Сохранять результаты в виде PNG‑файлов, готовых к печати или использованию в вебе.

Внешняя документация не требуется — всё необходимое включено в приведённые ниже фрагменты кода.

## Требования

* .NET 6.0 или новее (пример также работает с .NET Framework 4.7+).  
* Visual Studio 2022 или любой предпочитаемый вами IDE для C#.  
* Пакет NuGet **Aspose.BarCode for .NET** (самая широко используемая библиотека barcode generator C#).  

```bash
dotnet add package Aspose.BarCode
```

> **Подсказка:** Используйте последнюю стабильную версию Aspose.BarCode, чтобы получить выгоду от исправлений ошибок и новых символогий штрих‑кодов.

## Шаг 1: Настройка проекта и импорт пространств имён

Создайте новое консольное приложение и добавьте необходимые директивы `using`. Этот шаг устанавливает окружение для **barcode generator C#**.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

Пространство имён `Aspose.BarCode.Generation` содержит класс `BarcodeGenerator`, ядро API **barcode generator C#**.

## Шаг 2: Генерация штрих‑кода Planet с автоматической высотой

Если высота не указана, библиотека рассчитывает оптимальный размер на основе X‑dimension. Это самый быстрый способ **generate planet barcode** изображений.

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**Почему это работает:** Свойство `BarHeight` остаётся со значением по умолчанию (`-1`), что указывает движку вычислить высоту, наилучшим образом подходящую для выбранной символогии и X‑dimension.

## Шаг 3: Генерация штрих‑кода RM4SCC с автоматической высотой

RM4SCC — это финский почтовый штрих‑код. Применяется тот же подход с автоматической высотой.

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

Теперь у вас есть два PNG‑файла, в которых библиотека выбрала оптимальную высоту полос для каждой символогии.

## Шаг 4: Как задать высоту штрих‑кода — фиксированные 100 px для Planet

Если вам нужен точный визуальный макет, вам необходимо решить **how to set barcode height**. Свойство `BarHeight.Pixels` позволяет зафиксировать высоту.

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

Установка `BarHeight.Pixels` переопределяет автоматический расчёт, гарантируя, что отрисованные полосы будут ровно 100 px в высоту независимо от X‑dimension.

## Шаг 5: Как задать высоту штрих‑кода — фиксированные 100 px для RM4SCC

То же свойство работает для RM4SCC. Это демонстрирует, что **how to set barcode height** согласовано между символогиями.

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### Ожидаемый результат

| Имя файла | Описание |
|-----------|----------|
| `PlanetAutoHeight.png` | Штрих‑код Planet с автоматически рассчитанной высотой. |
| `RM4SCCAutoHeight.png` | Штрих‑код RM4SCC с автоматической высотой. |
| `PlanetHeight100.png` | Штрих‑код Planet с принудительно установленной высотой полос 100 px. |
| `RM4SCCHeight100.png` | Штрих‑код RM4SCC с принудительно установленной высотой полос 100 px. |

Откройте любой из PNG‑файлов в просмотрщике изображений; вы увидите, что изображения с фиксированной высотой имеют более высокие полосы, тогда как автоматические версии сохраняют пропорции по умолчанию.

## Шаг 6: Распространённые варианты и граничные случаи

### Изменение DPI для печати высокого разрешения

Если ваш конечный результат — готовый к печати PDF, увеличьте разрешение изображения перед сохранением:

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### Использование других форматов изображений

Перечисление `BarCodeImageFormat` поддерживает `Jpeg`, `Bmp`, `Gif` и `Tiff`. Выберите формат, соответствующий вашему последующему рабочему процессу.

### Обработка некорректного ввода

Генератор бросает `ArgumentException`, если строка данных не соответствует требованиям символогии. Оберните вызовы в `try / catch`, чтобы предоставить корректные сообщения об ошибках.

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## Шаг 7: Советы для надёжной реализации barcode generator C# 

* **Последовательная X‑dimension:** Держите значение `XDimension.Pixels` одинаковым для всех штрих‑кодов в одном документе, чтобы избежать визуального дрожания.  
* **Настройка цвета:** Используйте `ForegroundColor` и `BackgroundColor`, если нужны полосы не чёрного цвета.  
* **Пакетная генерация:** Пройдитесь по коллекции строк данных, чтобы создать пакет PNG‑файлов — идеально для почтовых этикеток.  

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## Заключение

Теперь у вас есть полный пример **barcode generator C#**, демонстрирующий как **generate planet barcode** изображения, так и **how to set barcode height** для точного контроля макета. Регулируя `BarHeight.Pixels`, вы можете переключаться между автоматическим масштабированием и фиксированной высотой 100 px для любой поддерживаемой символогии.

Далее изучите другие возможности Aspose.BarCode, такие как:

* Добавление читаемого человеком текста под штрих‑кодом.  
* Прямой экспорт в PDF для печатных транспортных этикеток.  
* Использование перечисления `EncodeTypes` для генерации QR‑кодов, Code‑128, DataMatrix и других.

Экспериментируйте с различными X‑dimension, цветами и форматами вывода, чтобы адаптировать **barcode generator C#** к точным требованиям вашего проекта. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, опираясь на техники, продемонстрированные в этом руководстве. Каждый ресурс включает полные рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как задать ширину и сгенерировать штрих‑код Planet в C#](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [Пример генератора штрих‑кодов в C# — задать ширину и высоту](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [Как сохранять изображения штрих‑кодов с Barcode Generator C# — пошаговое руководство](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}