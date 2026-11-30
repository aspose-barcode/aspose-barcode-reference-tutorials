---
category: general
date: 2026-11-30
description: Узнайте, как создать QR‑штрихкод, сгенерировать изображение QR‑кода и
  включить кодирование ECI в C#. Пошаговое руководство с полным исходным кодом.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: ru
lastmod: 2026-11-30
og_description: Создайте QR‑штрихкод на C# с помощью этого полного руководства. Узнайте,
  как сгенерировать изображение QR‑кода, включить кодирование ECI и экспортировать
  результат.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Создайте QR‑штрихкод в C# — полное руководство по генерации и экспорту изображений
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Как создать QR‑штрихкод и экспортировать его как изображение в C#
url: /ru/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать QR‑штрихкод и экспортировать его как изображение в C#

Если вам нужно **create QR barcode** для маркетинговой кампании, системы учёта или процесса аутентификации, это руководство покажет, как это сделать. Мы пройдём процесс генерации изображения QR‑кода, включения ECI для символов UTF‑8 и экспорта результата в файл PNG — используя класс **BarcodeGenerator** из библиотеки Aspose.BarCode.

Вы завершите руководство готовой к запуску программой на C#, которая создаёт чёткое QR‑изображение, которое можно встроить в веб‑страницу, напечатать на этикетке или отправить по электронной почте. Шаги также охватывают **how to enable ECI**, что часто требуется, когда полезная нагрузка QR содержит не‑ASCII‑текст.

## Требования

Перед началом убедитесь, что у вас есть:

* .NET 6.0 или новее (код также работает с .NET Framework 4.7+)
* Visual Studio 2022 или любой другой IDE для C#
* Пакет **Aspose.BarCode for .NET** NuGet (`Install-Package Aspose.BarCode`)

Дополнительная настройка не требуется; библиотека самостоятельно обрабатывает кодирование QR.

## Шаг 1: Создать генератор QR‑штрихкода — ядро **create qr barcode**

Первая операция — создать экземпляр `BarcodeGenerator` с типом `EncodeTypes.QR` и текстом, который нужно закодировать.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Почему этот шаг?*  
`BarcodeGenerator` — точка входа для всех задач создания штрихкодов. Передавая `EncodeTypes.QR`, вы указываете библиотеке построить матрицу QR, а второй аргумент задаёт полезную нагрузку. Это ключевая часть **create QR barcode**.

## Шаг 2: Установить размер модуля — улучшает читаемость при **generate QR code image**

QR‑код состоит из крошечных квадратов, называемых модулями. Настройка пиксельного размера (`XDimension.Pixels`) определяет, насколько крупным будет каждый модуль в итоговом изображении.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Значение `4` пикселя на модуль даёт изображение 200 × 200 пикселей для типичной короткой нагрузки, что обеспечивает баланс между размером файла и надёжностью сканирования. Можно увеличить значение для больших печатных материалов или уменьшить для компактного отображения на экране.

## Шаг 3: Включить кодирование ECI — ответ на **how to enable eci**

ECI (Extended Channel Interpretation) сообщает сканеру, что данные используют определённый набор символов, например UTF‑8. Это критично, когда в полезной нагрузке есть символы с диакритикой, эмодзи или любые не‑ASCII‑символы.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Почему включать ECI?*  
Без ECI сканер предполагает ISO‑8859‑1, что может испортить многоязычный текст. Установка `QrEncodeMode` в `ECIEncoding` и выбор `UTF8` гарантируют, что закодированные байты соответствуют исходной строке.

## Шаг 4: Сохранить изображение QR‑кода — последний элемент **how to export qr**

После настройки генератора достаточно вызвать `Save`. Метод принимает путь к файлу и перечисление формата изображения.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Формат PNG сохраняет резкие края, что предпочтительно для сканеров. Файл `QrEncodeModeECIEncoding.png` появится в папке вывода проекта (обычно `bin\Debug\net6.0`).

## Полный пример — от **create qr barcode** до готового изображения

Объединив все части, получаем полностью самостоятельную программу:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Ожидаемый результат

Запуск программы создаёт `UnicodeQr.png`. При открытии файла вы видите стандартную матрицу QR, которая при сканировании смартфоном декодируется в:

```
Пример текста с Unicode 🚀
```

Поскольку мы **enabled ECI**, сканер корректно отображает кириллические символы и эмодзи ракеты.

## Как генерировать изображение QR‑кода в разных форматах

Если нужен JPEG, BMP или SVG вместо PNG, просто измените аргумент `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Все форматы сохраняют те же настройки кодирования, поэтому **how to generate QR** остаётся одинаковым для разных типов изображений.

## Как экспортировать QR для веб‑приложений

Веб‑API часто возвращают QR‑изображение в виде массива байтов. Вы можете адаптировать предыдущий код следующим образом:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Этот фрагмент отвечает на вопрос **how to export QR** из серверного эндпоинта без обращения к файловой системе.

## Распространённые ошибки и лучшие практики

| Проблема | Почему происходит | Решение |
|----------|-------------------|---------|
| Сканеры возвращают искажённый текст | ECI не включён, когда полезная нагрузка содержит Unicode | Установите `QrEncodeMode = ECIEncoding` и `QrECIEncoding = UTF8` |
| Изображение становится размытым после масштабирования | Низкое значение `XDimension.Pixels` | Увеличьте размер пикселя (например, `6` или `8`) перед сохранением |
| Путь к файлу вызывает `UnauthorizedAccessException` | Попытка записать за пределы доступного каталога приложения | Используйте относительный путь или папку `%TEMP%` |
| Размер PNG‑файла большой | Большой размер модуля + отсутствие сжатия | Используйте `BarCodeImageFormat.Jpeg` для сжатия с потерями, либо уменьшите `XDimension` |

### Совет профессионала

Когда вы **create QR barcode** для печати на физическом носителе, генерируйте векторный формат (`Svg`) и позволяйте принтеру выполнять растеризацию. Векторные изображения масштабируются без потери резкости, гарантируя, что QR‑код останется сканируемым любого размера.

## Следующие шаги

* **Generate QR code image** с пользовательскими цветами (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Добавьте логотип в центр QR с помощью `generator.Parameters.Barcode.QR.QrLogo`.
* Исследуйте другие типы штрихкодов (DataMatrix, PDF417), используя тот же класс `BarcodeGenerator`.

Освоив **create QR barcode**, **generate QR code image**, **how to enable ECI** и **how to export QR**, вы сможете внедрять надёжные многоязычные QR‑коды в любые .NET‑приложения.

---


## Что изучать дальше?


Следующие руководства охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогающими вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}