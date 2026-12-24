---
date: 2026-12-24
description: 了解如何使用 Aspose.BarCode 在 Java 中创建 code128 条形码图像，这是一个一步步的条形码生成 Java 示例，可保存为
  JPEG、PNG、GIF、TIFF 等格式。
images:
- /java/advanced-settings-and-optimization/saving-barcode-images-different-formats/og-image.png
keywords:
- create code128 barcode java
- convert barcode to png
- barcode generation tutorial java
lastmod: 2026-12-24
linktitle: 将条形码图像保存为不同格式
og_description: 使用 Aspose.BarCode 在 Java 中创建 code128 条形码。本指南展示了如何生成 Code‑128 条形码，保存为
  JPEG、PNG、GIF、TIFF、BMP、SVG 或 PDF，并在几分钟内完成批量生成。
og_image_alt: Developer guide showing Java code to generate and save Code‑128 barcode
  images with Aspose.BarCode
og_title: 创建 code128 条形码 Java – 生成并保存图像
schemas:
- author: Aspose
  dateModified: '2026-12-24'
  description: Learn how to create code128 barcode java images using Aspose.BarCode,
    a step‑by‑step barcode generation Java example that saves to JPEG, PNG, GIF, TIFF
    and more.
  headline: How to create code128 barcode java with Aspose.BarCode
  type: TechArticle
- description: Learn how to create code128 barcode java images using Aspose.BarCode,
    a step‑by‑step barcode generation Java example that saves to JPEG, PNG, GIF, TIFF
    and more.
  name: How to create code128 barcode java with Aspose.BarCode
  steps:
  - name: import the required namespaces
    text: The `BarcodeGenerator`, `EncodeTypes`, and `BarCodeImageFormat` classes
      live in the `com.aspose.barcode` package. Import them at the top of your Java
      source file so the compiler can resolve the symbols. EncodeTypes enumerates
      the supported barcode symbologies, while BarCodeImageFormat lists the output
      image formats. > **Pro tip:** Keep your imports alphabetically sorted; it reduces
      merge‑conflict noise in team p
  - name: set the resource directory path
    text: 'Define a folder where the generated images will be saved. Replace the placeholder
      with an absolute or relative path that exists on your machine. Using a single
      configurable constant makes it easy to change the output location across multiple
      examples. > **Why this matters:** Centralising the output '
  - name: instantiate the barcode generator
    text: '`BarcodeGenerator` is the core class that creates the visual representation.
      You pass the desired symbology (`CODE_128`) and the data string you want encoded.
      > **Definition anchor:** The `BarcodeGenerator` class is Aspose.BarCode''s primary
      engine that encodes data and renders it into an image or ve'
  - name: save the barcode image in the desired format
    text: 'Aspose.BarCode lets you pick the output format via the `BarCodeImageFormat`
      enum. Below we save the image as JPEG; change the enum to `PNG`, `GIF`, `TIFF`,
      `BMP`, `SVG`, or `PDF` to **convert barcode to GIF** or another format. > **Definition
      anchor:** `BarCodeImageFormat` enumerates all raster and vector formats that
      Aspose.BarCode can output, including JPEG, PNG, GIF, TIFF, BMP, SVG, and PDF. '
  type: HowTo
- questions:
  - answer: Aspose.BarCode for Java – a zero‑dependency, pure‑Java API.
    question: What library do I need?
  - answer: JPEG, PNG, GIF, TIFF, BMP, SVG, PDF and more (over 30 formats).
    question: Supported output formats?
  - answer: 5‑10 minutes for a basic example; under a minute for bulk jobs.
    question: Typical implementation time?
  - answer: JDK 8+ and the Aspose.BarCode JAR on your classpath.
    question: Prerequisites?
  - answer: Yes—any symbology supported by Aspose.BarCode (e.g., QR, EAN‑13, PDF‑417).
    question: Can I change the barcode type?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- barcode generation
- Aspose.BarCode
- Java barcode example
- code128 barcode
- image format conversion
title: 如何使用 Aspose.BarCode 在 Java 中创建 code128 条形码
url: /zh/java/advanced-settings-and-optimization/saving-barcode-images-different-formats/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.BarCode 在 Java 中创建 code128 条形码

## 介绍

如果您希望在 Java 应用程序中快速、可靠地 **生成 code128** 图像，Aspose.BarCode for Java 能让这变得轻而易举。在本教程中，您将 **创建 code128 条形码 Java** 文件，将其转换为 GIF、PNG、TIFF、BMP、SVG 或 PDF，并将该过程集成到更大的 Java 项目中。阅读完本指南后，您将准确了解如何生成 Code‑128 条形码，选择所需的输出格式，并将解决方案扩展到批量操作。

