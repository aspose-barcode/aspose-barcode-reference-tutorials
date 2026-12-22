---
category: general
date: 2026-12-22
description: 学习如何在 C# 中使用完整的条码读取示例从图像读取条码，并处理 Macro PDF417 字段。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: zh
lastmod: 2026-12-22
og_description: 使用完整的条码读取器示例，用 C# 从图像读取条码。按照分步指南解码 Macro PDF417 并访问扩展字段。
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: 在 C# 中从图像读取条形码 – 完整的条形码读取示例
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: 如何使用 C# 条码读取器示例从图像读取条码
url: /zh/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 条码读取器示例从图像读取条码

如果您需要在 .NET 应用程序中**从图像读取条码**，本指南将向您展示一个可直接运行的 C# 条码读取器示例。教程结束时，您将拥有一个控制台程序，能够解码 Macro PDF417 条码，打印基本数据，并提取扩展的 Macro PDF417 字段。

从图像读取条码是库存系统、文档数字化和移动扫描应用的常见需求。此处演示的方法适用于条码库支持的任何图像文件，并可适配其他条码符号。

## 前置条件

* .NET 6 SDK 或更高版本已安装（代码同样可以在 .NET Framework 4.7.2+ 上编译）
* 一个 C# 开发环境，例如 Visual Studio 2022、Visual Studio Code 或 Rider
* **Aspose.BarCode for .NET** NuGet 包（提供 `BarCodeReader`、`DecodeType` 和 `BarCodeResult` 类）
* 包含 Macro PDF417 条码的图像文件（例如 `MacroPdf417.png`）

使用以下命令将库添加到项目中：

```bash
dotnet add package Aspose.BarCode
```

## 从图像读取条码 – 设置读取器

创建一个新的控制台项目并引用条码库。

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

打开 `Program.cs` 并添加所需的 `using` 指令：

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

这些命名空间公开了您将使用的 `BarCodeReader`、`DecodeType` 和结果类。

## 步骤 1：为 Macro PDF417 图像初始化 C# 条码读取器

创建一个指向图像文件并告知库要查找哪种符号的 `BarCodeReader` 实例。

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*为什么这很重要*：指定 `DecodeType.MacroPdf417` 将扫描限制在 Macro PDF417 格式，这可以提升性能并避免其他条码类型的误报。

## 步骤 2：解码图像中出现的所有条码

单个图像可能包含多个 Macro PDF417 符号。遍历 `ReadBarCodes()` 返回的集合以处理每一个。

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` 返回一个 `IEnumerable<BarCodeResult>`，您可以在 `using` 块内安全地枚举它。

## 步骤 3：输出基本条码信息

在循环内部，打印最常用的字段：类型名称和解码后的文本。

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` 告诉您确切的符号（例如 “MacroPdf417”），而 `CodeText` 包含条码中编码的原始数据。

## 步骤 4：访问 Macro PDF417 特定的扩展字段

Macro PDF417 添加了有助于重建多段文档的元数据。Aspose.BarCode SDK 通过 `Extended.Pdf417` 属性公开这些字段。

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*这些字段为何有用*  

* **MacroPdf417FileID** 在所有段中唯一标识逻辑文件。  
* **MacroPdf417SegmentID** 表示当前段的序号。  
* **MacroPdf417SegmentCount** 显示文件包含的段数。  
* **MacroPdf417FileName** 保存原始文件名，可用于重建。

## 完整可运行示例

下面是合并所有步骤的完整 `Program.cs` 文件。请将 `YOUR_DIRECTORY` 替换为图像的实际路径。

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索在项目中实现的其他方案。

- [c# 条码读取器教程 – 使用 GroupDocs.Barcode 步骤式读取 Macro PDF417 条码](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [如何在 C# 中使用 Aspose.BarCode 读取 Macro PDF417 条码](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [如何在 C# 中解码 PDF417 条码并读取条码图像](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}