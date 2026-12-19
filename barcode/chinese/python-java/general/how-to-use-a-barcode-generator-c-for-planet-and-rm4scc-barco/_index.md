---
category: general
date: 2026-12-19
description: 学习如何使用 C# 条形码生成器设置条形码高度并生成 Planet 条形码图像。完整的逐步指南，附带完整代码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator C#
- generate planet barcode
- how to set barcode height
- C# barcode library
- Aspose.BarCode C#
language: zh
lastmod: 2026-12-19
og_description: Barcode generator C# 让您生成 Planet 条形码图像并控制条码高度。请按照本指南设置精确的高度并保存 PNG
  文件。
og_image_alt: Sample output of barcode generator C# creating a Planet barcode with
  custom height
og_title: C# 条形码生成器 – 创建 Planet 和 RM4SCC 条码
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  headline: How to use a barcode generator C# for Planet and RM4SCC barcodes
  type: TechArticle
- description: Learn how to set barcode height with a barcode generator C# and generate
    Planet barcode images. Complete step‑by‑step guide with full code.
  name: How to use a barcode generator C# for Planet and RM4SCC barcodes
  steps:
  - name: Expected output
    text: '| File name | Description | |-----------|-------------| | `PlanetAutoHeight.png`
      | Planet barcode with automatically calculated height. | | `RM4SCCAutoHeight.png`
      | RM4SCC barcode with automatic height. | | `PlanetHeight100.png` | Planet barcode
      forced to 100 px bar height. | | `RM4SCCHeight100.png`'
  - name: Changing DPI for high‑resolution printing
    text: 'If your final output is a print‑ready PDF, increase the image resolution
      before saving:'
  - name: Using other image formats
    text: The `BarCodeImageFormat` enum supports `Jpeg`, `Bmp`, `Gif`, and `Tiff`.
      Choose the format that matches your downstream workflow.
  - name: Handling invalid input
    text: The generator throws `ArgumentException` when the data string does not meet
      the symbology’s requirements. Wrap calls in `try / catch` to provide graceful
      error messages.
  type: HowTo
tags:
- barcode
- C#
- Aspose
title: 如何在 C# 中使用条码生成器生成 Planet 和 RM4SCC 条码
url: /zh/python-java/general/how-to-use-a-barcode-generator-c-for-planet-and-rm4scc-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用条码生成器生成 Planet 和 RM4SCC 条码

如果您需要一个 **barcode generator C#**，能够生成 Planet 条码图像并控制精确的条码高度，本教程将详细演示。您将看到自动尺寸和固定高度两种技术，以及每种设置背后的原理。

barcode generator C# 在邮政应用、库存系统以及任何需要在文档中嵌入机器可读数据的场景中都很有用。阅读本指南后，您可以：

* 以编程方式生成 Planet 和 RM4SCC 条码。  
* 在自动高度计算和自定义 100 px 高度之间进行选择。  
* 将结果保存为 PNG 文件，供打印或网页使用。

无需外部文档——下面的代码片段已包含所有所需内容。

## 前提条件

* .NET 6.0 或更高版本（示例同样适用于 .NET Framework 4.7+）。  
* Visual Studio 2022 或您喜欢的任何 C# IDE。  
* **Aspose.BarCode for .NET** NuGet 包（最广泛使用的 barcode generator C# 库）。  

```bash
dotnet add package Aspose.BarCode
```

> **专业提示：** 使用最新的稳定版 Aspose.BarCode，以获得错误修复和新条码符号的优势。

## 步骤 1：设置项目并导入命名空间

创建一个新的控制台应用程序并添加所需的 `using` 指令。此步骤为 **barcode generator C#** 建立环境。

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
using Aspose.BarCode.Image;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Define a folder where PNG files will be saved.
            string outputFolder = @"C:\Barcodes";
            // Ensure the folder exists.
            System.IO.Directory.CreateDirectory(outputFolder);
```

`Aspose.BarCode.Generation` 命名空间包含 `BarcodeGenerator` 类，是 **barcode generator C#** API 的核心。

## 步骤 2：使用自动高度生成 Planet 条码

当您未指定高度时，库会根据 X 维度计算出最佳尺寸。这是生成 Planet 条码图像的最快方式。

```csharp
            // Step 2‑a: Create a Planet barcode generator.
            BarcodeGenerator planetAuto = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            // Set the narrow bar width (X‑dimension) to 4 px.
            planetAuto.Parameters.Barcode.XDimension.Pixels = 4;
            // Save as PNG; height is automatically determined.
            planetAuto.Save($"{outputFolder}\\PlanetAutoHeight.png", BarCodeImageFormat.Png);
```

**工作原理：** `BarHeight` 属性保持默认值 (`-1`)，这会指示引擎计算最适合所选符号和 X 维度的高度。

## 步骤 3：使用自动高度生成 RM4SCC 条码

RM4SCC 是芬兰邮政条码。相同的自动高度方法同样适用。

```csharp
            // Step 3‑a: Create an RM4SCC barcode generator.
            BarcodeGenerator rm4sccAuto = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccAuto.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccAuto.Save($"{outputFolder}\\RM4SCCAutoHeight.png", BarCodeImageFormat.Png);
