---
category: general
date: 2026-11-30
description: Узнайте, как создавать почтовый штрих‑код в C# с помощью BarcodeGenerator,
  устанавливать высоту полосы и эффективно сохранять изображения штрих‑кода.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create postal barcode
- set bar height
- how to generate barcode
- how to save barcode
- c# barcode generator
language: ru
lastmod: 2026-11-30
og_description: Быстро создавайте почтовый штрих‑код на C#. В этом руководстве показано,
  как генерировать штрих‑код, задавать высоту полосы и сохранять файлы штрих‑кода
  с помощью генератора штрих‑кодов на C#.
og_image_alt: Screenshot of a postal barcode created with C# barcode generator
og_title: Создайте почтовый штрих‑код на C# – пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create postal barcode in C# using the BarcodeGenerator,
    set bar height, and save barcode images efficiently.
  headline: How to create postal barcode in C# with a barcode generator
  type: TechArticle
tags:
- barcode
- C#
- imaging
title: Как создать почтовый штрих‑код в C# с помощью генератора штрих‑кодов
url: /ru/python-java/general/how-to-create-postal-barcode-in-c-with-a-barcode-generator/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать почтовый штрих‑код в C# с помощью генератора штрих‑кодов

Если вам нужно **создать почтовый штрих‑код** для почтовой системы, это руководство покажет полный рабочий процесс. Вы увидите, как сгенерировать штрих‑код, задать высоту штрихов и сохранить полученные PNG‑файлы с помощью генератора штрих‑кодов на C#.

Создание почтового штрих‑кода не требует сложного стороннего сервиса. К концу этого урока у вас будет два изображения штрих‑кода — одно с высотой короткого штриха 10 пикселей, другое с 30 пикселями — готовые к печати на конвертах. Единственные предпосылки — среда разработки .NET и библиотека `BarcodeGenerator`.

## Требования

Перед началом убедитесь, что у вас есть:

* .NET 6.0 SDK или более поздняя версия  
* IDE для C#, например Visual Studio 2022 (любой редактор, поддерживающий .NET, подойдет)  
* Пакет NuGet `BarcodeGenerator` (например, `Aspose.Barcode` или аналогичный)  

Установить пакет можно следующей командой:

```bash
dotnet add package Aspose.Barcode
```

> **Pro tip:** Держите версию пакета актуальной; в последнем релизе добавлена поддержка новых почтовых стандартов.

## Шаг 1: Инициализировать генератор штрих‑кодов и выбрать формат Planet

Первый шаг — создать экземпляр `BarcodeGenerator`, который будет кодировать данные с использованием почтовой символьной системы **Planet**. Planet — распространённый формат для штрих‑кодов US ZIP‑plus‑4.

```csharp
using Aspose.BarCode.Generation;

// Create a Planet barcode generator with the data to encode
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(EncodeTypes.Planet, "123456");
```

Перечисление `EncodeTypes.Planet` указывает библиотеке применять правильные правила кодирования для почтовых штрих‑кодов. Строка `"123456"` представляет почтовый индекс, который вы хотите закодировать.

## Шаг 2: Задать высоту штрихов и другие общие размеры

Почтовый штрих‑код состоит из высоких и коротких штрихов. Регулирование высоты короткого штриха позволяет соответствовать конкретным требованиям печати. На этом этапе также настраивается ширина модуля и общая высота штрих‑кода.

```csharp
// Set the width of a single module (the smallest bar unit)
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;

// Set the overall height of the barcode (tall bars)
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Set the short‑bar height for the postal barcode
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10;
```

* `XDimension.Pixels` контролирует ширину каждой вертикальной линии.  
* `BarHeight.Pixels` задаёт высоту высоких штрихов.  
* `PostalShortBarHeight.Pixels` определяет, насколько короткими будут короткие штрихи.  

Эти настройки соответствуют требованию **set bar height** для большинства почтового оборудования.

## Шаг 3: Как сохранить штрих‑код — первое изображение с высотой короткого штриха 10 пикселей

