---
category: general
date: 2026-11-30
description: 学习如何在 C# 中生成 PDF417 条形码并减小条形码尺寸。本分步教程展示了如何设置条形码大小并保存图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: zh
lastmod: 2026-11-30
og_description: 在 C# 中快速生成 PDF417 条码。请按照本指南了解如何生成条码图像、缩小条码尺寸以及设置条码尺寸以获得最佳效果。
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: 在 C# 中生成 PDF417 条码 – 完整分步指南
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
title: 如何在 C# 中生成 PDF417 条码——完整指南
url: /zh/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中生成 PDF417 条形码 – 完整指南

如果您需要为移动票证、身份证或库存标签**生成 PDF417 条形码**，本教程将准确展示如何操作。您将看到如何生成条形码图像、缩小其尺寸，以及仅用几行 C# 代码设置精确的条形码尺寸。

在接下来的章节中，您将学习如何配置条形码生成器、调整模块尺寸、选择列数、启用紧凑模式，最后将结果保存为 PNG 文件。无需外部工具——只需 Aspose.BarCode for .NET 库（或任何兼容的 API）和 .NET 开发环境。

---

## 您需要的条件

在开始之前，请确保您拥有：

* .NET 6.0 或更高（代码兼容 .NET Core 和 .NET Framework）
* 对 **Aspose.BarCode for .NET** NuGet 包 (`Aspose.BarCode`) 的引用
* 基本了解 C# 语法和 Visual Studio（或您偏好的 IDE）

这些前置条件确保代码在无需额外配置的情况下编译通过。

---

## 使用 C# 生成 PDF417 条形码（第一步）

第一步是创建 `BarcodeGenerator` 的实例并指定 `EncodeTypes.Pdf417` 类型。这告诉库使用哪种符号系统。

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

*为什么这很重要*：使用 `EncodeTypes.Pdf417` 实例化生成器会自动选择 PDF417 的正确编码规则，PDF417 是一种堆叠式线性条形码，能够存储大量数据。

---

## 如何设置条形码尺寸 – 调整模块维度

条形码的视觉尺寸由**模块（X）维度**决定，它定义了最小元素的宽度。您可以以像素为单位进行控制：

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

将 `XDimension.Pixels` 设置为 **2** 可得到紧凑且可读的条形码。更大的数值会增加整体宽度，而更小的数值会使条形码更紧凑。根据打印机 DPI 或屏幕分辨率调整此值。

---

## 如何生成条形码图像 – 选择列数和格式

PDF417 允许您指定列数，这会影响条形码的高度与宽度平衡。列数少会产生更高的条形码，列数多则会使其更宽。

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

配置列数后，您可以以任何受支持的格式生成图像（PNG、JPEG、BMP 等）。PNG 为无损格式，适用于大多数 UI 场景。

---

## 如何缩小条形码尺寸 – 启用紧凑模式

当需要更小的占用空间时，可通过截断条形码来启用**紧凑模式**。这会去除不必要的填充，并在不影响数据完整性的前提下减小最终图像大小。

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*提示*：紧凑模式在屏幕空间有限的移动应用中尤为有用。

---

## 保存生成的条形码 – 最后一步

最后，将条形码写入文件。`Save` 方法接受文件路径和图像格式枚举。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

运行程序后，`CompactPdf417.png` 将包含符合您定义的尺寸设置的清晰 PDF417 条形码。

---

## 完整、可运行的示例

将所有部分组合在一起即可得到一个可复制、粘贴并执行的独立程序：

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

**预期输出**：控制台打印文件路径，PNG 图像显示一个紧凑的 PDF417 条形码，编码字符串为`"Åspóse.Barcóde©"`。

---

## 常见问题与边缘情况处理

| Question | Answer |
|----------|--------|
| *如果数据包含的字符超过单个 PDF417 符号能容纳的数量怎么办？* | PDF417 会自动将数据拆分为多行。您可以增加 `Columns` 或让库自行处理行溢出。 |
| *我可以更改错误纠正级别吗？* | 可以。使用 `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;`（Level0–Level8）。更高的级别增加冗余，但也会增大尺寸。 |
| *如何生成具有透明背景的条形码？* | 在调用 `Save` 之前，将 `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` 设置为透明。 |
| *是否支持 Unicode？* | 完全支持。示例中使用了 `Å` 和 `©` 等字符。库内部使用 UTF‑8 编码。 |
| *如果我需要 JPEG 而不是 PNG 呢？* | 将 `BarCodeImageFormat.Png` 替换为 `BarCodeImageFormat.Jpeg`。通过 `barcodeGenerator.Parameters.Image.JpegQuality` 调整质量。 |

---

## 最佳实践与性能提示

* **复用生成器**：如果在循环中需要创建多个条形码，只更改 `CodeText` 属性，而不是重新实例化对象。
* **缓存 XDimension 值**：在为相同打印机 DPI 生成条形码时缓存该值，以避免重复计算尺寸。
* **验证输入数据**：在编码前进行验证；PDF417 对空或 null 字符串会抛出异常。
* **释放对象**：完成后及时释放（例如，将生成器放在 `using` 块中），以快速释放本机资源。

---

## 后续步骤

现在您已经了解**如何生成条形码图像**、**如何缩小条形码尺寸**以及**如何设置条形码尺寸**，可以进一步探索相关主题：

* **在 PDF 中嵌入条形码** – 使用 Aspose.PDF 将 PNG 直接放置在文档页面上。
* **扫描 PDF417 条形码** – 集成 Aspose.BarCode 的 `BarcodeReader` 来解码您刚生成的图像。
* **在 ASP.NET Core 中动态生成条形码** – 将 PNG 作为 HTTP 响应返回，实现即时渲染。

---

## 结论

您现在拥有一套完整、可用于生产环境的 **在 C# 中生成 PDF417 条形码** 方法。通过配置模块尺寸、列数和紧凑模式，您可以控制**如何设置条形码尺寸**和**如何缩小条形码尺寸**，而 `Save` 调用展示了**如何生成 PNG 格式的条形码图像**。尝试不同的设置，将代码集成到自己的服务中，享受无需外部工具的可靠条形码生成。

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本指南演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [如何在 C# 中生成 PDF417 条形码并设置条形码尺寸](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [如何在 C# 中生成 PDF417 条形码 – 步骤指南](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [如何在 C# 中生成微型 PDF417 条形码 – 步骤指南](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}