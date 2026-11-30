---
category: general
date: 2026-11-30
description: 在 C# 中创建 QR 条码并将其保存为 PNG 图像。了解如何生成 QR、生成微型 QR，以及使用 Aspose.BarCode 创建
  QR 图像。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: zh
lastmod: 2026-11-30
og_description: 在 C# 中创建 QR 条码并将其保存为 PNG 图像。请按照本分步指南学习如何生成 QR、生成微型 QR，以及创建 QR 图像。
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: 如何创建 QR 条码并导出为 PNG 图像
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: 如何创建 QR 条码并导出为 PNG 图像
url: /zh/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何创建 QR 条码并导出为 PNG 图像

如果您需要在 .NET 应用程序中 **创建 QR 条码**，本指南将向您展示 **如何生成 QR** 码、配置 **Micro QR** 版本以及 **创建 QR 图像** 文件，以便在报表、移动应用或印刷材料中使用。该方案适用于最新的 Aspose.BarCode for .NET（v23.9），仅需几行 C# 代码。

完成本教程后，您将得到一个可直接使用的 PNG 文件，其中包含编码文本 “ASPOSE” 的 Micro QR（M4）。相同的方法同样适用于任意字符串、任意 QR 版本以及任何受支持的图像格式。

## 前置条件

在编写代码之前，请确保您具备以下条件：

| 要求 | 原因 |
|------|------|
| .NET 6.0 SDK 或更高版本 | 为 C# 项目提供运行时环境。 |
| Visual Studio 2022（或任何支持 .NET 的 IDE） | 便于创建项目和调试。 |
| Aspose.BarCode for .NET NuGet 包 | 提供示例中使用的 `BarcodeGenerator` 类。 |
| 对目标文件夹的写入权限 | `qrGenerator.Save(...)` 需要此权限才能成功。 |

您可以使用以下 CLI 命令添加 NuGet 包：

```bash
dotnet add package Aspose.BarCode
```

> **专业提示：** 若在 CI/CD 流水线中使用，请锁定包版本，以避免意外的破坏性更改。

## 第一步：初始化 QR 条码生成器

第一行代码创建了一个 `BarcodeGenerator` 实例，指明要生成 QR 码（`EncodeTypes.QR`），并将要编码的负载设为字符串 `"ASPOSE"`。

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**为什么重要：**  
`EncodeTypes.QR` 告诉库使用 QR 符号。如果省略此参数，生成器将回退到默认的 Code128，生成的图像将无法作为 QR 码被扫描。

## 第二步：定义模块大小（像素尺寸）

QR 码由方形模块组成。`XDimension` 属性控制每个模块占用的像素数。将其设为 `4` 可得到 4 × 4 像素的模块，在屏幕可读性和文件大小之间取得平衡。

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**为什么重要：**  
如果模块尺寸过小（例如 1 像素），在低分辨率显示器上可能难以辨认。相反，若模块过大（例如 10 像素），会导致图像尺寸膨胀，却没有实际收益。

## 第三步：选择所需的 Micro QR 版本

Micro QR 码共有四个版本（M1‑M4）。M4 版可存储最多 35 个数字字符或 21 个字母数字字符，适合短标识符。下面的代码强制生成器使用 **Micro QR 版本 M4**。

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**为什么重要：**  
如果不显式设置版本，库会自动选择能够容纳数据的最小版本。对于需要确定布局——尤其是当您需要已知模块数量以便与其他图形对齐时——指定 `VersionM4` 能保证每次生成相同尺寸。

## 第四步：将条码保存为 PNG 图像

最后一步将生成的 QR 码写入磁盘。PNG 为无损格式，可保留扫描所需的清晰边缘。

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **重要提示：** 将 `YOUR_DIRECTORY` 替换为机器上实际存在的绝对或相对路径。如果文件夹不存在，`Save` 方法会抛出 `DirectoryNotFoundException`。

### 预期输出

程序运行后，您将在目标文件夹中看到名为 **QRVersionM4.png** 的文件。使用任意图像查看器打开，可看到一个干净的 Micro QR（M4），其编码内容为 “ASPOSE”。使用手机 QR 阅读器扫描该图像，将返回相同的文本。

