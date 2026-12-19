---
date: 2026-12-19
description: 了解如何使用 Aspose.BarCode for Java 创建 QR code java 并在单个图像上生成多个条形码。包括设置、代码示例和故障排除。
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: 在单个图像上生成多个条形码
og_description: 使用 Aspose.BarCode for Java 创建 QR code java 并将多种条形码类型合并到单个图像中。本分步指南展示代码片段、配置技巧以及可靠条形码生成的故障排除建议。
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: 创建 QR code java – 在图像上生成多个条形码
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: 创建 QR code java – 在单个图像上生成多个条形码
url: /zh/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 创建 QR 代码 java – 在单个图像上生成多个条形码

## 介绍

在本教程中，您将学习 **how to create QR code java** 并使用 **Aspose.BarCode for Java** 将多种不同的条形码类型合并到单个画布上。无论您需要紧凑的 QR 标签、产品条形码，还是 2‑D 与线性符号的混合，本指南都会一步步带您完成——从项目设置到保存最终的合成图像——让您能够立即在 Java 应用程序中集成条形码生成。此方法适用于 Java 8 及更高版本，且相同代码可在桌面、服务器或 Android 环境中复用。

## 快速答案

- **我应该使用哪个库？** Aspose.BarCode for Java provides the most complete set of symbologies.  
- **我可以一起生成不同类型的条形码吗？** Yes, you can mix CODE_39, QR, AZTEC, and more on a single canvas.  
- **开发需要许可证吗？** A free trial works for testing; a commercial license is required for production.  
- **支持哪个 Java 版本？** Java 8 and newer are fully compatible.  
- **输出格式可配置吗？** You can export the combined image as PNG, JPEG, BMP, or TIFF.

## 什么是 create QR code java？

`create QR code java` 是将文本字符串转换为智能手机或条形码扫描仪可以读取的二维矩阵的过程。在 Java 中，该矩阵被渲染为图像文件，可用于显示、打印或嵌入其他文档。Aspose.BarCode for Java 处理编码、错误纠正级别和像素渲染，您无需自行管理低层图像处理。

## 为什么使用 Aspose.BarCode Java 来 generate barcodes java？

Aspose.BarCode 支持超过 50 种符号系统——包括 QR、Data Matrix、Code 128、AZTEC 和传统线性码——使其成为多功能的 Java 条形码库。它可以渲染最高 1200 dpi 的抗锯齿图像，并能生成最高 2000 × 2000 像素的光栅文件。纯 Java API 可在任何 JVM 上运行，从本地服务器到云容器。

其他优势包括高分辨率输出、广泛的自定义选项，以及在所有主要平台上均可使用的简洁 API。

## 先决条件

- 对 Java 基础有扎实的掌握。  
- 已在 `PATH` 中安装并配置 JDK 8 或更高版本。  
- Aspose.BarCode for Java JAR（从官方 Aspose.BarCode for Java 下载页面下载）。  
- 使用 IntelliJ IDEA 或 Eclipse 等 IDE 来编辑和运行示例。  
- （可选）如果想在无限制的情况下评估完整功能集，可使用试用许可证文件。

## 导入命名空间

Import 语句将 Aspose.BarCode 类引入作用域，使您能够在不使用完全限定名的情况下引用它们。

- `BarcodeGenerator` 是从数据字符串创建条形码图像的核心类。  
- `EncodeTypes` 是一个枚举，指定要生成的条形码符号系统。  
- `BarCodeImageFormat` 定义生成的条形码的输出图像格式。

## 步骤 1：设置资源目录

**资源目录** 是文件系统中用于写入所有生成的条形码图像的文件夹。一次性定义可保持项目组织有序，并便于清理旧文件。

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## 步骤 2：创建条形码集合

`HashMap<String, EncodeTypes>` 存储每个条形码的数据字符串以及您想使用的符号系统。`HashMap` 是一种将键映射到值的 Java 集合。该集合驱动后续的生成循环。

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## 步骤 3：生成条形码图像

生成循环遍历 `HashMap`，为每个条目创建 `BarcodeGenerator`，并调用 `generateBarCodeImage()` 获取 `BufferedImage`。

`BarcodeGenerator` 是 Aspose.BarCode for Java 中用于从数据字符串创建条形码图像的核心类。

