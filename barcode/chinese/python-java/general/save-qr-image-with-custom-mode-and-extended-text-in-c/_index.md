---
category: general
date: 2026-11-30
description: 在 C# 中通过设置 QR 模式、定制条码并使用 UTF‑8 文本创建扩展 QR 码来保存 QR 图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: zh
lastmod: 2026-11-30
og_description: 在 C# 中通过设置 QR 模式、定制条形码并添加 UTF‑8 文本来保存 QR 图像，以创建扩展 QR 码。
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: 在 C# 中使用自定义模式保存 QR 图像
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
title: 在 C# 中使用自定义模式和扩展文本保存 QR 图像
url: /zh/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中使用自定义模式和扩展文本保存 QR 图像

如果您需要在控制编码模式的同时**保存 QR 图像**，本指南将准确展示如何操作。您将学习如何设置 QR 模式、定制条码外观，以及创建混合多种字符集（包括 UTF‑8 文本）的扩展 QR 码。

生成包含不同编码的 QR 码在需要在单个符号中嵌入多语言数据时非常有用。下面的示例使用 Aspose.BarCode for .NET 库，但这些概念同样适用于任何支持扩展 codetext 的 QR 生成 API。

## 保存 QR 图像 – 步骤指南

以下章节将逐步引导您完成每一步操作。每段代码都是完整且可直接运行的。

### 前置条件

- .NET 6.0 或更高版本（示例针对 .NET 6）
- Aspose.BarCode for .NET NuGet 包（`Install-Package Aspose.BarCode`）
- 您选择的 IDE 或编辑器（Visual Studio、VS Code、Rider 等）

### 完整源代码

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

**程序功能**

1. **创建扩展 QR 码文本构建器** – `QrExtCodetextBuilder` 允许您连接多个 ECI（扩展信道解释）段。
2. **添加 ECIs**，包括 Windows‑1251、UTF‑8 和 UTF‑16BE，准确展示**如何添加 UTF8** 文本与其他编码并存。
3. **追加纯文本** (`"!!!"`)，无需 ECI 标记。
4. **实例化 `BarcodeGenerator`**，使用 `EncodeTypes.QR` 和组合后的 codetext。
5. **将 QR 编码模式**设置为 `ExtendedCodetext`，对应**如何设置 QR 模式**。
6. **定制条码** – 像素大小和可读显示文本示例说明**如何定制 QR**。
7. **将 QR 图像**保存为 PNG 文件，完成**保存 QR 图像**的主要目标。

### 如何为扩展 codetext 设置 QR 模式

QR 规范定义了多种编码模式（Numeric、Alphanumeric、Byte、Kanji）。当需要混合字符集时，必须启用 **ExtendedCodetext** 模式：

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

设置此属性会告诉生成器遵循您使用 `QrExtCodetextBuilder` 添加的 ECI 标记。如果不启用此模式，库会将整个字符串视为单一字节序列，从而失去预期的多语言布局。

### 如何定制 QR 外观

定制 QR 码不仅仅是改变尺寸。您可以控制：

| 属性 | 效果 |
|------|------|
| `XDimension.Pixels` | 单个 QR 模块的宽度（像素） |
| `CodeTextParameters.TwoDDisplayText` | QR 符号下方显示的文本 |
| `BarCodeColor` (optional) | 条码前景色 |
| `BackgroundColor` (optional) | 背景填充颜色 |

代码示例：

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

这些设置让您得到既可扫描又在视觉上与 UI 保持一致的 QR 码。

### 创建包含多种编码的扩展 QR 码

`QrExtCodetextBuilder` 抽象了底层的 ECI 语法。每次调用 `AddECICodetext` 都会创建一个段：

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – 适用于西里尔字母脚本。
- **UTF‑8** – 覆盖大多数现代语言，这也是您常问**如何添加 UTF8**的原因。
- **UTF‑16BE** – 某些东亚字符所必需。

当调用 `GetExtendedCodetext()` 时，构建器会返回一个包含相应 ECI 标记的单一字符串。随后 QR 生成器会按照您定义的方式嵌入每个段。

### 如何向 QR 码添加 UTF‑8 文本

添加 UTF‑8 只需一行代码：

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

由于 QR 生成器已经处于 **ExtendedCodetext** 模式，UTF‑8 段会使用正确的 ECI 标识符（26）进行编码。这确保了支持 ECI 的扫描器能够正确解码该文本。

### 验证图像已保存

运行程序后，您应在执行目录中看到名为 `QrEncodeModeExtendedCodetext.png` 的文件。打开该文件会看到一个包含三段不同文本块的 QR 符号。使用现代 QR 阅读器扫描该码会显示：

```
Aspose
常に先
を行く!!!
```

如果文件不存在，请再次确认应用程序对目标文件夹具有写入权限。

## 常见陷阱与专业提示

- **不要忘记设置 `QrEncodeMode`** – 若未设置，ECI 标记将被忽略，QR 将变成普通字节流。
- **像素大小很重要** – 小于 2 px 的值可能导致在低分辨率显示器上符号不可读。
- **UTF‑8 与 UTF‑16** – 除非有特定的 UTF‑16 需求，否则请选择 UTF‑8，因为它会生成更小的 QR 符号。
- **测试** – 始终使用至少两款不同的扫描应用（例如 Android 相机、ZXing）测试生成的 QR 码，以确认所有 ECI 段均被正确解释。

## 结论

您现在已经掌握了在控制 QR 模式、定制视觉属性的同时**保存 QR 图像**的方法，并能够构建混合多种字符编码的**扩展 QR 码**——包括**如何添加 UTF8**文本。完整示例演示了从构建扩展 codetext 到持久化最终 PNG 文件的每一步。

接下来您可以进一步探索：

- 添加纠错级别 (`generator.Parameters.Barcode.QR.ErrorLevel`)
- 在 QR 符号中嵌入徽标或图像
- 使用类似的扩展文本技术生成其他二维条码（DataMatrix、Aztec）

欢迎尝试不同的 ECI、模块大小和颜色，以匹配您应用的品牌形象。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 的其他功能，并在项目中探索替代实现方案。每个资源都包含完整的可运行代码示例和逐步解释。

- [如何将条码保存为图像 – 完整 C# 指南](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [在 C# 中使用 Aspose.BarCode 创建条码图像并保存为 PNG 格式](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [如何使用 Aspose.Barcode 在 Python 中生成 QR 码图像 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}