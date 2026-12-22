---
category: barcode
date: 2026-12-22
description: 在 C# 中生成 PDF417 条码，并学习如何使用自定义布局创建 PNG 图像——条码生成快速指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: zh
lastmod: 2026-12-22
og_description: 在 C# 中生成 PDF417 条码，并学习如何使用自定义布局创建 PNG 图像。按照完整示例获取可直接使用的条码文件。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: 在 C# 中生成 PDF417 条码并创建条码 PNG – 步骤指南
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: 在 C# 中生成 PDF417 条码并创建条码 PNG
url: /zh/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中生成 PDF417 条形码并创建条形码 PNG

如果您需要为登机牌、票据或库存标签 **生成 PDF417 条形码**，本指南将向您展示如何在 C# 中实现。前几行代码提供了一个完整、可运行的示例，创建 PDF417 条形码并将其保存为 PNG 图像。您还将学习 **如何使用自定义布局创建 PDF417**，以便条形码恰好符合所需尺寸。

本教程涵盖您需要的全部内容：

* 必需的 NuGet 包和命名空间。  
* 步骤清晰的代码，演示如何初始化生成器、配置列、行和纠错级别，并写入 PNG 文件。  
* 处理大数据字符串、调整图像分辨率以及在 PDF 文档中嵌入条形码的技巧。

无需任何条形码库的先前经验——只需一个基本的 .NET 开发环境。

## 前置条件

* .NET 6.0 SDK 或更高版本（代码同样适用于 .NET Core 3.1+）。  
* Visual Studio 2022、VS Code 或任何支持 C# 的 IDE。  
* **Aspose.BarCode for .NET** NuGet 包（或任何提供 `BarcodeGenerator` 且支持 `EncodeTypes.Pdf417` 的库）。使用以下命令安装：

```bash
dotnet add package Aspose.BarCode
```

## 第一步：初始化 PDF417 条形码生成器

第一行代码创建了 `BarcodeGenerator` 实例，指示库使用 PDF417 符号，并提供要编码的数据。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**为什么这很重要** – `EncodeTypes.Pdf417` 选择了 2‑D PDF417 标准，最多可存储 1 800 个字符。构造函数还会验证数据长度，如果字符串过长会提前抛出异常。

## 第二步：配置自定义布局（列、行和纠错）

PDF417 允许您控制列数和行数，这直接影响条形码的宽度和高度。调整这些数值可以帮助您将条形码适配到预定义的标签尺寸。

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**为什么可能需要更改这些设置**  

* **Columns** 决定水平尺寸；列数越少，条形码越窄。  
* **Rows** 决定垂直尺寸；行数越多高度增加，但在低分辨率扫描仪上可读性更好。  
* **ErrorLevel** 添加冗余数据，当条形码可能受损或打印在低质量介质上时非常有用。

## 第三步：将条形码保存为 PNG 图像

PNG 为无损格式，非常适合打印和屏幕显示。`Save` 方法将生成的图像写入磁盘。

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**您将看到的结果** – 项目文件夹中会出现名为 `CustomPdf417.png` 的文件。打开后可看到一个清晰的 PDF417 条形码，编码了您提供的 URL。

## 完整、可运行的示例

创建一个新的控制台项目（`dotnet new console`），用下面的代码替换生成的 `Program.cs`，然后运行。程序会在可执行文件所在的同一文件夹生成 PNG 文件。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**预期的控制台输出**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

使用任意图像查看器打开 PNG 文件，以验证条形码是否正确生成。

## 处理大数据字符串

PDF417 最多可编码 1 800 个字符，但默认的列/行设置可能不足以容纳非常长的字符串。如果收到关于行数不足的 `ArgumentException`，可以让库自行计算最佳尺寸：

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

将 `AutoSize` 设置为 `true` 可让 Aspose 自动选择适合数据的列/行组合，省去手动调优的步骤。

## 在 PDF 中嵌入条形码（可选）

如果需要在 PDF 报表中使用条形码，可以将其保存到 `MemoryStream`，然后直接添加到 Aspose.PDF 文档，而无需生成中间文件：

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

此方法全部在内存中完成，对于需要即时生成 PDF 的 Web 服务来说更快。

## 常见陷阱及规避方法

| 问题                                 | 原因                                     | 解决方案 |
|-------------------------------------|----------------------------------------|-----|
| 打印时条形码模糊                     | PNG 保存时 DPI 较低                     | 在 `Save` 之前设置 `generator.Parameters.ImageResolution = 300;` |
| 扫描仪无法读取条形码                 | 纠错级别不足                             | 提高 `ErrorLevel`（0‑8） |
| 文件未找到异常                       | 输出路径无效                             | 使用 `Path.Combine(Directory.GetCurrentDirectory(), ...)` 或提供绝对路径 |
| 数据被截断                           | 数据超过 1 800 字符                       | 将数据拆分为多个条形码，或切换到容量更大的符号（如 QR） |

## 专业技巧：添加可读文本

如果希望在条形码下方显示编码值，只需启用标题：

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

保存图像时文本会自动渲染。

## 结论

现在您已经掌握了在 C# 中 **生成 PDF417 条形码** 并 **创建自定义布局的条形码 PNG** 的全部步骤。完整示例涵盖了初始化、布局配置、纠错调优、图像分辨率以及文件保存。可选章节提供了进一步的扩展思路。

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，帮助您在项目中进一步运用这些技术。每个资源都提供完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并探索替代实现方案。

- [如何使用 Aspose 生成 PDF417 条形码 – 完整指南](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [在 C# 中使用 Aspose.BarCode 创建自定义布局的 PDF417 条形码](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [如何在 C# 中生成 PDF417 条形码 – 精简示例](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}