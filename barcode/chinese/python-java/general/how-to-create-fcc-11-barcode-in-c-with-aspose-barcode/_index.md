---
category: general
date: 2026-08-22
description: 使用 Aspose.BarCode 在 C# 中创建 FCC 11 条形码。学习逐步代码，配置尺寸，并为澳大利亚邮政生成 PNG 图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create fcc 11 barcode
- Australia Post barcode
- Aspose.BarCode C#
- FCC 59 barcode
- FCC 62 barcode
- N‑Table encoding
- C‑Table encoding
language: zh
lastmod: 2026-08-22
og_description: 使用 Aspose.BarCode 在 C# 中创建 FCC 11 条形码。请遵循本简明教程，生成澳大利亚邮政的 PNG 条形码，包括
  FCC 59 和 FCC 62 变体。
og_image_alt: Screenshot showing a generated FCC 11 barcode image
og_title: 使用 C# 创建 FCC 11 条码 – 完整的 Aspose.BarCode 指南
schemas:
- author: Aspose
  dateModified: '2026-08-22'
  description: Create FCC 11 barcode in C# using Aspose.BarCode. Learn step‑by‑step
    code, configure dimensions, and generate PNG images for Australia Post.
  headline: How to create FCC 11 barcode in C# with Aspose.BarCode
  type: TechArticle
- description: Create FCC 11 barcode in C# using Aspose.BarCode. Learn step‑by‑step
    code, configure dimensions, and generate PNG images for Australia Post.
  name: How to create FCC 11 barcode in C# with Aspose.BarCode
  steps:
  - name: 4.1 FCC 59 with N‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "590123456701234"); // FCC 59 data (prefix 59 + 13‑digit payload)'
  - name: 4.2 FCC 62 with N‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "620123456701234"); // FCC 62 data (prefix 62 + 13‑digit payload)'
  - name: 4.3 FCC 62 with C‑Table encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "6201234567ASPOSE"); // FCC 62 data with alphanumeric suffix'
  - name: 4.4 FCC 62 with Other encoding
    text: '```csharp barcodeGenerator = new BarcodeGenerator( EncodeTypes.AustraliaPost,
      "6201234567321032103210"); // Long payload for "Other" table'
  type: HowTo
tags:
- barcode
- C#
- Aspose
- AustraliaPost
title: 如何使用 Aspose.BarCode 在 C# 中创建 FCC 11 条形码
url: /zh/python-java/general/how-to-create-fcc-11-barcode-in-c-with-aspose-barcode/
---

# 如何在 C# 中使用 Aspose.BarCode 创建 FCC 11 条形码

如果您需要在 .NET 应用程序中 **创建 FCC 11 条形码**，本指南将展示所需的完整代码。您将看到如何配置条形码尺寸、选择合适的编码表，并将结果保存为 PNG 文件。

生成 Australia Post 条形码是物流、邮件系统和库存跟踪的常见需求。本教程涵盖 FCC 11 格式，并演示如何使用不同的编码表生成 FCC 59 和 FCC 62 条形码，以便您可以将相同的模式复用于其他邮政服务。

## 您需要的条件

* .NET 6.0 SDK 或更高版本已安装  
* Visual Studio 2022（或任何兼容 C# 的 IDE）  
* 有效的 **Aspose.BarCode for .NET** 许可证——社区版可用于评估  
* 对保存 PNG 文件的文件夹具有写入权限  

这些前提条件可确保代码能够编译并运行，无需额外配置。

## 第一步：安装 Aspose.BarCode NuGet 包

在项目文件夹中打开终端并运行：

```bash
dotnet add package Aspose.BarCode
```

该命令会将库的最新稳定版本添加到您的项目文件中。该包包含本教程中使用的 `BarcodeGenerator` 类。

## 第二步：定义输出文件夹

创建一个用于存放生成图像的文件夹。路径可以是绝对路径，也可以是相对于可执行文件的相对路径。

```csharp
// Step 2: Define the output folder
string outputPath = Path.Combine(Environment.CurrentDirectory, "Barcodes");
Directory.CreateDirectory(outputPath);
```

`Directory.CreateDirectory` 确保文件夹存在，防止在 `Save` 方法写入文件时出现运行时错误。

## 第三步：生成 FCC 11 条形码

FCC 11 格式是 Australia Post 邮政条形码的默认编码。以下代码创建了一个编码为数字字符串 `1101234567` 的条形码。

```csharp
// Step 3: Create a BarcodeGenerator for FCC 11
BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,      // Use the Australia Post symbology
    "1101234567");                  // Data for FCC 11

// Configure visual appearance
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;   // Width of a single module
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50; // Height of the barcode

// Save as PNG
string fcc11Path = Path.Combine(outputPath, "PostalAustraliaPostFCC11.png");
barcodeGenerator.Save(fcc11Path, BarCodeImageFormat.Png);
```

