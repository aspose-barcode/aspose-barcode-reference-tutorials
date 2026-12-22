---
category: general
date: 2026-12-22
description: 如何使用 Aspose.BarCode for .NET 生成条形码图像。学习创建带有 MacroPdf417 字段的 PDF417 条码并将其保存为
  PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: zh
lastmod: 2026-12-22
og_description: 如何使用 Aspose.BarCode for .NET 生成条形码图像并创建 MacroPdf417 PNG。请按照此完整的分步教程操作。
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: 如何使用 Aspose.BarCode 生成条形码图像 – C# 指南
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: 如何使用 Aspose.BarCode 在 C# 中生成条形码图像
url: /zh/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.BarCode 生成条形码图像

如果您需要 **如何生成条形码图像** 用于文档自动化工作流，本指南将向您展示完整步骤。您还将学习 **如何创建符合 MacroPdf417 规范的 pdf417 条形码** 数据，全部使用一个独立的 C# 程序完成。

生成条形码图像是构建运输标签、库存系统或安全文档时的常见需求。完成本教程后，您将拥有一个可运行的控制台应用程序，输出包含完整配置的 MacroPdf417 符号的 PNG 文件。

## 前置条件

在开始之前，请确保您具备以下条件：

* 已安装 .NET 6.0 SDK 或更高版本  
* Visual Studio 2022（或任何支持 .NET 的 IDE）  
* 拥有 **Aspose.BarCode for .NET** 的有效许可证（免费试用版可用于开发）

将 Aspose.BarCode NuGet 包添加到项目中：

```bash
dotnet add package Aspose.BarCode
```

该包提供本教程中使用的 `BarcodeGenerator` 类。

## MacroPdf417 概述

MacroPdf417 是标准 PDF417 二维条码的扩展。它允许您将大容量数据拆分到多个条码符号中，随后再将其重新组合。您设置的宏字段——文件 ID、段 ID、总段数等——使扫描仪能够识别符号之间的关联。

Aspose.BarCode 通过 `Parameters.Barcode.Pdf417` 属性组公开这些字段，您只需赋值即可；库会处理编码和校验和计算。

## 步骤 1：如何生成条形码图像 – 创建生成器

第一步是为 **MacroPdf417** 符号创建 `BarcodeGenerator` 实例，并提供要编码的文本。文本可以包含 Unicode 字符，库开箱即支持。

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **为什么重要：** 使用正确的 `EncodeTypes` 实例化生成器，可让引擎将数据视为 MacroPdf417 符号。Unicode 字符串演示了库能够在无需额外步骤的情况下处理非 ASCII 字符。

## 步骤 2：如何生成条形码图像 – 定义基本外观

可读的条码需要合适的模块尺寸和列数。`XDimension` 属性控制单个模块（最小条或空格）的宽度。调整 `Columns` 会影响整体形状和数据容量。

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **专业提示：** `XDimension` 为 2 点时，适用于屏幕显示的 PNG。若需高分辨率打印输出，可增大该值。

## 步骤 3：如何创建 pdf417 条形码 – 设置 MacroPdf417 特定字段

MacroPdf417 需要若干辅助字段。这些字段在普通 PDF417 中是可选的，但在您打算将数据拆分到多个条码时，宏启用符号必须提供它们。

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **每个字段的重要性：**  
> * `MacroPdf417FileID` 在所有段中唯一标识整套数据。  
> * `MacroPdf417SegmentID` 告诉解码器该符号代表序列的哪一部分。  
> * `MacroPdf417SegmentsCount` 让扫描仪知道何时已收集完整集合。  
> * `MacroPdf417Checksum` 提供错误检测能力，尤其适用于大文件。

如果省略这些字段，生成的条码仍然是有效的 PDF417，但符合规范的阅读器将无法将其识别为宏符号。

## 步骤 4：如何生成条形码图像 – 保存 PNG 文件

最后，将条码写入图像文件。Aspose.BarCode 支持 PNG、JPEG、BMP、GIF 和 TIFF。PNG 为无损格式，适合后续处理。

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

生成的文件 **MacroPdf417.png** 包含清晰、高对比度的 MacroPdf417 符号，可直接用于打印或嵌入 PDF。

## 完整、可运行的示例

将以下代码复制到新建的控制台项目（`dotnet new console`）中并运行。程序会在项目的输出文件夹生成 PNG。



## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索在项目中的替代实现方式，每个资源均提供完整的可运行代码示例和逐步解释。

- [How to generate a PDF417 barcode image with Aspose.BarCode in .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [How to generate barcode image with MacroPdf417 in C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}