![Aspose.BarCode 生成的 QR 码，显示文本 “ASPOSE”。图像已保存为 PNG 文件.](/images/qr-version-m4.png){: .center width="250"}

*图片 alt 文本（用于 SEO 与可访问性）：* **使用 Aspose.BarCode 生成的 QR 条码，演示如何创建 QR 条码并将其保存为 PNG 图像**。

## 完整可运行示例

下面是一个自包含的控制台应用程序示例，演示了上述四个步骤的完整实现。将代码复制到新的 `Program.cs` 文件，恢复 NuGet 包后运行即可。

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**完整示例说明**

* `using` 语句导入 Aspose.BarCode 命名空间。  
* 所有配置均通过 `Parameters` 属性完成，该属性聚合了条码特定的设置。  
* `Save` 方法接受两个参数：文件名（含路径）和期望的图像格式（`BarCodeImageFormat.Png`）。

运行程序后会输出：

```
QR barcode saved to QRVersionM4.png
```

并在可执行文件所在的同一文件夹中生成图像文件。

## 常见变体处理

| 场景 | 需要更改的内容 | 原因 |
|------|----------------|------|
| **不同的负载** | 将 `"ASPOSE"` 替换为任意 UTF‑8 字符串（例如 `"https://example.com"`）。 | QR 码可编码 URL、联系人信息或任意短文本。 |
| **更大的 QR 版本** | 设置 `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;`（或任意非 Micro 版本）。 | 当数据超出 Micro QR 容量时需要使用。 |
| **更高分辨率** | 将 `XDimension.Pixels` 提升至 `6` 或 `8`。 | 适用于在大幅面上打印，需要每个模块清晰可见的场景。 |
| **不同的图像格式** | 使用 `BarCodeImageFormat.Jpeg` 或 `BarCodeImageFormat.Bmp`。 | JPEG 可减小网页使用的文件大小，BMP 可能是旧系统的要求。 |
| **透明背景** | 设置 `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`。 | 使 QR 码可放置在彩色 UI 元素上而不出现白色方框。 |

### 边缘情况注意事项

* **目录权限：** 若应用在受限的服务账户下运行，请确保目标文件夹具备写入权限。  
* **Unicode 字符：** Aspose.BarCode 支持 UTF‑8，但部分旧版扫描器可能无法识别某些脚本。请使用目标硬件进行测试。  
* **版本自动选择：** 当省略 `QrVersion` 设置时，库会自动挑选最小的合适版本。这对动态数据很方便，但会导致最终图像尺寸不可预测。

## 生产代码最佳实践

1. 在将字符串赋给生成器之前 **验证输入长度**。若超出所选版本的容量，库会抛出异常。  
2. **使用 `try/catch` 包裹生成过程**，以捕获并呈现有意义的错误（如内存不足、路径无效等）。  
3. 若需要大量生成相同设置的 QR 码，**缓存生成器实例**；仅更改负载字符串即可。  
4. 完成后 **释放生成器**（它实现了 `IDisposable`），以释放本机资源：

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## 结论

现在，您已经掌握了 **创建 QR 条码**、控制其尺寸、选择 **Micro QR** 版本以及在 C# 中 **创建 QR 图像** 文件的完整流程。通过初始化、模块尺寸、版本选择和保存这四个步骤，您可以在任何需要的地方嵌入 QR 码，无论是电子邮件附件、屏幕叠加还是其他场景。

接下来，您可以进一步探索以下主题，例如 **使用不同纠错级别生成 QR** 码、在 QR 符号中嵌入徽标，或从 CSV 列表批量生成 QR 图像。所有这些都基于本指南的基础，可使用相同的 Aspose.BarCode API 实现。

欢迎尝试更大的模块、其他格式或动态数据源。如有疑问，Aspose.BarCode 文档和社区论坛提供了丰富的示例和故障排除技巧。祝编码愉快！


## 接下来您应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并在项目中探索替代实现方式。每个资源均提供完整的可运行代码示例和逐步解释。

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}