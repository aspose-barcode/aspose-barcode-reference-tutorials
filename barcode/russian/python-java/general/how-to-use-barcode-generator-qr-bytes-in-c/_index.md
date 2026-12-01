---
category: general
date: 2026-11-30
description: Учебник по генератору QR‑штрихкодов с байтами показывает, как кодировать
  необработанные байтовые данные и настраивать размер QR‑кода с помощью Aspose.BarCode
  в C#. Учитесь пошагово.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: ru
lastmod: 2026-11-30
og_description: Учебник по генератору QR‑кодов объясняет кодирование необработанных
  байтов и настройку размера QR‑кода с помощью Aspose.BarCode. Следуйте полному примеру
  на C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Генератор штрихкодов QR в виде байтов на C# – полное руководство
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Как использовать QR‑байты генератора штрихкодов в C#
url: /ru/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как использовать генератор штрихкодов QR байты в C#

Если вам нужно работать с необработанными байтовыми данными в QR‑штрихкоде, подход **barcode generator QR bytes** позволяет закодировать именно те данные, которые вы предоставляете. Этот учебник проведёт вас через процесс создания QR‑кода из массива байтов и **настройки размера QR‑кода** в C#.

Вы узнаете, как подготовить полезную нагрузку байтов, настроить генератор, изменить размеры модулей и сохранить результат в виде изображения. Руководство предполагает, что у вас установлен Aspose.BarCode for .NET и есть базовое понимание синтаксиса C#.

## Что понадобится

- .NET 6.0 или новее (код также работает с .NET Framework 4.6+)
- Aspose.BarCode for .NET (NuGet‑пакет `Aspose.BarCode`)
- Любая IDE, поддерживающая C# (Visual Studio, Rider, VS Code и т.д.)

Наличие этих предварительных условий гарантирует, что пример скомпилируется без дополнительной конфигурации.

## Как использовать генератор штрихкодов QR байты в C#

Ниже представлена полная, готовая к запуску программа, демонстрирующая рабочий процесс **barcode generator QR bytes** и показывающая, как **настроить размер QR‑кода**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Пояснение каждого шага

1. **Определить необработанные байты** – Массив `rawBytes` содержит точные байтовые значения, которые вы хотите закодировать в QR‑коде. Использование режима *bytes* гарантирует, что никакое преобразование кодировки не изменит данные.

2. **Преобразовать в строку** – Aspose.BarCode ожидает входной параметр типа `string`. Цикл `StringBuilder` преобразует каждый байт в `char` и формирует строку без изменения базовых значений.

3. **Создать экземпляр `BarcodeGenerator`** – Конструктор получает `EncodeTypes.QR`, указывая, что нужен QR‑штрихкод, и строку `dataToEncode`.

4. **Настроить размер QR‑кода** – Свойство `XDimension.Pixels` определяет, сколько пикселей занимает каждый модуль QR. Увеличивая это значение, вы делаете QR‑код больше и легче читаемым на экранах с низким разрешением. По умолчанию — 2 пикселя; установка в 4 пикселя удваивает общий размер.

5. **Установить режим кодирования Bytes** – `QrEncodeMode.Bytes` сообщает генератору рассматривать ввод как необработанные байты, а не как текст или числовые данные.

6. **Добавить подпись** – `TwoDDisplayText` размещает читаемую человеком подпись под QR‑символом, что может быть полезно для отладки или пользовательского интерфейса.

7. **Сохранить как PNG** – Метод `Save` записывает QR‑код в файл. Вы можете изменить формат на `Jpeg`, `Bmp` или `Svg`, используя другое значение `BarCodeImageFormat`.

#### Ожидаемый результат

Запуск программы создаёт файл **QrEncodeModeBytes.png** в папке вывода проекта. На изображении находится QR‑код, который при сканировании выдаёт исходную последовательность байтов. Подпись «Bytes mode» отображается под символом.

![пример генератора штрихкода QR байты](images/qr-example.png){: .align-center alt="пример генератора штрихкода QR байты"}

## Настройка размера QR‑кода с помощью XDimension

Размер QR‑кода определяется двумя факторами:

| Фактор                         | Как изменить                                   |
|--------------------------------|-----------------------------------------------|
| **Размер пикселя модуля**      | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Общие размеры изображения**  | Используйте `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (по желанию) |

Увеличение `Pixels` с значения по умолчанию **2** до **4** (как показано в примере) удваивает ширину и высоту матрицы QR. Если нужен QR‑код, который точно впишется в определённую область печати, экспериментируйте со значениями от **2** до **10**. Большие значения улучшают читаемость на экранах, но увеличивают размер файла.

**Совет:** При встраивании QR‑кода в PDF или печати на этикетке задайте `Pixels`, соответствующее целевому DPI. Для печати с 300 DPI обычно подходит размер пикселя **6** или **8**, что даёт чёткие результаты.

## Обработка граничных случаев и часто задаваемые вопросы

- **Что делать, если массив байтов пустой?**  
  Генератор создаст QR‑код, кодирующий пустую строку. Сканеры вернут отсутствие данных, что является корректным результатом. Рекомендуется проверять входные данные перед созданием штрихкода.

- **Можно ли комбинировать байты с текстом?**  
  QR‑коды поддерживают смешанные режимы, но при установке `QrEncodeMode.Bytes` библиотека рассматривает всю полезную нагрузку как необработанные байты. Чтобы смешивать, оставьте режим `Auto` и позвольте библиотеке решить, как кодировать.

- **Как изменить уровень коррекции ошибок?**  
  Используйте `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (или `Medium`, `Quartile`, `Low`). Более высокий уровень повышает устойчивость к повреждениям, но уменьшает ёмкость данных.

- **Обязательно ли использовать формат PNG?**  
  Нет. Замените `BarCodeImageFormat.Png` на `Jpeg`, `Bmp` или `Svg` в зависимости от ваших downstream‑требований.

## Полный листинг исходного кода

Для удобства ниже представлен весь код программы в одном блоке. Скопируйте его в новый консольный проект, добавьте пакет NuGet Aspose.BarCode и запустите.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Заключение

Теперь у вас есть полное решение **barcode generator QR bytes**, которое кодирует необработанные байтовые данные и позволяет **настраивать размер QR‑кода** через свойство `XDimension.Pixels`. Регулируя размер пикселя и, при необходимости, уровень коррекции ошибок, вы сможете генерировать QR‑коды, отвечающие как визуальным, так и техническим требованиям.

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}