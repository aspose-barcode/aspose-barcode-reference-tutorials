---
category: general
date: 2026-12-19
description: 学习如何在 C# 中创建条形码图像——生成条形码、设置列、设置行，并使用 Aspose.BarCode 保存 PNG 文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: zh
lastmod: 2026-12-19
og_description: 在 C# 中快速创建条形码图像。本教程展示如何生成条形码、设置列、设置行，并使用 Aspose.BarCode 保存 PNG 文件。
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: 使用 C# 创建条形码图像 – 步骤指南
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: 如何使用 Aspose.BarCode 在 C# 中创建条形码图像
url: /zh/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 Aspose.BarCode 创建条形码图像

如果您需要在 .NET 应用程序中**创建条形码图像**，本指南提供了一个完整、可直接运行的解决方案。您将看到如何**生成条形码**、调整列数、改变行数，并将结果保存为 PNG 文件——全部使用 Aspose.BarCode C# 库。

生成条形码是库存系统、票务平台和销售点终端的常见需求。完成本教程后，您将拥有两个 PNG 文件（`DatabarCols4.png` 和 `DatabarRows3.png`），展示如何控制 DataBar Expanded Stacked 条形码的布局。

## 前提条件

在开始之前，请确保您具备：

* .NET 6.0 SDK 或更高版本（代码同样适用于 .NET Framework 4.6+）
* Visual Studio 2022 或任何兼容 C# 的 IDE
* 对 **Aspose.BarCode** 的 NuGet 引用（免费试用版可用于开发）

您可以通过命令行添加该包：

```bash
dotnet add package Aspose.BarCode
```

> **专业提示：** 如果您计划批量生成大量条形码，请复用同一个 `BarcodeGenerator` 实例，仅更改不同的参数。这可以减少内存分配。

## 步骤 1：设置输出文件夹

首先，决定 PNG 文件的写入位置。下面的代码会在目录不存在时自动创建它。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## 步骤 2：创建条形码生成器并生成基础条形码

**生成条形码**的步骤使用 `EncodeTypes.DatabarExpandedStacked`。该类型支持列和行的配置，稍后我们将进行修改。

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## 步骤 3：设置列 – 配置 4 列

DataBar 条形码可以拆分为多个列。默认是 1 列，但您可以使用 `Columns` 属性进行更改。

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**为何列很重要：** 更多列会在水平方向上展开数据，这在条形码需要适配宽标签或扫描设备要求特定布局时非常有用。

## 步骤 4：设置行 – 配置 3 行

在保存列调整后的图像后，您可以更改行数。**设置行**的步骤演示了这一点。

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**为何行很重要：** 添加行会在垂直方向上堆叠条形码，从而减小图像的整体宽度，并提升在狭窄表面上的可读性。

## 步骤 5：完整源代码，快速复制粘贴

下面是完整的、独立的程序示例。将其复制到新建的控制台项目（`dotnet new console`）中并运行。两个 PNG 文件将出现在 `Barcodes` 文件夹中。

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### 预期输出

运行程序后会在控制台打印类似以下的消息：

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

打开这两个 PNG 文件即可看到视觉差异：

* **DatabarCols4.png** – 单行拆分为四个水平列。  
* **DatabarRows3.png** – 相同数据堆叠为三行垂直排列。

两张图片都是有效的**条形码图像**，可被任何标准 DataBar 读取器扫描。

## 常见问题与边缘情况

| Question | Answer |
|----------|--------|
| *我可以使用其他条形码类型吗？* | 可以。将 `EncodeTypes.DatabarExpandedStacked` 替换为任意受支持的类型（例如 `EncodeTypes.Code128`）。列/行设置仅适用于 DataBar 系列。 |
| *如果我需要不同的图像格式怎么办？* | 将 `BarCodeImageFormat.Png` 更改为 `Jpeg`、`Bmp` 或 `Gif`。`Save` 方法会自动处理转换。 |
| *我需要释放生成器吗？* | `BarcodeGenerator` 实现了 `IDisposable`。在长时间运行的服务中，请使用 `using` 块包装或在完成后调用 `Dispose()`。 |
| *如何设置图像尺寸？* | 在调用 `Save` 之前，使用 `barcodeGenerator.Parameters.Image.Width` 和 `Height` 设置。 |
| *免费试用版能用于生产环境吗？* | 试用版会去除水印，适用于开发。生产环境请购买许可证。 |

## 结论

您现在已经掌握了如何使用 Aspose.BarCode 在 C# 中**创建条形码图像**文件，如何**生成条形码**、**设置列**以及**设置行**。完整示例展示了从项目设置到保存 PNG 文件的完整工作流。

接下来，您可以探索：

* 添加自定义 **条形码颜色**（`Parameters.Barcode.ForeColor` / `BackColor`）
* 使用 Aspose.PDF 将条形码嵌入 PDF
* 在循环中生成多个条形码，以实现批量库存标签

祝编码愉快，欢迎尝试其他条形码符号和图像设置！

## 接下来您应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助您在自己的项目中进一步掌握 API 功能并探索替代实现方式。每篇资源都提供了完整可运行的代码示例和逐步说明。

- [如何使用 C# BarcodeGenerator 设置条形码列和行](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [如何生成条形码、设置自定义尺寸并在 C# 中保存图像](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [如何在 C# 中使用 Aspose.Barcode 创建条形码图像](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}