---
category: general
date: 2026-12-03
description: 使用 Aspose.BarCode 在 C# 中读取图像中的条形码。请按照本分步指南在 .NET 中解码 Macro PDF417 条码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: zh
lastmod: 2026-12-03
og_description: 使用 Aspose.BarCode 在 C# 中读取图像条码。本指南将带您了解解码 Macro PDF417 条码的完整代码和最佳实践。
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: 使用 C# 从图像读取条形码 – 完整的 Aspose.BarCode 教程
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: 如何使用 Aspose.BarCode 在 C# 中读取图像中的条形码
url: /zh/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.BarCode 在 C# 中读取图像中的条形码

如果您需要 **在 C# 中读取图像条形码**，本教程提供了一个可直接运行的解决方案。您将学习如何加载 PNG 文件、调用 Aspose.BarCode 的 `BarCodeReader`，以及提取许多运输和库存系统依赖的 Macro PDF417 元数据。

从图像中读取条形码是物流、零售和文档管理中的常见任务。完成本指南后，您将拥有一个控制台应用程序，能够打印出每个在图像中找到的 Macro PDF417 符号的代码类型、解码文本以及 Macro 文件 ID。

## 本教程涵盖内容

* 条形码解码所需的确切 NuGet 包。  
* 如何为 **Macro PDF417** 检测配置 `BarCodeReader`。  
* 带有内联注释的逐步代码，解释每行代码的 *原因*。  
* 处理单张图像中多个条形码以及排查常见问题的技巧。  

**先决条件**

* 已安装 .NET 6.0 SDK 或更高版本。  
* 对 C# 控制台项目有基本了解。  
* 能够访问包含条形码的图像文件（例如 `ExtPDF417Meta.png`）。  

如果您已经具备上述条件，可以立即开始编写代码。

## 第一步：安装 Aspose.BarCode 包

在项目文件夹的终端中运行：

```bash
dotnet add package Aspose.BarCode
```

该包提供了后续教程中使用的 `BarCodeReader` 类和 `DecodeType` 枚举。只需安装一次，即可在整个解决方案中使用该库。

## 第二步：创建新的控制台应用程序

创建一个全新的控制台项目，以保持示例的独立性：

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

此命令会生成 `Program.cs` 和一个默认针对 .NET 6.0 的项目文件。

## 第三步：添加条形码读取代码

将 `Program.cs` 的内容替换为以下完整示例。每个区域都有注释，便于理解其用途。

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### 各部分重要性说明

* **`DecodeType.MacroPdf417`** – 若不使用此标志，读取器会将条形码当作普通 PDF417 处理，忽略宏字段。  
* **`result.Extended.Pdf417`** – `Extended` 对象暴露了特定格式的扩展信息；对于 Macro PDF417，它提供了将多个段关联在一起的文件级标识符。  
* **`using` 语句** – 确保本机资源（文件句柄、图像缓冲区）及时释放，防止长时间运行的服务出现内存泄漏。

## 第四步：构建并运行应用程序

编译项目：

```bash
dotnet build
```

运行它：

```bash
dotnet run
```

如果图像中包含有效的 Macro PDF417 符号，您应该会看到类似以下的输出：

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

如果未检测到条形码，请确认图像路径是否正确，以及条形码是否足够清晰以供光学识别。提升图像对比度或将图像转换为灰度通常能改善检测率。

## 第五步：在一张图像中处理多个条形码（可选）

某些运输标签会并排嵌入多个 Macro PDF417 符号。已有的 `foreach` 循环已经能够逐个处理结果，但您可能希望将它们收集到列表中以便后续聚合：

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

此模式让您将图像视为相关数据的容器，这是批量扫描系统中的常见场景。

## 专业技巧与常见陷阱

* **图像质量至关重要** – Aspose.BarCode 在最低 300 dpi 时表现最佳。使用图像编辑器在将图像传入读取器之前对低分辨率扫描进行放大。  
* **指定正确的 `DecodeType`** – 若要切换为标准 PDF417，请将 `DecodeType.MacroPdf417` 替换为 `DecodeType.Pdf417`。库随后会忽略宏字段。  
* **线程安全** – `BarCodeReader` 实例并非线程安全。在并行解码图像时，请为每个线程创建独立的读取器实例。  
* **许可证强制** – 免费评估模式会在解码结果中添加小水印。生产环境请使用有效的 Aspose 许可证以去除水印。  

## 结论

您现在已经掌握了如何使用 Aspose.BarCode 在 C# 中 **读取图像条形码**，并为 Macro PDF417 配置读取器，提取可读文本和宏元数据。完整的可运行代码展示了资源释放、详细日志记录以及可选的多条形码处理等最佳实践。

接下来，您可以通过更改 `DecodeType` 枚举，探索 **C# 条形码解码** 的其他类型，如 QR 码、DataMatrix 或 Code128。也可以将此逻辑集成到 ASP.NET Core API 中，为移动应用或 Web 门户提供即时条形码扫描服务。祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您在自己的项目中进一步掌握 API 功能并探索替代实现方式。每个资源都提供完整的可运行代码示例和逐步解释。

- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [How to decode PDF417 barcodes in C# and read barcode image C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Generate PDF417 barcode image with Aspose.BarCode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}