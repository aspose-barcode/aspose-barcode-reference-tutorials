---
category: general
date: 2026-12-30
description: Декодировать макро‑PDF417 штрих‑код, используя пример считывателя штрих‑кодов
  на C#, который показывает, как извлечь все поля Macro PDF417 из изображения.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: ru
lastmod: 2026-12-30
og_description: Расшифруйте макро‑PDF417 штрихкод с помощью примера считывателя штрихкодов
  на C#. Следуйте пошаговому руководству, чтобы прочитать все метаданные Macro PDF417
  из изображения.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Декодирование макро‑PDF417 штрихкода с помощью C# – полный пример чтения
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Декодирование макро PDF417 штрихкода с примером считывателя штрихкода на C#
url: /ru/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Декодирование макро PDF417 штрихкода с примером считывателя штрихкодов на C#

Если вам нужно **декодировать макро PDF417 штрихкод** в .NET‑приложении, этот учебник покажет вам полностью готовый пример считывателя штрихкодов на C#. Вы увидите, как настроить считыватель, перебрать обнаруженные символы и получить каждое расширенное свойство Macro PDF417, такое как file ID, segment ID, checksum и timestamp.

Чтение данных macro‑PDF417 часто требуется при сканировании транспортных этикеток, посадочных талонов или любого документа, который разбивает большой объём данных на несколько символов. Это руководство охватывает весь рабочий процесс, чтобы вы могли интегрировать решение в POS‑систему, мобильное приложение сканирования или серверный пакетный процессор.

![Процесс декодирования макро PDF417 штрихкода на C#](placeholder.png "Decode macro PDF417 barcode process in C#")

## Требования

* .NET 6.0 SDK или новее (код также работает с .NET Framework 4.7+)
* IDE для C# (Visual Studio, Rider или VS Code с расширением C#)
* NuGet‑пакет **GroupDocs.Barcode**, который предоставляет `BarCodeReader`, `DecodeType` и группу свойств `Extended.Pdf417`
* Файл изображения, содержащий Macro PDF417 штрихкод (в примере используется `ExtPDF417Meta.png`)

> **Совет:** Если у вас нет образца изображения, сгенерируйте его с помощью бесплатного онлайн‑генератора Macro PDF417 и сохраните в формате PNG.

## Шаг 1: Установить библиотеку штрихкодов

Откройте терминал в папке проекта и выполните:

```bash
dotnet add package GroupDocs.Barcode
```

Пакет добавляет класс `BarCodeReader`, перечисление `DecodeType` и объект `BarCodeResult`, который раскрывает макрополя `Extended.Pdf417`.

## Шаг 2: Создать новый консольный проект

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Это создаст файл `Program.cs`, где вы разместите демонстрационный код.

## Шаг 3: Добавить путь к изображению и инициализировать считыватель

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Почему это работает

* **`DecodeType.MacroPdf417`** указывает библиотеке искать макровариант, который содержит дополнительную метаинформацию помимо обычного полезного нагрузки PDF417.  
* **`result.Extended.Pdf417`** раскрывает дополнительные поля, определённые стандартом ISO/IEC 15438 для макросимволов. Прямой доступ к ним устраняет необходимость ручного парсинга.

## Шаг 4: Скомпилировать и запустить пример

```bash
dotnet run
```

Вы должны увидеть вывод, похожий на следующий (значения зависят от исходного изображения):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

Консоль выводит как человекочитаемую полезную нагрузку (`CodeText`), так и каждое **Macro PDF417 extended property**. Теперь вы можете сохранять эти значения в базе данных, проверять контрольную сумму или собирать разбитые файлы обратно.

## Пример считывателя штрихкодов на C#: обработка нескольких символов

В реальных сценариях одно изображение может содержать несколько символов Macro PDF417 (например, многостраничный документ). Тот же цикл `foreach` уже обрабатывает каждый символ, но вы можете сгруппировать их по `MacroPdf417FileId` для восстановления оригинальных данных.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Объяснение**

* Словарь использует segment ID в качестве ключа, гарантируя правильный порядок.  
* `OrderBy` обеспечивает конкатенацию сегментов в последовательности, определённой спецификацией штрихкода.  
* Этот шаблон является рекомендованным способом воссоздания большого сообщения, разбитого на несколько Macro PDF417 символов.

## Распространённые подводные камни и как их избежать

| Проблема | Почему происходит | Решение |
|----------|-------------------|---------|
| **Нет результатов** | Изображение слишком размыто или `DecodeType` установлен в `Pdf417` вместо `MacroPdf417`. | Убедитесь, что используете `DecodeType.MacroPdf417` и предоставляете изображение высокого разрешения (≥300 dpi). |
| **Расширенные свойства null** | Версия библиотеки предшествует поддержке макросpecific расширений. | Обновите до последней версии пакета GroupDocs.Barcode. |
| **Неправильный порядок сегментов** | Опираться на порядок `ReadBarCodes()` вместо segment ID. | Сортируйте по segment ID (`MacroPdf417SegmentId`), как показано выше. |
| **Несоответствие контрольной суммы** | Повреждённый штрихкод или несоответствующий уровень коррекции ошибок. | Проверьте `MacroPdf417Checksum` против вычисленной контрольной суммы; при несоответствии запросите повторное сканирование. |

## Расширение примера

Вы можете комбинировать макросчитыватель с другими типами декодирования в одном вызове:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Это удобно, когда этикетка сочетает QR‑код для быстрого доступа к URL и блок Macro PDF417 для передачи больших объёмов данных. Также демонстрируется, как **read barcode in C#** можно выполнять для нескольких символогий без создания отдельных считывателей.

## Заключение

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generate barcode C# with Macro PDF417 – full example](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)