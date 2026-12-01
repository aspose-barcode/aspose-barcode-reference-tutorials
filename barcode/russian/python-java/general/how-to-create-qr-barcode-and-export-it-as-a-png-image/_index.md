---
category: general
date: 2026-11-30
description: Создайте QR‑штрихкод в C# и сохраните его в виде PNG‑изображения. Узнайте,
  как генерировать QR, генерировать микро‑QR и создавать QR‑изображение с помощью
  Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: ru
lastmod: 2026-11-30
og_description: Создайте QR‑штрихкод на C# и сохраните его как PNG‑изображение. Следуйте
  этому пошаговому руководству, чтобы узнать, как генерировать QR, генерировать микр‑QR
  и создавать QR‑изображение.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Как создать QR‑код и экспортировать его в виде PNG‑изображения
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Как создать QR‑код и экспортировать его в виде PNG‑изображения
url: /ru/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать QR‑штрихкод и экспортировать его в виде PNG‑изображения

Если вам нужно **создать QR‑штрихкод** в приложении .NET, это руководство покажет, **как генерировать QR**‑коды, настроить версию **Micro QR**, а также **создать QR‑изображения**, которые можно использовать в отчетах, мобильных приложениях или печатных материалах. Решение работает с последней версией Aspose.BarCode for .NET (v23.9) и требует всего несколько строк кода C#.

В конце этого урока у вас будет готовый PNG‑файл, содержащий Micro QR (M4), кодирующий текст «ASPOSE». Такой же подход работает для любой строки, любой версии QR и любого поддерживаемого формата изображения.

## Требования

Перед тем как писать код, убедитесь, что у вас есть:

| Требование | Причина |
|------------|---------|
| .NET 6.0 SDK или новее | Предоставляет среду выполнения для проектов C#. |
| Visual Studio 2022 (или любая IDE, поддерживающая .NET) | Облегчает создание проекта и отладку. |
| NuGet‑пакет Aspose.BarCode for .NET | Содержит класс `BarcodeGenerator`, используемый в примере. |
| Права записи в целевую папку | Необходимы, чтобы `qrGenerator.Save(...)` выполнился успешно. |

Вы можете добавить NuGet‑пакет с помощью следующей команды CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Если вы работаете в конвейере CI/CD, зафиксируйте версию пакета, чтобы избежать неожиданных несовместимых изменений.

## Шаг 1: Инициализировать генератор QR‑штрихкода