## 快速答案
- **需要什么库？** Aspose.BarCode for Java – 零依赖、纯 Java API。  
- **支持的输出格式？** JPEG、PNG、GIF、TIFF、BMP、SVG、PDF 等（超过 30 种格式）。  
- **典型的实现时间？** 基础示例 5‑10 分钟；批量作业不到一分钟。  
- **先决条件？** JDK 8+ 以及在类路径中的 Aspose.BarCode JAR。  
- **我可以更改条形码类型吗？** 可以——任何 Aspose.BarCode 支持的符号（例如 QR、EAN‑13、PDF‑417）。

## Java 中的条形码生成是什么？

条形码生成是将字母数字数据转换为机器可读的可视模式的过程。它在库存管理、票务、支付处理以及许多其他企业场景中至关重要。**Aspose.BarCode 抽象了底层编码细节，让您专注于业务逻辑而不是像素计算。** 这使得开发人员无需深入的领域知识即可嵌入条形码。

## 为什么使用 Aspose.BarCode for Java？

Aspose.BarCode 提供 **高性能、线程安全的 API**，在普通服务器级 CPU 上每秒可渲染 **高达 10,000 个条形码**。它支持 **50 多种符号** 和 **30 多种输出格式**，在任何 DPI 下都能生成清晰的图像，无需外部本机库。该库还包含批量生成助手，非常适合高容量环境。

## 先决条件

