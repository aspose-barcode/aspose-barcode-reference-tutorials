---
category: general
date: 2026-11-30
description: 学习如何在 C# 中创建 QR 条码、生成 QR 码图像并启用 ECI 编码。一步步指南，附完整源代码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: zh
lastmod: 2026-11-30
og_description: 使用本完整教程在 C# 中创建 QR 条码。学习如何生成 QR 码图像、启用 ECI 编码并导出结果。
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: 在 C# 中创建 QR 条码 – 完整的生成和导出图像指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: 如何在 C# 中创建 QR 条码并导出为图像
url: /zh/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中创建 QR 条码并导出为图像

如果您需要为营销活动、库存系统或身份验证流程 **创建 QR 条码**，本指南将一步步演示完整操作。我们将生成 QR 码图像、为 UTF‑8 字符启用 ECI，并将结果导出为 PNG 文件——全部使用 Aspose.BarCode 库中的 **BarcodeGenerator** 类。

完成本教程后，您将拥有一个可直接运行的 C# 程序，生成的清晰 QR 图像可嵌入网页、打印在标签上或通过电子邮件发送。步骤中还会说明 **如何启用 ECI**，这是当 QR 内容包含非 ASCII 文本时的常见需求。

## 前置条件

开始之前，请确保您已具备：

* .NET 6.0 或更高版本（代码同样适用于 .NET Framework 4.7+）
* Visual Studio 2022 或任意 C# IDE
* **Aspose.BarCode for .NET** NuGet 包（`Install-Package Aspose.BarCode`）

无需额外配置；库会自动处理 QR 编码。

## 第一步：创建 QR 条码生成器 – **create qr barcode** 的核心

首先实例化 `BarcodeGenerator`，使用 `EncodeTypes.QR` 类型并传入要编码的文本。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*为什么要这一步？*  
`BarcodeGenerator` 是所有条码创建任务的入口。通过传入 `EncodeTypes.QR`，您告诉库构建 QR 矩阵，第二个参数则提供负载。这正是 **create QR barcode** 的关键环节。

## 第二步：设置模块大小 – 在 **generate QR code image** 时提升可读性

QR 码由称为模块的微小方块组成。调整像素尺寸（`XDimension.Pixels`）即可控制每个模块在最终图像中的大小。

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

每个模块设为 `4` 像素时，典型的短负载会得到约 200 × 200 像素的图像，兼顾文件大小与扫描可靠性。若需更大打印可增大该值，若用于紧凑屏幕显示则可降低。

## 第三步：启用 ECI 编码 – 回答 **how to enable eci**

ECI（Extended Channel Interpretation）告诉 QR 扫描器数据使用的字符集，例如 UTF‑8。当负载包含重音字符、表情符号或任何非 ASCII 符号时，这一点尤为重要。

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*为什么要启用 ECI？*  
如果不启用 ECI，QR 阅读器会默认使用 ISO‑8859‑1，导致多语言文本出现乱码。将 `QrEncodeMode` 设置为 `ECIEncoding` 并选择 `UTF8`，即可确保编码字节与原始字符串一致。

## 第四步：保存 QR 码图像 – 完成 **how to export qr** 的最后一步

配置完生成器后，只需调用 `Save`。该方法接受文件路径和图像格式枚举。

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

PNG 格式能够保留锐利的边缘，扫描器更易识别。文件 `QrEncodeModeECIEncoding.png` 将出现在项目的输出文件夹（通常是 `bin\Debug\net6.0`）。

## 完整示例 – 从 **create qr barcode** 到可直接使用的图像

将所有步骤组合在一起，下面是完整的、独立运行的程序：

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### 预期输出

运行程序后会生成 `UnicodeQr.png`。打开文件可看到标准的 QR 矩阵，使用智能手机扫描后解码为：

```
Пример текста с Unicode 🚀
```

因为我们 **启用了 ECI**，扫描器能够正确显示西里尔字母和火箭表情符号。

## 如何以不同格式生成 QR 码图像

如果需要 JPEG、BMP 或 SVG 而非 PNG，只需更改 `BarCodeImageFormat` 参数：

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

所有格式均保留相同的编码设置，因此 **how to generate QR** 在不同图像类型之间保持一致。

## 如何为 Web 应用导出 QR

Web API 常将 QR 图像作为字节数组返回。可以将前面的代码改写如下：

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

此代码片段回答了 **how to export QR**，无需触及文件系统即可在服务器端端点返回图像。

## 常见陷阱与最佳实践

| 问题 | 产生原因 | 解决方案 |
|------|----------|----------|
| 扫描器返回乱码 | 负载包含 Unicode 时未启用 ECI | 设置 `QrEncodeMode = ECIEncoding` 并 `QrECIEncoding = UTF8` |
| 缩放后图像模糊 | `XDimension.Pixels` 值过低 | 在保存前增大像素尺寸（如 `6` 或 `8`） |
| 文件路径抛出 `UnauthorizedAccessException` | 写入了应用不可写的目录 | 使用相对路径或 `%TEMP%` 文件夹 |
| PNG 文件体积过大 | 模块尺寸过大且未压缩 | 使用 `BarCodeImageFormat.Jpeg` 进行有损压缩，或降低 `XDimension` |

### 专业提示

当您 **create QR barcode** 用于实体介质打印时，建议生成矢量格式（`Svg`），让打印机自行栅格化。矢量图像可无限放大而不失真，确保 QR 在任何尺寸下均可被扫描。

## 后续步骤

* **使用自定义颜色生成 QR 码图像**（`generator.Parameters.Barcode.ForeColor = Color.Blue;`）。
* 使用 `generator.Parameters.Barcode.QR.QrLogo` 在 QR 中心添加徽标。
* 使用相同的 `BarcodeGenerator` 类探索其他条码类型（DataMatrix、PDF417）。

通过掌握 **create QR barcode**、**generate QR code image**、**how to enable ECI** 与 **how to export QR**，您可以在任何 .NET 应用中嵌入强大且支持多语言的 QR 条码。

---


## 接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并在项目中尝试替代实现方式，每篇资源均提供完整可运行的代码示例和逐步解释。

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}