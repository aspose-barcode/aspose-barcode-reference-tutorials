---
category: general
date: 2026-12-22
description: 学习如何在 Python 中使用 Planet 符号生成条形码。本分步指南还展示了如何创建带空白条的 Planet 条形码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: zh
lastmod: 2026-12-22
og_description: 如何在 Python 中使用 Planet 符号生成条形码。请按照本指南创建具有自定义尺寸和空白条的 Planet 条形码。
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: 如何在Python中使用Planet条码生成条形码
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: 如何在 Python 中使用 Planet 条码生成条形码
url: /zh/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Python 中使用 Planet barcode 生成条形码

如果您需要了解在 Python 中 **如何生成 barcode**，本指南将带您完成整个过程。我们还将展示如何 **创建 planet barcode**，并支持自定义尺寸和空白条，然后将结果保存为 PNG 图像。

以编程方式生成 barcode 可以省去使用图形编辑器的手动步骤，并确保每次扫描都保持一致。完成本教程后，您将能够：

* 安装所需的库。
* 使用您自己的数据初始化 Planet barcode 生成器。
* 调整 X‑dimension 以获得更细致的细节。
* 渲染带有空白（未填充）条的 barcode。
* 将图像保存到磁盘并验证输出。

本示例使用 **Aspose.BarCode for Python via .NET** 库，该库支持超过 150 种 barcode 编码，包括少见的 Planet 格式。

## 前置条件

在开始之前，请确保您具备以下条件：

| Requirement | Reason |
|-------------|--------|
| Python 3.9 或更高版本 | 该库面向 .NET 6+，通过 `pythonnet` 暴露给 Python。 |
| `pip`（Python 包管理器） | 用于安装 Aspose.BarCode 包。 |
| 用于输出图像的可写目录 | 脚本会将 PNG 文件保存到该位置。 |

### 安装 Aspose.BarCode 包

```bash
pip install aspose-barcode
```

如果遇到关于缺少 .NET 运行时的 `ImportError`，请从 Microsoft 网站安装最新的 .NET 6 SDK，并确保 `dotnet` 已加入到 PATH 中。

## 如何生成 barcode – 完整的 Python 示例

下面的脚本是一个独立且可运行的示例，**创建 Planet barcode**，配置空白条，并将图像写入 `PlanetEmptyBars.png`。

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**每一步的重要性**

1. **创建生成器** – `BarcodeGenerator` 类是任何 barcode 类型的入口点。通过传入 `EncodeTypes.PLANET`，您告诉库使用 Planet 编码，这在某些国家的邮政服务中非常适用。  
2. **设置 X‑dimension** – `x_dimension.pixels` 属性控制单个模块的宽度。`4` 的值会产生更高分辨率的 barcode，仍然可扫描且提供更多视觉细节。  
3. **空白条渲染** – 将 `filled_bars` 设置为 `False` 告诉渲染器仅绘制条的轮廓。当您需要“空心”外观以满足品牌或设计约束时，这非常有用。  
4. **保存为 PNG** – `BarCodeImageFormat.PNG` 生成无损图像，保留可靠扫描所需的清晰边缘。

### 预期输出

运行脚本后会生成一个类似下图的文件（该图像仅用于说明，实际为占位符）。

![使用 Python 生成的带空白条的 Planet barcode](/images/planet-empty-bars.png){: .align-center alt="Python 代码生成的 Planet barcode 并保存为 PNG"}

在任意图像查看器中打开 `output/PlanetEmptyBars.png`；您应该会看到一个由未填充条组成的矩形图案，表示数字字符串 `123456`。使用支持 Planet 的 barcode 读取器扫描该图像将返回原始数据。

## 创建自定义选项的 planet barcode 的步骤

如果您需要进一步微调 barcode，Aspose.BarCode API 提供了许多额外参数。以下是您在 **创建 planet barcode** 图像时可能遇到的常见变体。

### 调整图像尺寸和背景颜色

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### 更改前景颜色

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### 导出为其他格式

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### 处理非数字数据

Planet barcode 仅接受最多六个数字字符。尝试编码 `"ABC123"` 会抛出 `ArgumentException`。在调用 `generate_planet_barcode` 之前请验证您的输入。

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## 常见陷阱与专业提示

| Pitfall | How to avoid it |
|---------|-----------------|
| **缺少 .NET 运行时** | 安装最新的 .NET 6 SDK 并验证 `dotnet --info` 能够正常运行。 |
| **数据长度不正确** | Planet barcode 最多接受六位数字；根据需要截断或填充字符串。 |
| **文件权限错误** | 确保写入的目录存在且您拥有写权限。按示例使用 `os.makedirs(..., exist_ok=True)`。 |
| **图像尺寸异常** | 默认图像尺寸可能对打印来说太小；请显式设置 `image.width` 和 `image.height`。 |
| **`filled_bars` 标志混淆** | `True` 渲染实心条；`False` 渲染轮廓。请仔细检查该标志以获得所需的视觉样式。 |

**专业提示：** 在批量生成大量 barcode 时，复用同一个 `BarcodeGenerator` 实例，仅更新 `code_text` 属性。这样可以减少对象创建开销并加快处理速度。

## 验证 barcode 是否可用

保存 PNG 后，您可以使用任何免费 barcode 扫描应用（例如 ZXing Companion）来确认数据：

1. 在移动设备上打开扫描应用。
2. 将摄像头对准显示在显示器上的 `PlanetEmptyBars.png`。
3. 应用应显示 `123456`（或您编码的任何数据）。

如果扫描器报告错误，请检查以下事项：

* 图像未被压缩（使用 PNG 以获得无损质量）。
* X‑dimension 未设置得过低（小于 2 像素的值可能导致不可读取）。
* barcode 数据遵循 Planet 的仅数字规则。

## 结论

在本教程中，您学习了在 Python 中 **如何生成 barcode**，以及如何 **创建 planet barcode**，包括空白条、自定义模块尺寸和 PNG 输出。完整的可运行示例展示了所有必要步骤——从安装 Aspose.BarCode 包到验证最终图像。

您现在可以在此基础上进行扩展：

* 通过替换 `EncodeTypes.PLANET` 生成其他编码（QR、Code128、DataMatrix）。
* 将 barcode 生成集成到 Web 服务或批处理流水线中。
* 自定义颜色、尺寸和图像格式，以符合您的品牌指南。

祝编码愉快，愿您的扫描始终精准无误！

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，构建在所示技术之上。每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [如何使用 Python 创建 planet barcode PNG](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [如何在 Python 中使用 Planet 格式创建带文本的 barcode](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [如何创建带实心和空白条的 planet barcode](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}