`BufferedImage` 是 Java 中表示内存中图像的类，您可以随后将其绘制到另一个画布上。所有图像都会添加到 `ArrayList<BufferedImage>` 中以便后续合成。`ArrayList` 是 Java 中可调整大小的列表实现。

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## 步骤 4：创建合成图像

首先，算法计算所有条形码图像的 **最大宽度** 和垂直堆叠（可选间距）所需的 **总高度**。然后创建相应大小的 `BufferedImage`，并使用 `Graphics2D` 对象将每个条形码绘制到画布上。

`Graphics2D` 是 Java 提供的用于绘制形状和图像的 2D 渲染类。通过复用单个 `Graphics2D` 实例，可最小化对象分配开销，并在处理数十个条形码时提升性能。

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## 步骤 5：保存结果

最后，使用 `ImageIO.write` 将合成图像写入磁盘，采用您指定的格式（PNG、JPEG、BMP 或 TIFF）。`ImageIO.write` 将 `BufferedImage` 写入所选格式的文件。文件路径相对于之前定义的资源目录，便于在开发环境中定位输出。

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## 生成多个条形码的常见用例

- **Packaging labels** – 将产品、批次和运输代码合并到单个标签上，以降低印刷成本。  
- **Event tickets** – 在场馆的不同扫描站点嵌入 QR、Data Matrix 和 Code 128 标识。  
- **Inventory management** – 将 SKU、RFID 标签数据和序列号一起显示，以实现快速审计和可追溯性。  
- **Retail price tags** – 在同一可打印纸张上显示 UPC 条形码以及链接到在线产品详情的 QR 码。

## 故障排除与技巧

- **Image size issues** – 调整 `offset` 变量以增大或减小条形码之间的间距。  
- **Unsupported symbology** – 验证您的 Aspose.BarCode 版本是否支持所需的条形码类型；新版本会添加更多 2‑D 码。  
- **Performance** – 在循环中生成大量图像时复用单个 `Graphics2D` 对象，以最小化对象分配开销。  
- **Memory consumption** – 对于非常大的批次，考虑将每个条形码写入临时文件，并使用流式 API 进行合成，以避免一次性在内存中保留所有 `BufferedImage` 对象。

## 常见问题

**Q: 我可以自定义生成图像中各个条形码的外观吗？**  
A: 可以。使用 `BarcodeGenerator` 的属性，如 `setBarColor`、`setBackgroundColor` 和 `setXDimension`，在将条形码添加到画布之前独立设置每个条形码的样式。

**Q: Aspose.BarCode 是否兼容不同的条形码符号系统？**  
A: 当然。该库支持 50 多种符号系统，包括 CODE_39、DATA_MATRIX、QR、CODE_128、EAN_13 和 AZTEC，正如本教程所示。

**Q: 我该如何将 Aspose.BarCode 集成到我的 Java 项目中？**  
A: 从 Aspose.BarCode for Java 库下载页面下载 JAR，添加到项目的 classpath 中，并按 “导入命名空间” 部分所示导入所需的命名空间。

**Q: 我可以在商业应用中使用 Aspose.BarCode 吗？**  
A: 可以。请在 Aspose.BarCode 许可证购买页面购买许可证，以去除试用限制并获得完整的生产支持。

**Q: Aspose.BarCode 是否提供试用选项？**  
A: 当然。可以从 Aspose.BarCode 免费试用下载页面获取免费试用许可证，提供完整的 API 访问以供评估。

**Q: 我如何生成用于打印的高分辨率 QR 码？**  
A: 在调用 `generateBarCodeImage()` 之前，在 `BarcodeGenerator` 上设置 `setResolutionDpi` 属性，然后以 PNG 等无损格式保存结果。

**Q: 如果合成图像出现截断该怎么办？**  
A: 确认 `offset` 和画布尺寸计算正确考虑了所有条形码的高度；增加画布高度或减小单个条形码尺寸通常可以解决截断问题。

## 相关文章

- [How to Create Barcode Image Java – Add Border with Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [How to Generate Barcode Java: Save to Streams with Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [How to Generate Barcode Java and Print Barcode with Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**最后更新：** 2026-12-19  
**测试环境：** Aspose.BarCode for Java 24.11  
**作者：** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}