**为什么这样有效：**  
* `EncodeTypes.AustraliaPost` 告诉库使用 Australia Post 的编码规则。  
* 数据字符串 `1101234567` 符合 FCC 11 规范：前两位数字（`11`）标识格式，后面是 7 位客户参考号。  
* `XDimension` 和 `BarHeight` 控制打印条形码的尺寸，这对扫描器的可读性至关重要。  

运行程序后，您将在 `Barcodes` 文件夹中找到 `PostalAustraliaPostFCC11.png`。图像如下所示：

## 第四步：创建其他 Australia Post 条形码（可选）

虽然主要目标是 **创建 FCC 11 条形码**，但在不同的邮件类别中您常常需要 FCC 59 或 FCC 62 条形码。下面的代码复用同一个 `BarcodeGenerator` 实例，仅更改数据字符串和可选的编码表。

### 4.1 使用 N‑Table 编码的 FCC 59

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "590123456701234"); // FCC 59 data (prefix 59 + 13‑digit payload)

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;

// Use N‑Table for customer information interpretation
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.NTable;

string fcc59Path = Path.Combine(outputPath, "PostalAustraliaPostFCC59NTable.png");
barcodeGenerator.Save(fcc59Path, BarCodeImageFormat.Png);
```

### 4.2 使用 N‑Table 编码的 FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "620123456701234"); // FCC 62 data (prefix 62 + 13‑digit payload)

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.NTable;

string fcc62NPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62NTable.png");
barcodeGenerator.Save(fcc62NPath, BarCodeImageFormat.Png);
```

### 4.3 使用 C‑Table 编码的 FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "6201234567ASPOSE"); // FCC 62 data with alphanumeric suffix

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.CTable;

string fcc62CPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62CTable.png");
barcodeGenerator.Save(fcc62CPath, BarCodeImageFormat.Png);
```

### 4.4 使用其他编码的 FCC 62

```csharp
barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.AustraliaPost,
    "6201234567321032103210"); // Long payload for "Other" table

barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 4;
barcodeGenerator.Parameters.Barcode.BarHeight.Pixels = 50;
barcodeGenerator.Parameters.Barcode.AustralianPost.AustralianPostEncodingTable =
    CustomerInformationInterpretingType.Other;

string fcc62OtherPath = Path.Combine(outputPath, "PostalAustraliaPostFCC62OtherTable.png");
barcodeGenerator.Save(fcc62OtherPath, BarCodeImageFormat.Png);
```

所有四个图像都保存在同一文件夹中，便于并排比较视觉差异。

## 第五步：了解编码表

Australia Post 定义了三种编码表：

* **N‑Table** – 解释数字客户信息。当负载仅包含数字时使用。  
* **C‑Table** – 支持字母数字字符，适用于包含字母的参考编号。  
* **Other** – 用于自定义或扩展数据格式的备用选项。

选择正确的表可确保条形码扫描器准确解码信息。如果省略 `AustralianPostEncodingTable` 属性，库默认使用 N‑Table，这可能会截断非数字字符。

## 提示、边缘情况和常见陷阱

| Situation | Recommended approach |
|-----------|----------------------|
| 数据字符串长度短于要求 | 在数字部分前填充零，以满足 FCC 规范。 |
| 打印时条形码模糊 | 将 `XDimension` 增加到 5 或 6 像素，并检查打印机的 DPI 设置。 |
| 扫描仪返回 “invalid format” | 确认使用的编码表（N‑Table、C‑Table、Other）与数据负载匹配。 |
| 在没有 GUI 的 Linux 上运行 | 确保已引用 `System.Drawing.Common` 包，或使用 `Save` 方法并指定 `BarCodeImageFormat.Png`，该方式不需要显示上下文。 |
| 需要不同的图像格式 | 将 `BarCodeImageFormat.Png` 替换为 `BarCodeImageFormat.Jpeg` 或 `BarCodeImageFormat.Tiff`（根据需要）。 |

这些实用技巧来源于实际邮政条形码解决方案的部署经验。

## 完整可运行示例

下面是一个独立的程序，您可以将其复制到新的控制台项目（`dotnet new console`）中，无需修改即可运行。

## 接下来您应该学习什么？

以下教程涵盖与本指南演示的技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方案。

- [如何在 Java 中生成条形码 – Australia Post 条形码（使用 Aspose）](/barcode/english/java/barcode-configuration/generating-australia-post-barcode/)
- [使用 Aspose.BarCode 创建一维 Databar GS1 编码](/barcode/english/net/one-dimensional-barcode-types/one-dimensional-databar-gs1-encoding/)
- [如何在 .NET 中为 Code 16K 创建条形码安静区（使用 Aspose.BarCode）](/barcode/english/net/code-16k-encoding/code-16k-quiet-zone-settings/)
