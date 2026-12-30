---
category: general
date: 2026-12-30
description: Узнайте, как создать штрих‑код с контрольной суммой в C#, генерируя Macro
  PDF417 штрих‑код, который включает метаданные уровня файла и контрольную сумму CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: ru
lastmod: 2026-12-30
og_description: Создайте штрих‑код с контрольной суммой на C# с использованием Aspose.BarCode.
  Этот учебник показывает, как настроить штрих‑код Macro PDF417, установить метаданные
  и добавить контрольную сумму CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Создайте штрих‑код с контрольной суммой в C# – пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Как создать штрих‑код с контрольной суммой с помощью Aspose.BarCode для C#
url: /ru/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Как создать штрих‑код с контрольной суммой с помощью Aspose.BarCode для C#

Если вам нужно **создать штрих‑код с контрольной суммой** в приложении .NET, это руководство проведёт вас через весь процесс. Вы сгенерируете штрих‑код Macro PDF417, добавите метаданные уровня файла и внедрите контрольную сумму CCITT‑16 — всё с помощью Aspose.BarCode для C#.

Создание штрих‑кода, содержащего контрольную сумму, гарантирует целостность данных при сканировании кода downstream‑системами. В этом учебнике рассматривается всё: от настройки проекта до финального PNG‑изображения, так что вы можете сразу скопировать код в свой проект.

## Что вы узнаете

* Как установить и подключить библиотеку Aspose.BarCode.  
* Как настроить **штрих‑код Macro PDF417** с пользовательским текстом.  
* Как задать внешний вид штрих‑кода, например ширину модуля и количество колонок.  
* Как добавить метаданные уровня файла (ID файла, ID сегмента, имя файла и т.д.).  
* Как внедрить **контрольную сумму штрих‑кода** с помощью алгоритма CCITT‑16.  
* Как сохранить штрих‑код в виде PNG‑изображения.

## Требования

* .NET 6.0 или новее (код также работает с .NET Framework 4.6+).  
* Visual Studio 2022 (или любая IDE, поддерживающая C#).  
* Действующая лицензия NuGet для **Aspose.BarCode** или бесплатный оценочный ключ.  
* Базовые знания синтаксиса C#.

## Шаг 1: Установить Aspose.BarCode через NuGet

Откройте консоль диспетчера пакетов и выполните:

```powershell
Install-Package Aspose.BarCode
```

Пакет добавляет пространство имён `Aspose.BarCode.Generation`, в котором находится класс `BarcodeGenerator`, используемый в этом руководстве.

## Шаг 2: Создать генератор штрих‑кода для Macro PDF417

Первый блок кода создаёт экземпляр `BarcodeGenerator`, который генерирует **штрих‑код Macro PDF417**. Перечисление `EncodeTypes.MacroPdf417` указывает библиотеке, какую символьную схему использовать, а второй аргумент задаёт человекочитаемый текст.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Почему это важно:** Инициализация генератора внутри инструкции `using` гарантирует автоматическое освобождение неуправляемых ресурсов (например, буферов изображений).

## Шаг 3: Задать базовый внешний вид штрих‑кода

Настройка ширины модуля (`XDimension`) и количества колонок определяет общий размер и плотность штрих‑кода. Эти параметры необходимы, когда штрих‑код должен помещаться в определённый размер этикетки.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Почему это важно:** Меньшее значение `XDimension` делает штрих‑код более компактным, а увеличение количества колонок требует больше горизонтального пространства. Выбирайте значения, соответствующие вашему печатному оборудованию.

## Шаг 4: Определить метаданные уровня файла для Macro PDF417

Macro PDF417 позволяет разбить большой набор данных на несколько символов штрих‑кода. Поля метаданных (FileId, SegmentId и т.д.) позволяют сканеру восстановить исходный файл.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Почему это важно:** Без корректных метаданных сканер не сможет определить порядок сегментированных символов, что приведёт к потере данных.

## Шаг 5: Добавить контрольную сумму и дополнительную макро‑информацию

Контрольная сумма проверяет целостность закодированных данных. Для Macro PDF417 алгоритм по умолчанию — CCITT‑16, который можно задать явно через свойство `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Почему это важно:** Контрольная сумма (`MacroPdf417Checksum`) позволяет сканеру обнаруживать ошибки передачи. Другие поля (размер файла, метка времени, отправитель и т.д.) являются необязательными, но часто требуются в системах логистики или управления документами.

## Шаг 6: Сохранить штрих‑код как PNG‑изображение

Наконец, экспортируйте сгенерированный штрих‑код в файл PNG. Формат можно изменить на JPEG, BMP или TIFF, заменив `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Ожидаемый вывод


## Что вам следует изучить дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to create macro PDF417 barcode in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to Create PDF417 Barcode with Aspose – Complete Step‑by‑Step Guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)