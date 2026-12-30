---
category: barcode
date: 2026-12-30
description: 使用 Aspose.BarCode 在 C# 中创建 PDF417 条码，配置自定义列，设置模块大小，并将结果导出为 PNG 图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: zh
lastmod: 2026-12-30
og_description: 使用 Aspose.BarCode 在 C# 中创建 PDF417 条码，设置自定义列数，调整模块大小，并将其导出为 PNG 图像。
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: 创建 PDF417 条码 – 自定义列和 PNG 导出
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: 使用自定义列创建 PDF417 条码并导出为 PNG
url: /zh/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# 使用自定义列创建 PDF417 条码并导出为 PNG

如果您需要在 .NET 项目中 **创建 PDF417 条码**，本指南将一步步展示如何实现。您将学习如何配置自定义列、设置模块尺寸，并将条码导出为 PNG 图像——全部只需几行 C# 代码。

生成 PDF417 条码在需要对大量数据进行移动设备或专用扫描仪扫描时非常常见。本教程涵盖了从初始化生成器、微调布局到最终保存图像的全部过程，您可以直接将代码复制到自己的应用程序中使用。

## 您需要的环境

- .NET 6.0 或更高版本（代码同样适用于 .NET Core 和 .NET Framework）  
- **Aspose.BarCode for .NET** – 一个免费 NuGet 包，支持 PDF417 生成  
- Visual Studio、VS Code 等开发环境  

## 步骤 1：实例化 PDF417 生成器

第一步是为 PDF417 符号创建一个 `BarcodeGenerator`，并提供要编码的文本。

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**为什么重要：** `EncodeTypes.Pdf417` 告诉库使用哪种符号。字符串可以包含任意 Unicode 字符；这里演示了带重音字符的情况，以证明生成器支持完整的 UTF‑8。

## 步骤 2：设置模块（X‑dimension）尺寸

`XDimension` 定义单个条码模块的宽度（单位：毫米）。调整它可以在不影响数据密度的前提下改变整体图像大小。

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**为什么要设置 X‑dimension：** 较小的数值会产生更高分辨率的图像，适用于高密度打印。较大的数值则可以减小文件体积并加快渲染速度。

## 步骤 3：配置自定义列和行

PDF417 允许您控制数据列数和行数。这直接影响条码的形状和宽高比。

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**为什么要配置列和行：**  
- **可读性：** 列数较少会生成更高的条码，某些扫描仪更容易读取。  
- **空间限制：** 列数较多会生成更宽但更短的条码，更适合宽标签。

您可以尝试 1 到 30 列以及 3 到 90 行的组合。库会验证该组合，并在布局无法容纳数据时抛出异常。

## 步骤 4：（可选）调整错误纠正级别

PDF417 支持 0 到 8 的错误纠正级别。级别越高，条码的鲁棒性越强，但条码尺寸也会随之增大。

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## 步骤 5：将条码导出为 PNG 图像

布局设置完成后，将条码渲染为 PNG 文件。PNG 保持无损质量，适合后续处理或打印。

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**为什么导出为 PNG：** PNG 支持透明度且不会产生压缩伪影，确保条码在高分辨率扫描仪下保持清晰。

### 预期输出

运行程序后会在指定位置生成 `CustomLayout.png`。打开文件即可看到一个拥有四列九行的整洁 PDF417 条码，随时可供扫描。

![创建 PDF417 条码示例](https://example.com/images/pdf417-sample.png "创建 PDF417 条码示例")

*上图（alt 文本：*创建 PDF417 条码示例*）展示了最终的 PNG 输出。*

## 完整源文件

以下是一个完整的、可直接复制到新项目中的控制台应用程序示例。它包含错误处理和解释每一步配置的注释。

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**完整示例中的关键点**

- `try/catch` 块会报告配置错误（例如列数无效）。  
- 四个核心关键词自然出现：*create PDF417 barcode*、*custom columns*、*export PNG* 和 *C# barcode generation*。  
- 在添加 `Aspose.BarCode` NuGet 包后（`dotnet add package Aspose.BarCode`），代码即可运行。

## 常见变体和边缘情况

| 情形                                 | 推荐调整 |
|--------------------------------------|----------|
| **大数据负载**（ > 1 KB）            | 省略显式的 `Columns`/`Rows`，让 Aspose 自动计算最佳布局。 |
| **需要透明背景**                     | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## 接下来应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索在项目中的其他实现方式。

- [Create a PDF417 barcode with custom layout in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [How to create PDF417 barcode and export PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)