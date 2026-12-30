---
category: general
date: 2026-12-30
description: 快速在 Python 中创建条形码图像。了解如何使用 Python 条形码生成器生成条形码并将其保存为 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- python barcode generator
- Databar Expanded Stacked Python
- barcode layout rows columns
language: zh
lastmod: 2026-12-30
og_description: 使用本完整教程在 Python 中创建条形码图像。学习如何生成条形码、配置行列并保存为 PNG。
og_image_alt: Generated Databar Expanded Stacked barcode saved as a PNG image
og_title: 在 Python 中创建条形码图像 – 步骤指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly. Learn how to generate barcode
    with a Python barcode generator and save it as PNG.
  headline: Create barcode image in Python using a barcode generator
  type: TechArticle
tags:
- barcode
- python
- image generation
title: 使用条形码生成器在 Python 中创建条形码图像
url: /zh/python-java/general/create-barcode-image-in-python-using-a-barcode-generator/
---

# 使用条形码生成器在 Python 中创建条形码图像

如果您需要在 Python 中**创建条形码图像**，本指南将展示完整步骤。您将看到如何使用 Python 条形码生成器**生成条形码**、配置布局，并将结果写入 PNG 文件。

在构建库存系统、票务平台或任何需要机器可读标识符的应用时，生成条形码是常见需求。在本教程中，您将学习：

* 安装所需库。
* 为 Databar Expanded Stacked 符号初始化条形码生成器。
* 设置 3 行 × 5 列的自定义布局。
* 将最终的**条形码图像**保存为 PNG 文件。

不需要任何该库的先前经验——只需一个可用的 Python 3 环境。

## 安装并导入所需库

在编写任何代码之前，先添加提供 `BarcodeGenerator` 的库。最流行的选择是 **Aspose.BarCode for Python via .NET**（下面的示例使用 `aspose.barcode` 包）。使用 `pip` 安装：

```bash
pip install aspose-barcode
```

现在导入您需要的符号：

```python
# Import the core classes from the Aspose.BarCode package
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

*导入原因*：`BarcodeGenerator` 用于创建条形码对象，`EncodeTypes` 选择符号类型，`BarCodeImageFormat` 告诉库以哪种图像格式写入。

## 使用 Python 条形码生成器创建条形码图像

第一步是使用所需的符号和要编码的文本实例化生成器。在本例中我们使用 **Databar Expanded Stacked** 类型，它非常适合较长的数字字符串。

```python
# Step 1: Create a barcode generator for the Databar Expanded Stacked symbology
barcode_generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

`EncodeTypes.DatabarExpandedStacked` 常量指示引擎生成一个堆叠条形码，能够容纳比普通线性条形码更多的数据。第二个参数是将被编码的可读文本。

## 调整条形码布局的行数和列数

堆叠条形码可以以网格形式排列。控制行数和列数可以让您将图像适配到标签或 UI 组件的特定空间。

```python
# Step 2: Configure the barcode layout – 3 rows and 5 columns
barcode_generator.parameters.barcode.data_bar.rows = 3
barcode_generator.parameters.barcode.data_bar.columns = 5
```

将 `rows = 3` 和 `columns = 5` 设置为 3 × 5 的子条矩阵。如果需要不同的形状，只需更改这两个属性。库会验证组合，如果布局不受支持，会抛出信息丰富的异常。

## 将条形码保存为 PNG 图像

最后，将生成的图像写入磁盘。PNG 是无损且广泛支持的格式，非常适合后续处理（例如嵌入 PDF 或通过 HTTP 发送）。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

脚本执行完毕后，您将在指定文件夹中看到名为 `DatabarExpandedRows3Cols5.png` 的文件。打开该文件即可看到清晰、高对比度的条形码，随时可供扫描。

### 预期输出

运行完整脚本后，控制台会输出类似以下内容的行：

```
Barcode image saved to YOUR_DIRECTORY/DatabarExpandedRows3Cols5.png
```

PNG 文件的示意图如下（概念性展示）：

```
+---------------------------------------------------+
| █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ █ |
| █           Databar Expanded Stacked long       █ |
+---------------------------------------------------+
```

具体像素尺寸取决于库的默认 DPI（通常为 300 dpi）。如果需要更小的文件，可通过 `barcode_generator.save(..., resolution=200)` 更改 DPI。

## 使用其他符号生成条形码

相同的模式适用于 Aspose.BarCode 支持的任何符号。将 `EncodeTypes.DatabarExpandedStacked` 替换为其他常量，例如 `EncodeTypes.QR`（用于二维码）或 `EncodeTypes.Code128`（用于经典线性条形码）。

```python
# Example: generate a QR code instead
qr_generator = BarcodeGenerator(EncodeTypes.QR, "https://example.com")
qr_generator.save("qr_example.png", BarCodeImageFormat.PNG)
```

**提示**：切换符号时，布局属性（`rows`、`columns`）可能不适用。请始终查阅 API 文档以了解所选类型的具体要求。

## 常见问题及排查

| 症状 | 可能原因 | 解决办法 |
|--------|--------------|-----|
| `AttributeError: 'BarcodeGenerator' object has no attribute 'parameters'` | 使用了过时版本的 `aspose-barcode`。 | 使用 `pip install --upgrade aspose-barcode` 升级。 |
| 保存的图像为空白或全白 | 文本字符串超出所选符号的容量。 | 缩短数据或选择容量更大的符号（例如 `DatabarExpandedStacked`）。 |
| PNG 文件体积过大 | 默认 DPI 为 300。 | 在 `save()` 时传入更低的 `resolution` 参数（如 `resolution=150`）。 |
| 扫描器无法读取条形码 | 对比度对扫描设备来说太低。 | 确保背景为白色、前景为黑色，避免使用抗锯齿设置。 |

提前解决这些问题，可在将条形码创建集成到更大工作流时节省时间。

## 后续步骤与相关主题

现在您已经能够以编程方式**创建条形码图像**，可以进一步：

* **在 PDF 报告中嵌入 PNG** —— 参见我们的《如何使用 Python 将图像添加到 PDF》指南。  
* **在 Flask API 中实时生成条形码** —— 学习如何将 PNG 作为 HTTP 响应返回。  
* **批量处理 CSV 中的产品代码列表** —— 循环遍历行，对每个条目调用相同的生成器。

所有这些扩展都使用您刚学到的核心模式：实例化生成器、配置参数、保存结果。

--- 

*现在您已经掌握了如何使用专用条形码生成器在 Python 中**生成条形码**图像。尝试不同的行/列设置，探索其他符号，并将代码集成到自己的应用中吧。*

## 接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索替代实现方式：

- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Generate QR barcode and save image with Python](/barcode/english/python/general/generate-qr-barcode-and-save-image-with-python/)
- [How to generate barcode with Python, set columns and rows](/barcode/english/python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/)