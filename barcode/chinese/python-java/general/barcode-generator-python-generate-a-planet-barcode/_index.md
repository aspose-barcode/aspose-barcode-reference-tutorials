---
category: general
date: 2026-12-30
description: 条形码生成器 Python 教程展示如何生成 Planet 条形码、创建空白条，并将条形码图像保存为 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: zh
lastmod: 2026-12-30
og_description: Barcode generator python 让您生成 Planet 条形码、配置空白条并保存条形码图像。请按照本分步教程，掌握在
  Python 中创建条形码的技巧。
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Python 条形码生成器 – 完整的 Planet 条形码创建指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: Python 条码生成器：生成 Planet 条码
url: /zh/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# 条形码生成器 python：生成 Planet 条码

如果您需要从 Python 代码 **生成 Planet 条码**，**barcode generator python** 让这变得简单。本教程准确展示了 **如何生成 planet 条码**（带空白条）以及如何 **barcode image save** 将结果保存为 PNG 文件。

您将学习：

* 安装 Aspose.BarCode Python 库。
* 使用生成器创建 **planet 条码**。
* 调整条宽并切换为空白（未填充）条。
* 使用 **barcode image save** 方法保存条码图像。
* 扩展示例以支持不同尺寸、格式或自定义数据。

本指南假设您具备基本的 Python 知识，并拥有可用的开发环境（推荐 Python 3.8+）。

---

## 前置条件

| Requirement | Why it matters |
|-------------|----------------|
| Python 3.8 或更高版本 | Aspose.BarCode Python 包面向 Python 3.8+。 |
| `pip`（Python 包管理器） | 用于安装条码库。 |
| 对存放 PNG 的文件夹拥有写入权限 | **barcode image save** 步骤会将文件写入磁盘。 |

如果您满足以上前置条件，即可开始。

---

## 第 1 步 – 安装条码库

获取 **barcode generator python** 最可靠的方式是通过 PyPI。在终端运行以下命令：

```bash
pip install aspose-barcode
```

`aspose-barcode` 包含本教程中使用的 `BarcodeGenerator` 类。安装完成后，您可以导入所需的符号：

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Pro tip:** 使用虚拟环境（`python -m venv venv`）可将依赖与其他项目隔离。

---

## 第 2 步 – 使用 barcode generator python 创建 planet 条码

库已就绪后，实例化生成器并指定 **planet 条码** 格式以及要编码的数据：

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* 告诉生成器使用 Planet 符号集，这在邮政服务中常见。第二个参数是原始数据字符串；您可以将 `"123456"` 替换为符合 Planet 规范的任意数字字符串。

---

## 第 3 步 – 如何创建空白条码 – 配置空（未填充）条

典型的 Planet 条码会打印实心条，但许多邮政系统要求 **空白条**（条未填充）。下面这行代码可切换该行为：

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

将 `filled_bars` 设置为 `False` 会指示渲染器仅绘制每条的轮廓，内部保持透明。这就是在 Planet 格式中 **如何创建空白条码** 的核心。

---

## 第 4 步 – 设置条宽（像素）以提升可读性

您可以使用 `x_dimension` 属性控制每条的视觉粗细。`4` 像素的值在大多数屏幕显示上效果良好：

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

如果需要更细或更粗的外观，可相应调整整数值。较大的数值会生成更厚的条，在低分辨率打印机上尤为有用。

---

## 第 5 步 – barcode image save – 导出条码为 PNG

最后，将生成的图像写入磁盘。**barcode image save** 方法接受目标路径和所需的图像格式：

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

运行脚本前请确保 `output` 目录已存在，否则 Python 会抛出 `FileNotFoundError`。您可以通过代码自动创建该文件夹：

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

生成的 PNG 文件包含一个空白条的 Planet 条码，示例效果如下（仅供说明）：

![barcode generator python example output showing empty Planet barcode PNG](https://example.com/planet-empty.png "由 barcode generator python 生成的空白 Planet 条码")

*Alt text: barcode generator python 示例输出显示空白 Planet 条码 PNG。*

---

## 完整可运行示例

将所有步骤整合后，下面是一个完整、可直接运行的脚本，演示了 **如何生成 planet 条码**、**使用空白条创建 planet 条码**，以及 **barcode image save** 结果的全过程：

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

运行 `python full_example.py` 将在 `output/PostalPlanetEmptyBars.png` 中生成文件。使用任意图像查看器打开，以验证条码渲染是否正确。

---

## 常见问题与边缘情况处理

| Question | Answer |
|----------|--------|
| **我可以生成实心的 Planet 条码吗？** | 将 `filled=True`（或省略该行）即可使用实心条。 |
| **`barcode image save` 支持哪些格式？** | Aspose.BarCode 支持 PNG、JPEG、BMP、GIF、TIFF 和 SVG。将 `BarCodeImageFormat.PNG` 改为其他枚举值即可。 |
| **如果我的数据包含非数字字符怎么办？** | Planet 条码仅接受数字数据。提供字母会触发验证错误。 |
| **如何在不影响条宽的情况下更改图像尺寸？** | 调整 `generator.parameters.image.width` 和 `height` 属性；条会按比例缩放。 |
| **是否可以添加可读的文字说明？** | 在保存前使用 `generator.parameters.caption.visible = True` 并设置 `generator.parameters.caption.text = "Your text"`。 |

---

## 生产环境使用技巧

* **缓存生成器**：如果需要使用相同设置生成大量条码，复用实例可降低开销。  
* **在调用 `generate_planet_barcode` 前验证输入**，以避免运行时异常。  
* **批量处理**：遍历数据字符串列表，将每个 PNG 写入唯一命名的文件。  
* **性能**：对于大批量，可考虑…

## 您接下来应该学习什么？

以下教程涵盖与本指南紧密相关的主题，帮助您进一步掌握 API 功能并在项目中探索替代实现方式，每篇均提供完整可运行的代码示例和逐步解释。

- [Complete barcode generator tutorial for creating a Planet barcode in Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)