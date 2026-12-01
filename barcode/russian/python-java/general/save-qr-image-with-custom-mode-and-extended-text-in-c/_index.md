---
category: general
date: 2026-11-30
description: Сохранить изображение QR в C#, задав режим QR, настроив штрих‑код и создав
  расширенный QR‑код с текстом UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: ru
lastmod: 2026-11-30
og_description: Сохраните изображение QR в C#, задав режим QR, настроив штрихкод и
  добавив текст в UTF‑8 для создания расширенного QR‑кода.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Сохранить QR‑изображение с пользовательским режимом в C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Сохранить QR‑изображение с пользовательским режимом и расширенным текстом в
  C#
url: /ru/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Сохранить изображение QR с пользовательским режимом и расширенным текстом в C#

Если вам нужно **сохранить изображение QR**, контролируя режим кодирования, это руководство покажет, как это сделать. Вы узнаете, как установить режим QR, настроить внешний вид штрихкода и создать расширенный QR‑код, который сочетает несколько наборов символов, включая текст UTF‑8.

Генерация QR‑кода, содержащего разные кодировки, полезна, когда требуется внедрить многоязычные данные в один символ. Пример ниже использует библиотеку Aspose.BarCode для .NET, но концепции применимы к любому API генерации QR, поддерживающему расширенный кодтекст.

## Сохранить изображение QR – пошаговое руководство

Следующие разделы проведут вас через каждый необходимый шаг. Каждый фрагмент кода полностью готов к запуску.

### Предварительные требования

- .NET 6.0 или новее (пример ориентирован на .NET 6)
- NuGet‑пакет Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- IDE или редактор по вашему выбору (Visual Studio, VS Code, Rider и т.д.)

### Полный исходный код

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Что делает программа**

1. **Создает построитель для расширенного текста QR‑кода** – `QrExtCodetextBuilder` позволяет конкатенировать несколько сегментов ECI (Extended Channel Interpretations).
2. **Добавляет ECI** для Windows‑1251, UTF‑8 и UTF‑16BE, показывая точно **как добавить UTF8** текст рядом с другими кодировками.
3. **Добавляет обычный текст** (`"!!!"`), который не требует маркера ECI.
4. **Создаёт `BarcodeGenerator`** с `EncodeTypes.QR` и объединённым кодтекстом.
5. **Устанавливает режим кодирования QR** в `ExtendedCodetext`, отвечая на вопрос **how set QR mode**.
6. **Настраивает штрихкод** – размер пикселя и отображаемый под кодом текст иллюстрируют **how customize QR**.
7. **Сохраняет изображение QR** в файл PNG, реализуя основную задачу **save QR image**.

### Как установить режим QR для расширенного кодтекста

Спецификация QR определяет несколько режимов кодирования (Numeric, Alphanumeric, Byte, Kanji). Когда необходимо смешивать наборы символов, нужно включить режим **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Установка этого свойства сообщает генератору учитывать маркеры ECI, которые вы добавили с помощью `QrExtCodetextBuilder`. Без этого режима библиотека будет рассматривать всю строку как одну последовательность байтов, теряя задуманную многоязычную структуру.

### Как настроить внешний вид QR

Настройка QR‑кода – это больше, чем просто изменение его размера. Вы можете управлять:

| Property                              | Effect |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Ширина отдельного модуля QR (в пикселях) |
| `CodeTextParameters.TwoDDisplayText` | Текст, отображаемый под символом QR |
| `BarCodeColor` (optional)            | Цвет переднего плана штрихов |
| `BackgroundColor` (optional)         | Цвет фона |

Пример из кода:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Эти настройки дают QR‑код, который одновременно сканируем и визуально согласован с вашим UI.

### Создание расширенного QR‑кода с несколькими кодировками

`QrExtCodetextBuilder` абстрагирует низкоуровневый синтаксис ECI. Каждый вызов `AddECICodetext` создаёт сегмент:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – полезен для кириллических скриптов.
- **UTF‑8** – покрывает большинство современных языков, поэтому часто задают вопрос **how to add UTF8**.
- **UTF‑16BE** – требуется для некоторых восточно‑азиатских символов.

Когда вызывается `GetExtendedCodetext()`, построитель возвращает одну строку, содержащую соответствующие маркеры ECI. Генератор QR затем встраивает каждый сегмент точно так, как вы его определили.

### Как добавить UTF‑8 текст в QR‑код

Добавление UTF‑8 занимает одну строку:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Поскольку генератор QR уже находится в режиме **ExtendedCodetext**, сегмент UTF‑8 кодируется с правильным идентификатором ECI (26). Это гарантирует, что сканеры, понимающие ECI, корректно декодируют текст.

### Проверка, что изображение сохранено

После выполнения программы в каталоге выполнения должен появиться файл `QrEncodeModeExtendedCodetext.png`. Открытие файла покажет QR‑символ с тремя отдельными блоками текста, закодированными внутри. Сканирование кода современным QR‑ридером выводит:

```
Aspose
常に先
を行く!!!
```

Если файл отсутствует, проверьте, что приложение имеет права записи в целевую папку.

## Распространённые ошибки и профессиональные советы

- **Не забудьте установить `QrEncodeMode`** – без этого маркеры ECI игнорируются, и QR превращается в обычный поток байтов.
- **Размер пикселя важен** – значение меньше 2 px может сделать символ нечитаемым на дисплеях с низким разрешением.
- **UTF‑8 vs UTF‑16** – выбирайте UTF‑8, если только нет специфической необходимости в UTF‑16, поскольку UTF‑8 создаёт более компактный QR‑символ.
- **Тестирование** – всегда проверяйте сгенерированный QR‑код минимум в двух разных приложениях‑сканерах (например, Android Camera, ZXing), чтобы убедиться, что все сегменты ECI интерпретируются правильно.

## Заключение

Теперь вы знаете, как **сохранить изображение QR**, контролируя режим QR, настраивая визуальные свойства и создавая **расширенный QR‑код**, который сочетает несколько кодировок символов, включая **how to add UTF8** текст. Полный пример демонстрирует каждый шаг от построения расширенного кодтекста до сохранения окончательного PNG‑файла.

Дальше вы можете исследовать:

- Добавление уровней коррекции ошибок (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Встраивание логотипов или изображений внутрь QR‑символа
- Генерацию других 2‑D штрихкодов (DataMatrix, Aztec) с аналогичными техниками расширенного текста

Экспериментируйте с различными ECI, размерами модулей и цветами, чтобы соответствовать брендингу вашего приложения. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}