Первая строка создаёт экземпляр `BarcodeGenerator`, который знает, что должен генерировать QR‑код (`EncodeTypes.QR`), и что закодированная полезная нагрузка — строка `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Почему это важно:**  
`EncodeTypes.QR` указывает библиотеке использовать символьную схему QR. Если опустить этот аргумент, генератор вернётся к значению по умолчанию (Code128), и полученное изображение не будет сканироваться как QR‑код.

## Шаг 2: Задать размер модуля (в пикселях)

QR‑код состоит из квадратных модулей. Свойство `XDimension` определяет, сколько пикселей занимает каждый модуль. Установка значения `4` даёт модуль размером 4 × 4 пикселя, что обеспечивает баланс между читаемостью на экране и размером файла.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Почему это важно:**  
Если размер модуля слишком мал (например, 1 пиксель), код может стать нечитаемым на дисплеях с низким разрешением. С другой стороны, слишком большой модуль (например, 10 пикселей) увеличивает размер изображения без практической пользы.

## Шаг 3: Выбрать нужную версию Micro QR

Micro QR‑коды бывают четырёх версий (M1‑M4). Версия M4 может хранить до 35 цифровых символов или 21 буквенно‑цифровой символ, что делает её идеальной для коротких идентификаторов. Следующая строка принудительно задаёт генератору **Micro QR версии M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Почему это важно:**  
Если явно не указать версию, библиотека выберет самую маленькую, в которую помещаются данные. Для детерминированных макетов — особенно когда нужен известный счёт модулей для выравнивания с другими графическими элементами — указание `VersionM4` гарантирует одинаковые размеры каждый раз.

## Шаг 4: Сохранить штрихкод как PNG‑изображение

Последний шаг записывает сгенерированный QR‑код на диск. PNG — формат без потерь, который сохраняет чёткие границы, необходимые для надёжного сканирования.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important:** Замените `YOUR_DIRECTORY` на абсолютный или относительный путь, существующий на машине, где выполняется код. Метод `Save` выбросит `DirectoryNotFoundException`, если папка не существует.

### Ожидаемый результат

После выполнения программы в целевой папке появится файл **QRVersionM4.png**. Открыв его в любом просмотрщике изображений, вы увидите чистый Micro QR (M4), кодирующий слово «ASPOSE». Сканирование изображения смартфоном с QR‑читалкой вернёт тот же текст.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Текст альтернативного описания изображения (для SEO и доступности):* **QR‑штрихкод, сгенерированный Aspose.BarCode, демонстрирующий, как создать QR‑штрихкод и сохранить его как PNG‑изображение**.

## Полный, готовый к запуску пример

Ниже приведено самостоятельное консольное приложение, объединяющее все четыре шага. Скопируйте код в новый файл `Program.cs`, восстановите NuGet‑пакеты и запустите его.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Пояснение к полному примеру**

* Операторы `using` импортируют пространство имён Aspose.BarCode.  
* Вся конфигурация выполняется через свойство `Parameters`, которое группирует настройки, специфичные для штрихкода.  
* Метод `Save` принимает два аргумента: имя файла (включая путь) и требуемый формат изображения (`BarCodeImageFormat.Png`).

При запуске программа выводит:

```
QR barcode saved to QRVersionM4.png
```

и создаёт файл изображения в той же папке, где находится исполняемый файл.

## Обработка распространённых вариантов

| Ситуация | Что изменить | Причина |
|----------|--------------|---------|
| **Другая полезная нагрузка** | Заменить `"ASPOSE"` любой строкой UTF‑8 (например, `"https://example.com"`). | QR‑коды могут кодировать URL‑адреса, контактные данные или любой короткий текст. |
| **Более крупная версия QR** | Установить `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (или любую не‑Micro версию). | Требуется, когда объём данных превышает ёмкость Micro QR. |
| **Большее разрешение** | Увеличить `XDimension.Pixels` до `6` или `8`. | Полезно для печати на больших поверхностях, где каждый модуль должен быть явно виден. |
| **Другой формат изображения** | Использовать `BarCodeImageFormat.Jpeg` или `BarCodeImageFormat.Bmp`. | JPEG уменьшает размер файла для веб‑использования, BMP может потребоваться в устаревших системах. |
| **Прозрачный фон** | Установить `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Позволяет разместить QR‑код поверх цветных элементов UI без белого квадрата. |

### Особенности граничных случаев

* **Разрешения папки:** Если приложение работает под ограниченной учётной записью службы, убедитесь, что целевая папка имеет права на запись.  
* **Unicode‑символы:** Aspose.BarCode поддерживает UTF‑8, но некоторые старые сканеры могут не обрабатывать определённые скрипты. Тестируйте с целевым сканером.  
* **Автовыбор версии:** При отсутствии настройки `QrVersion` библиотека выбирает самую маленькую подходящую версию. Это удобно для динамических данных, но делает окончательный размер изображения непредсказуемым.

## Лучшие практики для production‑кода

1. **Проверяйте длину входных данных** перед передачей их генератору. Если строка превышает ёмкость выбранной версии, библиотека бросит исключение.  
2. **Оборачивайте генерацию в блок `try/catch`**, чтобы выводить понятные ошибки (например, нехватка памяти, неверный путь).  
3. **Кешируйте генератор**, если нужно создавать множество QR‑кодов с одинаковыми настройками; меняется только строка полезной нагрузки.  
4. **Освобождайте генератор**, когда он больше не нужен (он реализует `IDisposable`), чтобы освободить нативные ресурсы:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Заключение

Теперь вы знаете, как **создать QR‑штрихкод**, управлять его размером, выбрать версию **Micro QR** и **создать QR‑изображения** в C#. Следуя четырём шагам — инициализации, задаванию размера модуля, выбору версии и сохранению — вы сможете внедрять QR‑коды в любом месте, где это требуется: от вложений в письмах до наложений на экране.

Далее изучайте связанные темы, такие как **генерация QR**‑кодов с разными уровнями коррекции ошибок, встраивание логотипов в QR‑символы или пакетная генерация QR‑изображений из CSV‑списка. Каждый из этих вариантов опирается на базовые принципы, описанные здесь, и реализуется тем же API Aspose.BarCode.

Экспериментируйте с большими модулями, альтернативными форматами или динамическими источниками данных. Если возникнут вопросы, обратитесь к документации Aspose.BarCode и форумам сообщества — там найдёте подробные примеры и советы по устранению проблем. Приятного кодинга!

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогающие освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}