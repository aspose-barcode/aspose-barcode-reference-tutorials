---
category: general
date: 2026-12-03
description: Считывание штрихкода с изображения C# с использованием Aspose.BarCode.
  Следуйте этому пошаговому руководству, чтобы декодировать штрихкоды Macro PDF417
  в .NET.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: ru
lastmod: 2026-12-03
og_description: Считайте штрих‑код с изображения на C# с помощью Aspose.BarCode. Это
  руководство проведёт вас через декодирование штрих‑кодов Macro PDF417, предоставит
  полный код и лучшие практики.
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: Чтение штрихкода с изображения C# – полный учебник по Aspose.BarCode
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: Как считать штрих‑код из изображения в C# с помощью Aspose.BarCode
url: /ru/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как считать штрих‑код с изображения C# с помощью Aspose.BarCode

Если вам нужно **считать штрих‑код с изображения C#**, этот учебник покажет готовое решение, которое можно сразу запустить. Вы узнаете, как загрузить PNG‑файл, вызвать `BarCodeReader` из Aspose.BarCode и извлечь метаданные Macro PDF417, на которые опираются многие системы доставки и учёта запасов.

Считывание штрих‑кодов с изображений — распространённая задача в логистике, розничной торговле и управлении документами. К концу этого руководства у вас будет консольное приложение, которое выводит тип кода, декодированный текст и Macro File ID для каждого найденного символа Macro PDF417 на изображении.

## Что охватывает этот учебник

* Точный NuGet‑пакет, необходимый для декодирования штрих‑кодов.  
* Как настроить `BarCodeReader` для обнаружения **Macro PDF417**.  
* Пошаговый код с встроенными комментариями, объясняющими *почему* каждая строка нужна.  
* Советы по обработке нескольких штрих‑кодов на одном изображении и по устранению распространённых проблем.  

**Предварительные требования**

* .NET 6.0 SDK или более новая версия, установленная на компьютере.  
* Базовое знакомство с консольными проектами C#.  
* Доступ к файлу изображения, содержащему штрих‑код (например, `ExtPDF417Meta.png`).  

Если у вас уже есть всё перечисленное, можно сразу приступать к написанию кода.

## Шаг 1: Установить пакет Aspose.BarCode

Откройте терминал в папке проекта и выполните:

```bash
dotnet add package Aspose.BarCode
```

Пакет поставляет класс `BarCodeReader` и перечисление `DecodeType`, которые будут использованы дальше в учебнике. Установив его один раз, вы сделаете библиотеку доступной для всего решения.

## Шаг 2: Создать новое консольное приложение

Создайте чистый консольный проект, чтобы пример оставался изолированным:

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

Эта команда генерирует `Program.cs` и файл проекта, которые по умолчанию нацелены на .NET 6.0.

## Шаг 3: Добавить код для чтения штрих‑кода

Замените содержимое `Program.cs` следующим полным примером. Каждый регион аннотирован для пояснения его назначения.

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### Почему важна каждая часть

* **`DecodeType.MacroPdf417`** – без этого флага считыватель будет рассматривать штрих‑код как обычный PDF417 и игнорировать макрополя.  
* **`result.Extended.Pdf417`** – объект `Extended` раскрывает расширения, специфичные для формата; для Macro PDF417 он предоставляет идентификатор файла, связывающий несколько сегментов.  
* **оператор `using`** – гарантирует своевременное освобождение нативных ресурсов (дескрипторы файлов, буферы изображений), что предотвращает утечки памяти в длительно работающих службах.

## Шаг 4: Скомпилировать и запустить приложение

Соберите проект:

```bash
dotnet build
```

Запустите его:

```bash
dotnet run
```

Если изображение содержит корректный символ Macro PDF417, вы увидите вывод, похожий на:

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

Если штрих‑код не обнаружен, проверьте правильность пути к изображению и достаточную чёткость штрих‑кода для оптического распознавания. Повышение контрастности изображения или преобразование его в градации серого часто улучшает результаты обнаружения.

## Шаг 5: Обрабатывать несколько штрих‑кодов на одном изображении (по желанию)

Некоторые транспортные этикетки содержат несколько символов Macro PDF417 рядом друг с другом. Цикл `foreach` уже обрабатывает каждый результат, но вы можете собрать их в список для последующей агрегации:

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

Такой подход позволяет рассматривать изображение как контейнер связанных данных — типичный сценарий в системах пакетного сканирования.

## Профессиональные советы и распространённые подводные камни

* **Качество изображения имеет значение** – Aspose.BarCode работает лучше всего при минимум 300 dpi. Используйте графический редактор, чтобы увеличить низкоразрешённые сканы перед передачей их считывателю.  
* **Указывайте правильный `DecodeType`** – если вы переключаетесь на обычный PDF417, замените `DecodeType.MacroPdf417` на `DecodeType.Pdf417`. Библиотека тогда будет игнорировать макрополя.  
* **Потокобезопасность** – экземпляры `BarCodeReader` не являются потокобезопасными. Создавайте отдельный считыватель для каждого потока при параллельной обработке изображений.  
* **Лицензирование** – режим бесплатной оценки добавляет небольшую водяную метку к результату декодирования. Примените действующую лицензию Aspose, чтобы убрать её в продакшене.  

## Заключение

Теперь вы знаете, как **считать штрих‑код с изображения C#** с помощью Aspose.BarCode, настроить считыватель для Macro PDF417 и извлечь как человекочитаемый текст, так и макрометаданные. Полный, готовый к запуску код демонстрирует лучшие практики, такие как освобождение ресурсов, подробное логирование и опциональная обработка нескольких штрих‑кодов.

Далее изучайте связанные темы, например **C# декодирование штрих‑кодов** для QR‑кодов, DataMatrix или Code128, изменяя значение перечисления `DecodeType`. Вы также можете интегрировать эту логику в API ASP.NET Core, чтобы предоставлять сканирование штрих‑кодов «на лету» для мобильных приложений или веб‑порталов. Приятного кодинга!

## Что изучать дальше?


В следующих учебниках рассматриваются тесно связанные темы, которые расширяют техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью рабочие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [How to decode PDF417 barcodes in C# and read barcode image C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Generate PDF417 barcode image with Aspose.BarCode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}