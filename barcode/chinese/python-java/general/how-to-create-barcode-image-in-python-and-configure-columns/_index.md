---
category: general
date: 2026-12-30
description: 在 Python 中快速创建条形码图像——生成带自定义列的 Databar Expanded Stacked 条码，添加文字，并学习如何将条码保存为
  PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: zh
lastmod: 2026-12-30
og_description: 使用本教程在 Python 中创建条形码图像。学习生成带文本的条形码，配置列，并将条形码保存为 PNG。
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: 使用 Python 创建条形码图像 – 步骤指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: 如何在 Python 中创建条形码图像并配置列
url: /zh/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# 如何在 Python 中创建条形码图像并配置列

如果您需要从 Python 代码 **创建条形码图像** 文件，本指南将准确展示操作方法。我们将生成一个包含自定义文本的 Databar Expanded Stacked 条形码，配置列数，然后将结果保存为 PNG 文件。  

许多开发者想了解如何 **生成带文本的条形码**，同时控制布局细节，例如列数。本教程解答此问题并提供一个可直接运行的示例。

您将逐步完成所有步骤，从安装所需库到自定义条形码参数，最后将图像写入磁盘。无需外部文档——只需复制代码、运行，即可获得可嵌入报告、标签或网页的条形码图像。

## 前提条件

* 已安装 Python 3.8+。
* 能访问 `python-barcode` 包或任何提供 `BarcodeGenerator` 类的条形码 SDK（示例使用了一个假设的 `aspose.barcode` 风格 API，但概念适用于大多数库）。
* 对您打算保存图像的目录拥有写入权限。

如果您尚未安装该库，请运行：

```bash
pip install aspose-barcode
```

> **专业提示：** 使用虚拟环境（`python -m venv venv`）来保持依赖隔离。

## 步骤 1：导入条形码类并创建生成器

要 **创建条形码图像** 文件，您首先必须实例化一个生成器对象，并指定所需的符号系统和要编码的文本。

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*此步骤的重要性*：`BarcodeGenerator` 将条形码类型（`EncodeTypes.DatabarExpandedStacked`）与可读文本关联起来。如果省略文本参数，生成的图像将为空或包含默认数据，这将违背 **生成带文本的条形码** 的目的。

## 步骤 2：如何为条形码配置列数

默认情况下，Databar Expanded Stacked 格式使用单列。要调整视觉密度，您可以在 `data_bar` 参数组上设置 `columns` 属性。

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### 理解列设置

* **它的作用**：增加列数会将编码数据分布在更多的垂直切片上，使条形码更宽，但在放大打印时更易于扫描仪读取。
* **使用时机**：如果您的标签有足够的水平空间或需要更高的扫描可靠性，建议配置列数。
* **边缘情况**：将 `columns` 设置为超出允许范围的值（通常为 1‑4）会抛出异常。若值来源于用户输入，请始终进行验证。

## 步骤 3：如何将条形码保存为图像文件

现在生成器已完全配置，您可以将 **条形码** 输出保存为 PNG 文件（或任何支持的格式）。`save` 方法接受目标路径和图像格式枚举。

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*此操作的重要性*：`save` 操作将光栅表示写入磁盘，使您能够将文件嵌入 PDF、HTML 页面或直接打印。使用 `BarCodeImageFormat.PNG` 可确保无损压缩和广泛兼容性。

### 预期输出

运行上述三个步骤会生成名为 `DatabarExpandedCols4.png` 的文件。打开该文件会显示一张 **条形码图像**，其外观类似下图所示：

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Python 生成的带 4 列的 Databar Expanded Stacked 条形码，已保存为 PNG"}

图像在条形码下方包含编码文本 “Databar Expanded Stacked long”，确认我们成功 **生成了带文本的条形码**。

## 完整、可运行的示例

将所有内容整合在一起，下面是一个可自行复制粘贴到 `create_barcode.py` 并执行的独立脚本：

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

运行此脚本会生成前面描述的相同 PNG 文件。您可以随意更改 `columns` 值、`EncodeTypes` 枚举或文本字符串，以满足自己的使用场景。

## 常见问题与故障排除

| 问题 | 答案 |
|----------|--------|
| **我可以生成其他条形码类型吗？** | 可以。将 `EncodeTypes.DatabarExpandedStacked` 替换为任何受支持的枚举值，例如 `EncodeTypes.Code128` 或 `EncodeTypes.QR`。 |
| **如果目录不存在怎么办？** | `save` 方法会抛出 `FileNotFoundError`。请先创建目录（`os.makedirs(output_dir, exist_ok=True)`）。 |
| **如何更改图像格式？** | 传入不同的 `BarCodeImageFormat` 值，例如 `BarCodeImageFormat.JPEG` 或 `BarCodeImageFormat.BMP`。 |
| **有没有办法设置图像分辨率？** | 有。在调用 `save` 之前调整 `generator.parameters.image.resolution`。 |
| **如果需要将条形码嵌入 PDF 中怎么办？** | 首先生成 PNG，然后使用 PDF 库（如 `reportlab`）插入图像。 |

## 生产环境使用技巧

* **验证输入** – 始终对传递给生成器的文本进行清理，以防止来源于用户的注入攻击。
* **缓存生成的图像** – 如果同一条形码被重复请求，存储 PNG 并从磁盘或 CDN 提供。
* **批量处理** – 将创建逻辑包装在循环中，以一次运行生成多个条形码，复用单个 `BarcodeGenerator` 实例以提升性能。

## 结论

您现在已经了解如何在 Python 中 **创建条形码图像** 文件、**生成带文本的条形码**、**配置列数**，以及 **将条形码保存为 PNG**。通过遵循这三步流程——初始化生成器、调整列数、写入图像——您可以在任何基于 Python 的工作流中嵌入条形码，从库存系统到自动化报告生成均可。

准备进一步探索吗？尝试生成 QR 码、调整颜色，或使用 `reportlab` 将输出直接集成到 PDF 中。这些扩展都基于本文所覆盖的相同基础，确保学习曲线平滑。

祝编码愉快！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术密切相关的主题，构建在本指南演示的技巧之上。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方法。

- [如何在 Python 中使用 Aspose.BarCode 创建条形码图像](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [如何创建 QR 条形码并导出为 PNG 图像](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [如何使用 Python 创建邮政条形码图像](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)