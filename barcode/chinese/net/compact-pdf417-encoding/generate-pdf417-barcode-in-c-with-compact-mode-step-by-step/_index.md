---
category: barcode
date: 2026-12-30
description: 在 C# 中快速生成 PDF417 条码。了解如何启用紧凑模式、设置列数，并将结果保存为 PNG 图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: zh
lastmod: 2026-12-30
og_description: 使用 Aspose.BarCode 在 C# 中生成 PDF417 条形码。本指南展示如何启用紧凑模式、设置列数以及生成 PNG 图像。
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: 在 C# 中生成 PDF417 条码 – 紧凑模式教程
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: 在 C# 中使用紧凑模式生成 PDF417 条码 – 步骤指南
url: /zh/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# 在 C# 中生成 PDF417 条码（紧凑模式）——一步步指南

如果您需要 **在 C# 中生成 PDF417 条码**，本指南将带您完成一个完整、可直接运行的解决方案。您将看到 Aspose.BarCode 库如何创建紧凑的 PDF417 符号、定制模块大小，并将结果保存为 PNG 文件。

在需要为票据、登机牌或库存标签编码大量数据时，生成 PDF417 条码是常见需求。完成本教程后，您将拥有一个独立的控制台程序，只需几行代码即可生成紧凑的 PDF417 条码图像。

## 本教程涵盖的内容

* 安装 **Aspose.BarCode** NuGet 包。  
* 配置 X‑dimension（模块大小）和列数。  
* 通过截断符号启用紧凑模式。  
* 将条码保存为 PNG 图像并验证输出。  

**先决条件**： .NET 6+ SDK、支持 C# 的 IDE（Visual Studio、VS Code、Rider），以及用于安装 NuGet 包的网络连接。无需任何条码经验。

## 步骤 1：安装 Aspose.BarCode 库

在项目文件夹中打开终端并运行：

```bash
dotnet add package Aspose.BarCode
```

`Aspose.BarCode` 包提供示例中使用的 `BarcodeGenerator`、`EncodeTypes` 和 `BarCodeImageFormat` 枚举。

## 步骤 2：创建控制台应用程序骨架

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### 每行代码的意义

* **初始化生成器** – `EncodeTypes.Pdf417` 选择 PDF417 符号。示例文本展示了 Unicode 支持；PDF417 可以编码任意 8 位字符集。  
* **X‑dimension** – 控制每个模块（最小的黑白方块）的实际尺寸。`2` 像素的值可产生适合大多数屏幕的清晰图像。  
* **Columns** – 调整条码的宽度。列数更少会使符号更窄，但会增加行数。  
* **紧凑模式** – 将 `Truncate = true` 可去除不必要的填充行，生成更紧凑的符号。  
* **保存** – `Save` 方法将图像写入磁盘。`BarCodeImageFormat.Png` 提供无损压缩，适合后续处理或打印。

## 可能有用的 PDF417 其他设置

| 设置 | 描述 | 典型值 |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | 最大行数；`0` 让库自动计算。 | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | 纠错级别（0‑8）。数值越高冗余越多。 | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | 错误纠正码字的数量。 | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | 条码周围的白色边距（像素）。 | `10` |

根据具体扫描仪要求或视觉约束，尝试调整这些数值。

## 紧凑模式工作原理 – 深入解析

紧凑模式通过在最后一行数据之后 **截断** 符号来实现。库会计算存储负载所需的最少行数，并丢弃所有空的填充行。这会降低整体高度，对屏幕空间有限的移动票务尤为有用。

> **专业提示**：启用 `Truncate` 时，请始终使用目标扫描仪测试条码。一些旧版扫描仪期望完整尺寸的符号，可能会拒绝截断版本。而现代扫描仪则能够无障碍处理紧凑 PDF417。

## 动态计算列数

如果需要条码适配特定宽度，可根据期望的模块大小计算列数：

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

在运行时调整列数，可生成适配不同标签尺寸或 UI 组件的条码。

## 预期输出

运行程序后会在项目文件夹中生成名为 **CompactPdf417.png** 的文件。图像效果类似下方示例：

![紧凑 PDF417 条码渲染为 PNG 图像](https://example.com/placeholder.png){: .center-image alt="紧凑 PDF417 条码渲染为 PNG 图像"}

条码包含 Unicode 字符串 `"Åspóse.Barcóde©"`，并以紧凑模式渲染，因此比标准 PDF417 符号占用更少的行数。

## 常见陷阱及规避方法

1. **Unicode 字符未渲染** – 确保源字符串使用 UTF‑8 编码。`BarcodeGenerator` 构造函数会自动处理，但如果从文件读取文本，请使用 `Encoding.UTF8` 打开。  
2. **X‑dimension 过小** – 小于 `1` 像素的值在高分辨率打印机上可能导致模糊输出。请保持 `1` 像素或更高。  
3. **扫描仪不兼容紧凑模式** – 使用实际硬件进行测试。如扫描仪无法识别，可将 `Truncate = false` 作为回退。  
4. **文件路径问题** – 使用绝对路径或 `Path.Combine(Environment.CurrentDirectory, "output.png")` 以避免权限错误。

## 完整源码回顾



## 接下来你应该学习什么？

以下教程涵盖与本指南演示技术密切相关的主题。每个资源都提供完整的可运行代码示例和一步步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [使用 Aspose.BarCode for .NET 生成 PDF417 条码 – 紧凑 PDF417 编码](/barcode/english/net/compact-pdf417-encoding/)
- [在 C# 中将 PDF417 条码生成 PNG – 步骤指南](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [如何在 C# 中生成微型 PDF417 条码 – 步骤指南](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)