Теперь можно сгенерировать файл изображения. Метод `Save` записывает штрих‑код в файловую систему в указанном формате.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                      BarCodeImageFormat.Png);
```

Файл `PostalPlanetShortBarHeight10Pixels.png` содержит почтовый штрих‑код, где короткие штрихи имеют высоту 10 пикселей. Откройте PNG в любом просмотрщике изображений, чтобы проверить размеры.

## Шаг 4: Изменить высоту короткого штриха для другой печатной задачи

Если вашему принтеру требуется более высокий визуальный контраст, увеличьте высоту короткого штриха. Изменение свойства после первого сохранения **не** влияет на уже сохранённое изображение.

```csharp
// Update the short‑bar height to 30 pixels
barcodeGenerator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;
```

## Шаг 5: Как сохранить штрих‑код — второе изображение с высотой короткого штриха 30 пикселей

Сохраните штрих‑код ещё раз, чтобы создать второе изображение, отражающее новую высоту короткого штриха.

```csharp
barcodeGenerator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                      BarCodeImageFormat.Png);
```

Теперь у вас есть два PNG‑файла, каждый демонстрирует различную конфигурацию высоты короткого штриха. Оба изображения готовы к использованию в почтовых этикетках или массовой печати.

![Почтовый штрих‑код, созданный генератором штрих‑кодов на C#](postal-barcode-example.png "Создание почтового штрих‑кода в C# – пример вывода")

*Скриншот выше показывает штрих‑код, сгенерированный на Шаге 3.*

## Почему каждое из настроек важно

* **Ширина модуля (`XDimension`)** — определяет общую ширину штрих‑кода. Слишком узкие модули могут плохо сканироваться; слишком широкие увеличивают размер этикетки.  
* **Высота высоких штрихов (`BarHeight`)** — контролирует максимальную высоту. Большинство почтовых стандартов требуют минимум 0,5 дюйма для высоких штрихов.  
* **Высота коротких штрихов (`PostalShortBarHeight`)** — контраст между высокими и короткими штрихами критичен для оптических сканеров. Регулируйте это значение в соответствии с DPI вашего принтера.  

Понимание этих параметров помогает соответствовать требованиям USPS или других почтовых органов без дополнительной пост‑обработки.

## Пограничные случаи и распространённые варианты

| Ситуация | Корректировка |
|-----------|------------|
| **Другая почтовая символьная система** (например, **POSTNET**) | Замените `EncodeTypes.Planet` на `EncodeTypes.Postnet`. |
| **Вывод с более высоким разрешением** | Увеличьте `XDimension.Pixels` и `BarHeight.Pixels` пропорционально. |
| **Сохранение в SVG для векторного масштабирования** | Используйте `BarCodeImageFormat.Svg` в вызове `Save`. |
| **Генерация нескольких штрих‑кодов в цикле** | Переиспользуйте один экземпляр `BarcodeGenerator` и меняйте только свойство `CodeText` перед каждым `Save`. |

Эти варианты показывают, как один **c# barcode generator** может обслуживать множество почтовых рабочих процессов.

## Полный, готовый к запуску пример

Скопируйте следующую программу в новый консольный проект, чтобы увидеть весь процесс в действии.

```csharp
using System;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize generator for Planet format
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.Planet, "123456");

        // 2️⃣ Configure dimensions
        generator.Parameters.Barcode.XDimension.Pixels = 4;          // Module width
        generator.Parameters.Barcode.BarHeight.Pixels = 50;        // Tall bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 10; // Short bar = 10px

        // 3️⃣ Save first image (short‑bar height 10 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight10Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 10 px.");

        // 4️⃣ Change short‑bar height
        generator.Parameters.Barcode.Postal.PostalShortBarHeight.Pixels = 30;

        // 5️⃣ Save second image (short‑bar height 30 px)
        generator.Save(@"C:\Barcodes\PostalPlanetShortBarHeight30Pixels.png",
                       BarCodeImageFormat.Png);
        Console.WriteLine("Saved barcode with short‑bar height 30 px.");
    }
}
```

Запуск этой программы создаст два PNG‑файла, показанные выше. Дополнительная конфигурация не требуется.

## Заключение

Теперь вы знаете, как **создать почтовый штрих‑код** в C# с помощью генератора штрих‑кодов, **задать высоту штрихов** и **сохранить изображения штрих‑кода** в формате PNG. Пример охватывает основные параметры, демонстрирует две разные высоты короткого штриха и показывает, как адаптировать код под другие почтовые стандарты или форматы вывода.

Дальнейшие шаги, которые вы можете изучить:

* Интеграция сгенерированных штрих‑кодов в автоматизированный почтовый процесс  
* Использование `BarCodeImageFormat.Svg` для масштабируемой векторной графики  
* Добавление обработки ошибок для недействительных почтовых индексов  

Экспериментируйте с настройками, чтобы соответствовать DPI вашего принтера и требованиям почтовой службы. Приятного кодинга!

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [How to create postal barcode images in C# using Aspose.BarCode](/barcode/english/python-java/general/how-to-create-postal-barcode-images-in-c-using-aspose-barcod/)
- [How to create postal barcode in C# with custom size and PNG output](/barcode/english/python-java/general/how-to-create-postal-barcode-in-c-with-custom-size-and-png-o/)
- [Create Postal Barcode Images – Change Barcode Height Easily](/barcode/english/python-java/general/create-postal-barcode-images-change-barcode-height-easily/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}