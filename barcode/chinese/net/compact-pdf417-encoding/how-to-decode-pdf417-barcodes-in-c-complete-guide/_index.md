---
category: general
date: 2026-11-30
description: 学习如何使用 Aspose.BarCode 在 C# 中解码 PDF417 条码。本分步指南还展示了如何读取条码图像以及高效读取多个条码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: zh
lastmod: 2026-11-30
og_description: 如何在 C# 中使用 Aspose.BarCode 解码 PDF417 条码。请按照本指南学习如何读取条码图像以及一次性读取多个条码。
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: 如何在 C# 中解码 PDF417 条形码 – 快速完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: 如何在 C# 中解码 PDF417 条码 – 完整指南
url: /zh/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中解码 PDF417 条码 – 完整指南

如果你需要了解 **如何在 .NET 应用程序中解码 PDF417** 条码，本教程提供了一个可直接运行的解决方案。你将看到如何读取条码图像、提取扩展的 Macro PDF417 元数据，以及 **从同一张图片读取多个条码** 的完整步骤。

示例使用 Aspose.BarCode .NET 库，该库支持完整的 PDF417 规范，包括携带文件级信息的 Macro PDF417 扩展。阅读完本指南后，你即可将代码直接放入任何 C# 项目并立即开始解码 PDF417 条码。

## 前置条件

在开始之前，请确保你具备：

* .NET 6.0 或更高版本（代码同样适用于 .NET Framework 4.7+）
* 最近版本的 **Aspose.BarCode for .NET** NuGet 包  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* 包含 Macro PDF417 条码的图像文件（例如 `ExtPDF417Meta.png`）
* 对 C# 控制台应用程序有基本了解

无需额外的 SDK 或外部工具。

## 如何解码 PDF417 条码 – 步骤详解

以下章节将逐步演示整个过程。主要关键词出现在标题中以满足 SEO，次要关键词自然嵌入正文。

### 步骤 1：为 Macro PDF417 图像创建 `BarCodeReader`

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**此步骤的重要性** – `BarCodeReader` 类是 **如何读取条码** 数据的入口。通过传入 `DecodeType.MacroPdf417`，你告诉引擎查找 PDF417 格式 **以及** 其 Macro 扩展，这些扩展携带文件级元数据，如段 ID 和时间戳。

### 步骤 2：读取图像中找到的所有条码

Macro PDF417 可以在单张图像中嵌入多个段，因此必须遍历结果。

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**如何实现 “读取多个条码”** – `ReadBarCodes()` 返回一个集合，而非单一结果。这是 **读取多个条码** 时的推荐做法，尤其当它们一起出现（例如堆叠的 PDF417 符号）。

### 步骤 3：输出基本信息和 Macro PDF417 元数据

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**说明** – 每个 `BarCodeResult` 包含通用字段（`CodeTypeName`、`CodeText`）以及一个 `Extended.Pdf417` 对象，用于存储 Macro PDF417 元数据。这些属性让你能够重新组装被拆分为多个 PDF417 段的原始文件。

#### 预期的控制台输出

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

如果图像包含三个段，循环将打印三个相似的块，每个块的 `MacroPdf417SegmentID` 都不同。

### 步骤 4：处理边缘情况和常见陷阱

| 情况 | 需要注意的点 | 推荐的解决方案 |
|-----------|-------------------|-----------------|
| **未找到条码** | `ReadBarCodes()` 返回空集合。 | 检查 `if (!barcodeReader.ReadBarCodes().Any())` 并记录友好的提示信息。 |
| **段损坏** | 某些字段（例如 `MacroPdf417Checksum`）可能为 `null`。 | 使用空合并运算符对每个属性进行防护（`?? "N/A"`）。 |
| **大图像** | 在高分辨率 PNG 上解码可能较慢。 | 在将图像传递给读取器之前，将宽度最大限制为 1500 px。 |
| **多种条码类型** | 图像可能还包含 QR 码。 | 使用 `DecodeType.AllSupported` 初始化读取器，并通过 `CodeTypeName` 过滤结果。 |

这些技巧可提升在生产系统中实现 **如何读取条码** 逻辑的可靠性。

### 步骤 5：组装完整程序

下面是完整的、独立的控制台应用程序示例。将其复制到新的 `.csproj` 中并运行，即可解码 PDF417 图像并打印所有元数据。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**为何推荐这种做法** – 程序严格遵循 **如何解码 PDF417** 的顺序：创建读取器、调用 `ReadBarCodes()`、遍历结果，并安全访问扩展字段。所有必需的 `using` 指令已包含，代码仅需一个 NuGet 引用即可编译。

## 如何高效读取条码图像

当你只需检测单一条码类型时，可将 `DecodeType.MacroPdf417` 替换为 `DecodeType.Pdf417`。如果需要一个能够自动选择最佳算法的通用扫描器，则使用 `DecodeType.AllSupported`。这种灵活性让你在多种场景下回答更广泛的 **如何读取条码** 问题，而无需更改核心逻辑。

## 从单张图像读取多个条码

`ReadBarCodes()` 方法返回 `BarCodeResultCollection`。即使图像仅包含一个 PDF417 符号，集合仍然有效，这意味着你始终可以编写能够 **读取多个条码** 的代码，而无需额外的条件判断。对于同时包含不同符号体系的图像（例如 PDF417 + QR），同一循环会返回每一个结果，你可以通过 `result.CodeTypeName` 进行过滤。

### 示例过滤代码

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}