---
category: general
date: 2026-12-30
description: 使用 C# 条码读取器示例解码宏 PDF417 条码，展示如何从图像中提取所有宏 PDF417 字段。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: zh
lastmod: 2026-12-30
og_description: 使用 C# 条码读取器示例解码宏 PDF417 条码。按照分步指南读取图像中的所有宏 PDF417 元数据。
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: 使用 C# 解码宏 PDF417 条码 – 完整读取器示例
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: 使用 C# 条码读取器示例解码宏 PDF417 条码
url: /zh/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# 使用 C# 条码读取器示例解码宏 PDF417 条码

如果您需要在 .NET 应用程序中**解码宏 PDF417 条码**，本教程将向您展示一个完整的、可直接运行的 C# 条码读取器示例。您将看到如何配置读取器、遍历检测到的符号，并提取每个扩展的 Macro PDF417 属性，如文件 ID、段 ID、校验和和时间戳。

在扫描运单、登机牌或任何将大容量数据分割到多个符号的文档时，读取宏 PDF417 数据是常见需求。本指南涵盖完整的工作流，帮助您将该解决方案集成到销售点系统、移动扫描应用或后台批处理程序中。

![C# 中解码宏 PDF417 条码的过程](placeholder.png "C# 中解码宏 PDF417 条码的过程")

## 前置条件

* .NET 6.0 SDK 或更高版本（代码同样适用于 .NET Framework 4.7+）
* 一个 C# IDE（Visual Studio、Rider 或带有 C# 扩展的 VS Code）
* **GroupDocs.Barcode** NuGet 包，提供 `BarCodeReader`、`DecodeType` 和 `Extended.Pdf417` 属性组
* 包含 Macro PDF417 条码的图像文件（示例使用 `ExtPDF417Meta.png`）

> **专业提示：** 如果没有示例图像，可使用免费的在线 Macro PDF417 生成器生成并保存为 PNG。

## 步骤 1：安装条码库

在项目文件夹中打开终端并运行：

```bash
dotnet add package GroupDocs.Barcode
```

该包会添加 `BarCodeReader` 类、`DecodeType` 枚举以及公开 `Extended.Pdf417` 宏字段的 `BarCodeResult` 对象。

## 步骤 2：创建新的控制台项目

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

这会创建一个 `Program.cs` 文件，您将在其中放置演示代码。

## 步骤 3：添加图像路径并初始化读取器

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### 为什么这样可行

* **`DecodeType.MacroPdf417`** 告诉库去查找宏变体，该变体在常规 PDF417 负载之外包含额外的元数据。  
* **`result.Extended.Pdf417`** 公开了 ISO/IEC 15438 标准为宏符号定义的额外字段。直接访问这些字段可免去手动解析的需求。

## 步骤 4：构建并运行示例

```bash
dotnet run
```

您应该会看到类似以下的输出（数值取决于源图像）：

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

控制台会同时打印可读的负载 (`CodeText`) 和每个 **Macro PDF417 扩展属性**。您现在可以将这些值存入数据库、验证校验和，或重新组合拆分的文件。

## C# 条码读取器示例：处理多个符号

在实际场景中，单张图像可能包含多个 Macro PDF417 符号（例如，多页文档）。相同的 `foreach` 循环已经遍历每个符号，但您可能希望按 `MacroPdf417FileId` 将它们分组，以重建原始数据。

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**说明**

* 字典使用段 ID 作为键，确保正确的顺序。  
* `OrderBy` 确保段按照条码规范定义的顺序进行拼接。  
* 这种模式是重建跨多个 Macro PDF417 符号拆分的大消息的推荐方法。

## 常见陷阱及规避方法

| 问题 | 原因 | 解决方案 |
|-------|----------------|-----|
| **未返回结果** | 图像太模糊或 `DecodeType` 设置为 `Pdf417` 而非 `MacroPdf417`。 | 确保传入 `DecodeType.MacroPdf417` 并提供高分辨率图像（≥300 dpi）。 |
| **扩展属性为 null** | 库版本早于宏特定扩展。 | 升级到最新的 GroupDocs.Barcode 包。 |
| **段顺序不正确** | 依赖 `ReadBarCodes()` 的返回顺序而不是段 ID。 | 使用段 ID（`MacroPdf417SegmentId`）进行排序，如上所示。 |
| **校验和不匹配** | 条码损坏或纠错级别不匹配。 | 将 `MacroPdf417Checksum` 与计算得到的校验和进行验证；若不匹配，请重新扫描图像。 |

## 扩展示例

您可以在一次调用中将宏读取器与其他解码类型组合使用：

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

当标签同时包含用于快速访问 URL 的 QR 码和用于批量数据的 Macro PDF417 区块时，这非常方便。它还演示了如何在 C# 中**读取条码**，跨多种符号类型而无需创建单独的读取器。

## 结论

## 接下来应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本指南演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在自己的项目中探索替代实现方案。

- [c# 条码读取器教程 – 使用 GroupDocs.Barcode 步骤式读取 Macro PDF417 条码](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [使用 Macro PDF417 生成 C# 条码 – 完整示例](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [如何在 C# 中使用 Aspose.BarCode 读取宏 PDF417 条码](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)