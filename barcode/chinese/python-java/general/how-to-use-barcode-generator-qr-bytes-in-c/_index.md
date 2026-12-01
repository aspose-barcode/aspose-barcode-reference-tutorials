---
category: general
date: 2026-11-30
description: 条形码生成器 QR 字节教程展示了如何使用 Aspose.BarCode 在 C# 中对原始字节数据进行编码并自定义二维码尺寸。一步一步学习。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: zh
lastmod: 2026-11-30
og_description: 条形码生成器 QR 字节教程解释了使用 Aspose.BarCode 对原始字节进行编码以及自定义 QR 码大小。请参阅完整的 C#
  示例。
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: C# 条码生成器 QR 字节 – 完整指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: 如何在 C# 中使用条形码生成器的 QR 字节
url: /zh/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中使用 barcode generator QR bytes

如果您需要在 QR 条码中处理原始字节数据，**barcode generator QR bytes** 方法允许您精确编码您提供的内容。本教程将指导您如何从字节数组创建 QR 码，并在 C# 中**自定义 QR 码大小**。

您将学习如何准备字节负载、配置生成器、调整模块尺寸，并将结果保存为图像。本文假设您已安装 Aspose.BarCode for .NET 库，并具备 C# 语法的基本了解。

## 您需要的环境

- .NET 6.0 或更高（代码同样适用于 .NET Framework 4.6+）
- Aspose.BarCode for .NET（NuGet 包 `Aspose.BarCode`）
- 任意支持 C# 的 IDE（Visual Studio、Rider、VS Code 等）

拥有这些前提条件可确保示例代码无需额外配置即可编译。

## 如何在 C# 中使用 barcode generator QR bytes

下面是一个完整且可运行的程序，演示了 **barcode generator QR bytes** 工作流，并展示了如何**自定义 QR 码大小**。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### 每一步的解释

1. **Define raw bytes** – `rawBytes` 数组包含您希望 QR 码表示的精确字节值。使用 *bytes* 模式可确保没有字符集转换会更改数据。  
2. **Convert to a string** – Aspose.BarCode 需要 `string` 输入。`StringBuilder` 循环将每个字节强制转换为 `char` 并构建字符串，而不改变底层值。  
3. **Instantiate `BarcodeGenerator`** – 构造函数接收 `EncodeTypes.QR` 以指示 QR 条码，并传入 `dataToEncode` 字符串。  
4. **Customize QR code size** – `XDimension.Pixels` 控制每个 QR 模块占用的像素数。增大该值会使 QR 码更大，在低分辨率显示器上更易扫描。默认值为 2 像素；设置为 4 像素则整体尺寸翻倍。  
5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` 告诉生成器将输入视为原始字节，而不是尝试解释为文本或数字数据。  
6. **Add a label** – `TwoDDisplayText` 在 QR 符号下方放置可读的文字说明，可用于调试或用户界面。  
7. **Save as PNG** – `Save` 方法将 QR 码写入文件。您可以通过使用不同的 `BarCodeImageFormat` 值将格式改为 `Jpeg`、`Bmp` 或 `Svg`。

#### 预期输出

运行程序后会在项目的输出文件夹中生成名为 **QrEncodeModeBytes.png** 的文件。图像中包含一个 QR 码，扫描后会得到原始字节序列。标题 “Bytes mode” 显示在符号下方。

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="barcode generator QR bytes 示例"}

## 使用 XDimension 自定义 QR 码大小

QR 码的大小由两个因素决定：

| 因素                         | 调整方式                                 |
|--------------------------------|-----------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | 使用 `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))`（可选） |

将 `Pixels` 从默认的 **2** 提升到 **4**（如示例所示）会使 QR 矩阵的宽度和高度翻倍。如果需要 QR 码适配特定的打印区域，可在 **2** 到 **10** 之间尝试不同数值。较大的数值提升屏幕可读性，但会增大文件体积。

**技巧提示：** 当您计划将 QR 码嵌入 PDF 或打印在标签上时，请将 `Pixels` 设置为匹配目标 DPI 的数值。对于 300 DPI 打印，像素大小 **6** 或 **8** 通常能得到清晰的效果。

## 处理边缘情况和常见问题

- **如果字节数组为空怎么办？**  
  生成器会生成一个编码空字符串的 QR 码。扫描器返回无数据，这也是一种有效的结果。您可能需要在创建条码前验证输入。

- **可以将字节与文本混合吗？**  
  QR 码支持混合模式，但当您设置 `QrEncodeMode.Bytes` 时，库会将整个负载视为原始字节。若要混合，请保持模式为 `Auto`，让库自行决定。

- **如何更改纠错级别？**  
  使用 `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`（或 `Medium`、`Quartile`、`Low`）。更高的纠错级别提升对损坏的容忍度，但会降低数据容量。

- **PNG 格式是必须的吗？**  
  不是。根据下游需求，可将 `BarCodeImageFormat.Png` 替换为 `Jpeg`、`Bmp` 或 `Svg`。

## 完整源码列表

为方便起见，这里提供完整的程序代码块。将其复制到新的控制台项目中，添加 Aspose.BarCode NuGet 包后运行。

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## 结论

您现在拥有一个完整的 **barcode generator QR bytes** 解决方案，能够编码原始字节数据，并通过 `XDimension.Pixels` 属性**自定义 QR 码大小**。通过调节像素大小并可选地设置纠错级别，您可以生成满足视觉和

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本教程演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在自己的项目中探索替代实现方案。

- [如何使用 Barcode Generator .NET 编码 Aztec 字节](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [如何在 C# 中使用 Aspose 条码生成自定义条码大小](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [条码生成器教程：创建和自定义条码](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}