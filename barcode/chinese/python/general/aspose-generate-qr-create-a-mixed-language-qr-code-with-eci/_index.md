---
category: general
date: 2026-12-03
description: Aspose 在 Python 中生成支持 ECI 的二维码——学习如何添加 ECI 并从包含混合语言文本的字符串生成二维码条码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: zh
lastmod: 2026-12-03
og_description: Aspose 在 Python 中生成带 ECI 的二维码。本指南展示如何添加 ECI、从字符串创建二维码条码以及处理混合语言数据。
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose 生成 QR – 在 Python 中使用 ECI 的混合语言 QR
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: Aspose 生成 QR：使用 Python 创建带 ECI 的混合语言二维码
url: /zh/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose 生成 QR：在 Python 中使用 ECI 创建混合语言 QR 码

如果您需要生成包含多种语言的 **aspose generate qr** 图像，本指南将向您展示如何仅用几行 Python 代码实现。您将学习如何添加 ECI（扩展通道标识符）段，组合普通文本和编码文本，最终生成一个能够显示英文和俄文字符的 QR 条码字符串。

生成包含混合语言数据的 QR 码是国际运输标签、多语言营销材料或任何需要在单个符号中嵌入 Unicode 文本的应用的常见需求。完成本教程后，您将拥有一个完整的脚本，能够创建支持 ECI 的 QR 码，并且了解每一步的意义。

## 前置条件

在开始之前，请确保您具备：

- 已安装 Python 3.8 或更高版本。
- 有效的 **Aspose.BarCode for Python via .NET** 许可证（免费评估版可用于学习）。
- 在虚拟环境中执行 `pip install aspose.barcode`。
- 对 QR 码标准有基本了解（可选，但有帮助）。

> **专业提示：** 保持 Aspose 版本为最新；截至 2026 年 12 月的最新发布已包含针对 ECI 处理的错误修复。

## 第一步：导入所需的 Aspose 命名空间

在 **aspose generate qr** 时，首先要导入条码生成类。只导入所需内容可以保持脚本轻量。

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` 提供实际渲染符号的 `BarcodeGenerator` 类。
- `ExtCodetextBuilder` 让您构建 **qr code with eci** 段，这是混合语言数据所必需的。

## 第二步：构建扩展代码文本

一个 **qr barcode from string** 可以包含普通文本、ECI 编码文本，或两者的组合。`ExtCodetextBuilder` 抽象了 QR 规范所需的底层语法。

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### 为什么使用 `add_eci_codetext`？

**how to add eci** 步骤至关重要，因为 QR 码默认使用 ISO‑8859‑1 编码。通过指定 ECI 26，您告诉解码器后续字节采用 UTF‑8，从而正确解释诸如 “Привет” 之类的字符。跳过此步骤会导致大多数扫描器出现乱码。

## 第三步：获取合并后的扩展代码文本

构建器拥有普通段和 ECI 段后，您提取出生成器可以使用的单一字符串。

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

打印的值类似于：

```
Extended codetext: HELLO[ECI26] – Привет
```

方括号部分是 ECI 段的内部表示，您以后无需手动操作它。

## 第四步：使用 Aspose 生成 QR 条码

现在您已经拥有 **qr barcode from string**，将其传递给 `BarcodeGenerator`。同时指定编码类型（`QR`），并可选设置图像尺寸或错误纠正级别。

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### 代码功能说明

- `EncodeTypes.QR` 告诉 Aspose 使用 QR 符号。
- `error_correction = H` 最大化冗余，在 QR 包含多语言数据时很有帮助。
- `save` 方法写入 PNG 文件，您可以在任何图像查看器中打开。

## 第五步：验证结果

使用智能手机扫描器或支持 ECI 的在线 QR 解码器（例如 ZXing 的在线演示）打开 `qr_extended.png`。您应该看到：

```
HELLO – Привет
```

英文单词 **HELLO** 与俄文问候 **Привет** 均正确显示，确认 **qr code with eci** 已成功生成。

## 常见问题及解决方案

| 问题 | 原因 | 解决方案 |
|-------|-------|-----|
| 俄文乱码 | 缺少或错误的 ECI 值 | 使用 `add_eci_codetext(26, ...)` 以使用 UTF‑8 |
| 扫描仪无法读取代码 | 错误纠正级别过低 | 将 `error_correction` 设置为 `Q` 或 `H` |
| 文件未保存 | 目录不存在 | 在保存之前创建目标文件夹（`os.makedirs("output", exist_ok=True)`） |
| Aspose 导入错误 | 包版本不正确 | 使用 `pip install --upgrade aspose.barcode` 升级 |

## 扩展示例

您可以通过重复调用 `add_eci_codetext` 来添加更多语言段：

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

每次调用都会追加另一个 ECI 段，使您能够创建真正的 **mixed language qr**，在单个符号中同时包含英文、俄文、日文和中文。

## 完整脚本，快速复制粘贴

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

使用 `python generate_qr.py` 运行脚本。输出图像将位于 `output` 文件夹中。

## 结论

您现在已经掌握了如何生成结合普通段和 ECI 编码段的 **aspose generate qr** 码，从而实现包含混合语言内容的 **qr barcode from string**。通过使用 `ExtCodetextBuilder` 和 `add_eci_codetext` 方法，您可以可靠地为任何 Unicode 文本创建 **qr code with eci**。

接下来，探索 Aspose 的其他功能，如自定义颜色、徽标嵌入或从 CSV 数据批量生成 QR 码。这些主题自然延伸了本指南的概念，帮助您在生产环境中构建稳健的多语言条码解决方案。

---


## 接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，构建在本教程演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能，并在自己的项目中探索替代实现方式。

- [如何使用 Aspose.Barcode 在 Python 中生成 QR 码图像 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [使用 extcodetextbuilder aspose：生成带混合 ECI 文本的 QR 码](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [如何使用 Aspose.Barcode Python 生成带 ECI 的条码](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}