```

现在您拥有两个 PNG 文件，库为每种符号选择了最佳条码高度。

## 步骤 4：设置条码高度 – 对 Planet 使用固定 100 px

如果您需要精确的视觉布局，需要了解 **how to set barcode height**。`BarHeight.Pixels` 属性允许您锁定高度。

```csharp
            // Step 4‑a: Planet barcode with a fixed height of 100 px.
            BarcodeGenerator planetFixed = new BarcodeGenerator(EncodeTypes.Planet, "123456");
            planetFixed.Parameters.Barcode.XDimension.Pixels = 4;
            planetFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            planetFixed.Save($"{outputFolder}\\PlanetHeight100.png", BarCodeImageFormat.Png);
```

设置 `BarHeight.Pixels` 会覆盖自动计算，确保渲染的条码无论 X 维度如何都恰好为 100 px 高。

## 步骤 5：设置条码高度 – 对 RM4SCC 使用固定 100 px

相同的属性同样适用于 RM4SCC。这表明 **how to set barcode height** 在不同符号之间保持一致。

```csharp
            // Step 5‑a: RM4SCC barcode with a fixed height of 100 px.
            BarcodeGenerator rm4sccFixed = new BarcodeGenerator(EncodeTypes.RM4SCC, "123456");
            rm4sccFixed.Parameters.Barcode.XDimension.Pixels = 4;
            rm4sccFixed.Parameters.Barcode.BarHeight.Pixels = 100; // <-- fixed height
            rm4sccFixed.Save($"{outputFolder}\\RM4SCCHeight100.png", BarCodeImageFormat.Png);
        }
    }
}
```

### 预期输出

| 文件名 | 描述 |
|-----------|-------------|
| `PlanetAutoHeight.png` | 自动计算高度的 Planet 条码。 |
| `RM4SCCAutoHeight.png` | 自动高度的 RM4SCC 条码。 |
| `PlanetHeight100.png` | 强制为 100 px 条码高度的 Planet 条码。 |
| `RM4SCCHeight100.png` | 强制为 100 px 条码高度的 RM4SCC 条码。 |

在图像查看器中打开任意 PNG 文件；您会看到固定高度的图像条码更高，而自动高度的版本保持默认比例。

## 步骤 6：常见变体和边缘情况

### 更改 DPI 以实现高分辨率打印
如果最终输出是可打印的 PDF，请在保存前提高图像分辨率：

```csharp
planetFixed.Parameters.ImageResolution = 300; // DPI
planetFixed.Save($"{outputFolder}\\PlanetHeight100_300dpi.png", BarCodeImageFormat.Png);
```

### 使用其他图像格式
`BarCodeImageFormat` 枚举支持 `Jpeg`、`Bmp`、`Gif` 和 `Tiff`。请选择符合后续工作流的格式。

### 处理无效输入
当数据字符串不符合符号要求时，生成器会抛出 `ArgumentException`。请使用 `try / catch` 包裹调用，以提供友好的错误信息。

```csharp
try
{
    // generation code here
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Invalid barcode data: {ex.Message}");
}
```

## 步骤 7：实现稳健的 barcode generator C# 的专业技巧

* **保持一致的 X‑dimension：** 在同一文档的所有条码中保持 `XDimension.Pixels` 值相同，以避免视觉抖动。  
* **颜色自定义：** 如需非黑色条码，请使用 `ForegroundColor` 和 `BackgroundColor`。  
* **批量生成：** 对数据字符串集合进行循环，创建一批 PNG 文件——非常适合邮件标签。

```csharp
string[] values = { "123456", "654321", "112233" };
foreach (var val in values)
{
    var gen = new BarcodeGenerator(EncodeTypes.Planet, val);
    gen.Parameters.Barcode.XDimension.Pixels = 4;
    gen.Parameters.Barcode.BarHeight.Pixels = 100;
    gen.Save($"{outputFolder}\\Planet_{val}.png", BarCodeImageFormat.Png);
}
```

## 结论

现在您拥有完整的 **barcode generator C#** 示例，展示了如何 **generate planet barcode** 图像以及如何 **how to set barcode height** 以实现精确布局控制。通过调整 `BarHeight.Pixels`，您可以在自动尺寸和任意受支持符号的固定 100 px 高度之间切换。

接下来，探索 Aspose.BarCode 的其他功能，例如：

* 在条码下方添加可读的文本。  
* 直接导出为 PDF，以生成可打印的运单标签。  
* 使用 `EncodeTypes` 枚举生成 QR 码、Code‑128、DataMatrix 等。

尝试不同的 X‑dimension、颜色和输出格式，以将 **barcode generator C#** 调整到项目的精确需求。祝编码愉快！

## 接下来你应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本教程演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方法。

- [如何在 C# 中设置宽度并生成 Planet 条码](/barcode/english/python-java/general/how-to-set-width-and-generate-a-planet-barcode-in-c/)
- [C# 条码生成器示例 – 设置宽度和高度](/barcode/english/python-java/general/barcode-generator-example-in-c-set-width-and-height/)
- [如何使用 Barcode Generator C# 保存条码图像 – 步骤指南](/barcode/english/python-java/general/how-to-save-barcode-images-with-barcode-generator-c-step-by/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}