- **Java Development Kit (JDK) 8 或更高版本** 已安装并配置了 `JAVA_HOME`。  
- **Aspose.BarCode for Java** 库已从 [官方发布页面](https://releases.aspose.com/barcode/java/) 下载。  
- **Java IDE**（如 IntelliJ IDEA、Eclipse 或 VS Code），可选但推荐。  

## 如何在 Java 中生成 Code‑128 条形码？

使用 `CODE_128` 符号和要编码的数据加载 `BarcodeGenerator`，然后使用所需的 `BarCodeImageFormat` 调用 `save`。此单行模式会在您指定的格式中创建条形码图像，无需任何额外的渲染步骤。`save` 方法将生成的条形码写入指定格式的文件，内部处理所有编码。

您可以通过创建 `BarcodeGenerator` 实例、设置数据字符串并使用所选格式调用 `save` 来生成 Code‑128 条形码。API 自动处理编码、错误校正和图像光栅化，因此您只需编写这两步关键代码。

### 步骤 1：导入所需的命名空间

`BarcodeGenerator`、`EncodeTypes` 和 `BarCodeImageFormat` 类位于 `com.aspose.barcode` 包中。请在 Java 源文件顶部导入它们，以便编译器解析这些符号。EncodeTypes 列举了支持的条形码符号，而 BarCodeImageFormat 列出输出图像格式。> **专业提示：** 将导入按字母顺序排序，可减少团队项目中的合并冲突噪声。

### 步骤 2：设置资源目录路径

定义一个用于保存生成图像的文件夹。将占位符替换为机器上存在的绝对或相对路径。使用单一可配置常量可以轻松在多个示例之间更改输出位置。

> **为何重要：** 将输出位置集中管理可简化清理，并在批处理作业中重复使用相同路径。

### 步骤 3：实例化条形码生成器

`BarcodeGenerator` 是创建可视表示的核心类。您传入所需的符号 (`CODE_128`) 和要编码的数据字符串。

> **定义锚点：** `BarcodeGenerator` 类是 Aspose.BarCode 的主要引擎，负责对数据进行编码并将其渲染为图像或矢量格式。

您可以根据使用场景将 `EncodeTypes.CODE_128` 替换为任何其他受支持的类型（例如 `EncodeTypes.QR`、`EncodeTypes.EAN_13`）。

### 步骤 4：以所需格式保存条形码图像

Aspose.BarCode 允许您通过 `BarCodeImageFormat` 枚举选择输出格式。下面我们将图像保存为 JPEG；将枚举更改为 `PNG`、`GIF`、`TIFF`、`BMP`、`SVG` 或 `PDF` 即可 **将条形码转换为 GIF** 或其他格式。

> **定义锚点：** `BarCodeImageFormat` 枚举了 Aspose.BarCode 能输出的所有光栅和矢量格式，包括 JPEG、PNG、GIF、TIFF、BMP、SVG 和 PDF。

只需将 `BarCodeImageFormat.JPEG` 替换为相应的枚举值，并在文件名中相应更改文件扩展名。

## 如何以特定格式保存条形码图像？

选择合适的 `BarCodeImageFormat` 枚举值（例如 `PNG` 用于无损图像），并将其传递给 `save` 方法；库会自动使用正确的编码器写入文件。您还可以在保存前通过生成器参数指定 DPI 和颜色设置，以确保输出满足质量要求。

`save` 方法根据您提供的枚举确定图像编码器，因此只需更改一行代码即可在 JPEG、PNG、GIF、TIFF、BMP、SVG 或 PDF 之间切换。这消除了对外部转换工具的需求。

## 批量条形码生成

当需要生成数百或数千个标签时，您可以将上述步骤放入循环中并复用同一个 `BarcodeGenerator` 实例。Aspose.BarCode 是线程安全的，您还可以使用 Java 的 `ExecutorService` 并行化操作，实现 **批量条形码生成** 而不牺牲性能。在基准测试中，四核机器在并行运行时每秒生成 **12,000 个 Code‑128 条形码**。

## 常见使用场景

- **库存管理** – 实时生成产品条形码用于标签。  
- **票务系统** – 创建包含活动详情的 QR 或 Code‑128 票据。  
- **支付处理** – 将 GS1 DataBar 或其他支付码嵌入收据。  
- **文档自动化** – 向 PDF、发票或装运清单添加条形码。  

## 常见问题及解决方案

| 问题                              | 解决方案                                                                 |
|------------------------------------|--------------------------------------------------------------------------|
| *FileNotFoundException* 在 `save` 时 | 确保 `dataDir` 指向已存在的文件夹，并且应用具有写入权限。 |
| 条形码显示模糊                     | 在保存前调用 `bb.getParameters().setResolution(300);` 提高 DPI。 |
| 符号输出错误                       | 确认为数据格式使用了正确的 `EncodeTypes` 枚举值。 |
| 需要透明背景                       | 使用 `BarCodeImageFormat.PNG` 并设置 `bb.getParameters().setBackgroundColor(Color.getTransparent());`。 |

## 常见问题

**问：我可以自定义生成的条形码外观吗？**  
答：可以。Aspose.BarCode 提供字体、颜色、边距等属性，甚至可以在条形码下方添加标题。

**问：Aspose.BarCode 适用于大规模应用吗？**  
答：绝对适用。它专为高吞吐场景设计，在多线程环境下每秒可生成数千个条形码。

**问：Aspose.BarCode 的更新频率如何？**  
答：该库定期发布更新，包含新符号、性能改进和错误修复。请查看 [官方文档](https://reference.aspose.com/barcode/java/) 获取最新发布说明。

**问：我可以在购买前试用 Aspose.BarCode 吗？**  
答：可以——在 [Aspose 下载页面](https://releases.aspose.com/) 提供功能完整的免费试用，可在无需许可证的情况下评估所有功能。

**问：在哪里可以获得社区支持？**  
答：访问 [Aspose.BarCode 论坛](https://forum.aspose.com/c/barcode/13) 获取同行帮助、示例代码以及 Aspose 团队的官方回复。

## 结论

现在，您拥有完整的 **条形码生成** 步骤指南，涵盖使用 Aspose.BarCode for Java 创建 **Code‑128 条形码** 并保存为多种图像格式。只需几行代码，您即可 **将条形码转换为 GIF**、PNG、TIFF 或其他任何受支持的类型——使条形码生成无缝融入您的 Java 应用程序。尝试其他符号，微调渲染选项，并将此代码片段嵌入到更大的工作流中，如库存系统或自动化文档流水线。

---

**最后更新:** 2026-12-24  
**测试环境:** Aspose.BarCode for Java 24.11  
**作者:** Aspose  

```java
import java.io.IOException;

import com.aspose.barcode.*;

import com.aspose.barcode.generation.BarcodeGenerator;
```

```java
// The path to the resource directory.
String dataDir = "Your Document Directory";
```

```java
// Instantiate barcode object, set the symbology type to Code128 and set the code text.
BarcodeGenerator bb = new BarcodeGenerator(com.aspose.barcode.EncodeTypes.CODE_128, "1234567");
```

```java
// Save the image to your system and set its image format to JPEG.
bb.save(dataDir + "barcode-image-format.jpg", BarCodeImageFormat.JPEG);
```

## 相关教程

- [如何创建 code128 条形码 Java 并设置条高度](/barcode/java/barcode-configuration/setting-bars-height/)
- [如何使用 Aspose Java 创建条形码 - 调整图像质量](/barcode/java/image-manipulation/adjusting-image-quality-barcode/)
- [如何在 Java 中使用 Aspose.BarCode 为条形码图像着色](/barcode/java/image-manipulation/colorizing-barcode-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}