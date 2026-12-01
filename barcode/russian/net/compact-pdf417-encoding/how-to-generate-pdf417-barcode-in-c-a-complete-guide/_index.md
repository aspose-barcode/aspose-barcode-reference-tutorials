---
category: general
date: 2026-11-30
description: Узнайте, как генерировать штрих‑код PDF417 в C# и уменьшать его размер.
  Этот пошаговый учебник показывает, как задать размер штрих‑кода и сохранить изображение.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: ru
lastmod: 2026-11-30
og_description: Быстро создавайте штрих‑код PDF417 на C#. Следуйте этому руководству,
  чтобы узнать, как генерировать изображение штрих‑кода, уменьшать его размер и задавать
  размер штрих‑кода для оптимальных результатов.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Создание штрих‑кода PDF417 на C# – полное пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Как сгенерировать штрих‑код PDF417 в C# — полное руководство
url: /ru/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как генерировать штрих‑код PDF417 в C# – полное руководство

Если вам нужно **генерировать штрих‑код PDF417** для мобильного билета, удостоверения личности или этикетки инвентаря, этот учебник покажет вам, как это сделать. Вы увидите, как создать изображение штрих‑кода, уменьшить его размер и задать точные размеры штрих‑кода всего несколькими строками кода C#.

В последующих разделах вы узнаете, как настроить генератор штрих‑кода, отрегулировать размеры модулей, выбрать количество столбцов, включить компактный режим и, наконец, сохранить результат в файл PNG. Внешние инструменты не требуются — только библиотека Aspose.BarCode for .NET (или любой совместимый API) и среда разработки .NET.

---

## Что понадобится

* .NET 6.0 или новее (код работает с .NET Core и .NET Framework)
* Ссылка на NuGet‑пакет **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Базовое знакомство с синтаксисом C# и Visual Studio (или вашей предпочтительной IDE)

Эти предварительные требования гарантируют, что код компилируется без дополнительной настройки.

---

## Генерация штрих‑кода PDF417 с помощью C# (основной шаг)

Первый шаг — создать экземпляр `BarcodeGenerator` и указать тип `EncodeTypes.Pdf417`. Это сообщает библиотеке, какую символьную систему использовать.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Почему это важно*: Создание генератора с `EncodeTypes.Pdf417` автоматически выбирает правильные правила кодирования для PDF417, который является многослойным линейным штрих‑кодом, способным хранить большие объёмы данных.

---

## Как задать размер штрих‑кода — настройка размеров модуля

Визуальный размер штрих‑кода определяется **размером модуля (X)**, который задаёт ширину самого маленького элемента. Вы можете управлять им в пикселях:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Установка `XDimension.Pixels` в **2** дает компактный, но читаемый штрих‑код. Большие значения увеличивают общую ширину, а меньшие делают штрих‑код более плотным. Настройте это значение в соответствии с DPI принтера или разрешением экрана.

---

## Как сгенерировать изображение штрих‑кода — выбор столбцов и формата

PDF417 позволяет указать количество столбцов, что влияет на баланс высоты и ширины штрих‑кода. Меньшее количество столбцов дает более высокий штрих‑код; больше столбцов — более широкий.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

После настройки столбцов вы можете сгенерировать изображение в любом поддерживаемом формате (PNG, JPEG, BMP и т.д.). PNG — без потерь и хорошо подходит для большинства UI‑сценариев.

---

## Как уменьшить размер штрих‑кода — включение компактного режима

Когда требуется меньший размер, включите **компактный режим**, обрезав штрих‑код. Это удаляет лишние отступы и уменьшает конечный размер изображения без ущерба для целостности данных.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Подсказка*: Компактный режим особенно полезен для мобильных приложений, где ограничено пространство экрана.

---

## Сохранение сгенерированного штрих‑кода — финальный шаг

Наконец, запишите штрих‑код в файл. Метод `Save` принимает путь к файлу и перечисление формата изображения.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

При запуске программы файл `CompactPdf417.png` будет содержать чёткий штрих‑код PDF417, соответствующий заданным вами настройкам размера.

---

## Полный, исполняемый пример

Собрав все части вместе, получаем автономную программу, которую можно скопировать, вставить и выполнить:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Ожидаемый результат**: Консоль выводит путь к файлу, а изображение PNG отображает компактный штрих‑код PDF417, кодирующий строку `"Åspóse.Barcóde©"`.

---

## Часто задаваемые вопросы и обработка крайних случаев

| Question | Answer |
|----------|--------|
| *Что если данные содержат больше символов, чем может вместить один символ PDF417?* | PDF417 автоматически разбивает данные на несколько строк. Вы можете увеличить `Columns` или позволить библиотеке обработать переполнение строк. |
| *Можно ли изменить уровень коррекции ошибок?* | Да. Используйте `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Более высокие уровни увеличивают избыточность, но также и размер. |
| *Как сгенерировать штрих‑код с прозрачным фоном?* | Установите `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` перед вызовом `Save`. |
| *Поддерживается ли Unicode?* | Абсолютно. В примере используются символы, такие как `Å` и `©`. Библиотека кодирует их внутренне в UTF‑8. |
| *Что если нужен JPEG вместо PNG?* | Замените `BarCodeImageFormat.Png` на `BarCodeImageFormat.Jpeg`. Настройте качество через `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## Лучшие практики и советы по производительности

* **Повторно используйте генератор**, если нужно создать много штрих‑кодов в цикле — меняйте только свойство `CodeText`, а не создавайте объект заново.
* **Кешируйте значения XDimension** при генерации штрих‑кодов для одного и того же DPI принтера, чтобы избежать повторных вычислений размера.
* **Проверяйте входные данные** перед кодированием; PDF417 бросает исключение для null или пустых строк.
* **Освобождайте объекты**, когда они больше не нужны (например, оберните генератор в блок `using`), чтобы своевременно освободить нативные ресурсы.

---

## Следующие шаги

Теперь, когда вы знаете **как сгенерировать изображение штрих‑кода**, **как уменьшить размер штрих‑кода** и **как задать размер штрих‑кода**, вы можете изучать связанные темы:

* **Встраивание штрих‑кода в PDF** — используйте Aspose.PDF, чтобы разместить PNG непосредственно на странице документа.
* **Сканирование штрих‑кодов PDF417** — интегрируйте `BarcodeReader` из Aspose.BarCode для декодирования только что созданного изображения.
* **Динамическая генерация штрих‑кодов в ASP.NET Core** — возвращайте PNG в качестве HTTP‑ответа для рендеринга «на лету».

Каждое из этих расширений опирается на концепции, изложенные в этом руководстве, и расширяет возможности вашего рабочего процесса со штрих‑кодами.

---

## Заключение

Теперь у вас есть полный, готовый к использованию в продакшене метод **генерации штрих‑кода PDF417** в C#. Настраивая размеры модуля, количество столбцов и компактный режим, вы контролируете **как задать размер штрих‑кода** и **как уменьшить размер штрих‑кода**, а вызов `Save` демонстрирует **как сгенерировать изображение штрих‑кода** в формате PNG. Экспериментируйте с различными настройками, интегрируйте код в свои сервисы и наслаждайтесь надёжной генерацией штрих‑кодов без внешних инструментов.

## Что вам стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как генерировать штрих‑код PDF417 в C# и задать размер штрих‑кода](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Как генерировать штрих‑код PDF417 в C# — пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Как генерировать микро‑штрих‑код PDF417 в C# — пошаговое руководство](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}