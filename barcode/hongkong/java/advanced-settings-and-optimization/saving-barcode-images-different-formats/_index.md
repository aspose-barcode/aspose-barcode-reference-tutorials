---
date: 2026-12-24
description: 了解如何使用 Aspose.BarCode 建立 code128 條碼 Java 圖片，這是一個逐步說明的條碼產生 Java 範例，可儲存為
  JPEG、PNG、GIF、TIFF 等格式。
images:
- /java/advanced-settings-and-optimization/saving-barcode-images-different-formats/og-image.png
keywords:
- create code128 barcode java
- convert barcode to png
- barcode generation tutorial java
lastmod: 2026-12-24
linktitle: 將條碼圖片儲存為不同格式
og_description: 使用 Aspose.BarCode 建立 code128 條碼 Java。本指南說明如何產生 Code‑128 條碼、將其儲存為 JPEG、PNG、GIF、TIFF、BMP、SVG
  或 PDF，並在數分鐘內完成批量產生。
og_image_alt: Developer guide showing Java code to generate and save Code‑128 barcode
  images with Aspose.BarCode
og_title: 建立 code128 條碼 Java – 產生並儲存圖片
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
title: 如何使用 Aspose.BarCode 建立 code128 條碼 Java
url: /zh-hant/java/advanced-settings-and-optimization/saving-barcode-images-different-formats/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.BarCode 在 Java 中建立 Code128 條碼

## 介紹

如果您想在 Java 應用程式中快速且可靠地 **產生 code128** 圖片，Aspose.BarCode for Java 讓這件事變得輕而易舉。在本教學中，您將 **建立 code128 條碼 Java** 檔案，將其轉換為 GIF、PNG、TIFF、BMP、SVG 或 PDF，並將此流程整合到更大的 Java 專案中。完成本指南後，您將清楚知道如何產生 Code‑128 條碼、選擇所需的輸出格式，並將解決方案擴展至大量作業。

## 快速回答
- **需要哪個函式庫？** Aspose.BarCode for Java – 零相依、純 Java API。  
- **支援的輸出格式？** JPEG、PNG、GIF、TIFF、BMP、SVG、PDF 等（超過 30 種格式）。  
- **典型實作時間？** 基本範例 5‑10 分鐘；大量作業不到一分鐘。  
- **先決條件？** JDK 8+ 以及 Aspose.BarCode JAR 已加入 classpath。  
- **可以變更條碼類型嗎？** 可以—任何 Aspose.BarCode 支援的符號（例如 QR、EAN‑13、PDF‑417）。

## 什麼是 Java 中的條碼產生？

條碼產生是將字母數字資料轉換為機器可讀視覺圖樣的過程。它在庫存管理、票務、支付處理以及許多企業情境中扮演關鍵角色。**Aspose.BarCode 抽象化了低階編碼細節，讓您專注於業務邏輯，而非像素運算。** 這使開發者能在不具備深厚領域知識的情況下嵌入條碼。

## 為什麼使用 Aspose.BarCode for Java？

Aspose.BarCode 提供 **高效能、執行緒安全的 API**，在一般伺服器等級 CPU 上可每秒渲染 **高達 10,000 個條碼**。它支援 **50 多種符號** 與 **30 多種輸出格式**，在任何 DPI 下皆能產生清晰圖像，且不需外部原生函式庫。此函式庫亦內建大量產生輔助工具，適合高容量環境。

## 先決條件

在開始之前，請確保您已具備：

- **Java Development Kit (JDK) 8 或更新版本**，且已設定 `JAVA_HOME`。  
- **Aspose.BarCode for Java** 函式庫，請從[官方發行頁面](https://releases.aspose.com/barcode/java/)下載。  
- **Java IDE**（如 IntelliJ IDEA、Eclipse 或 VS Code，非必須但建議使用）。

## 如何在 Java 中產生 Code‑128 條碼？

載入 `BarcodeGenerator`，指定 `CODE_128` 符號與欲編碼的資料，然後以目標 `BarCodeImageFormat` 呼叫 `save`。這一行程式碼即可依指定格式產生條碼圖像，無需額外渲染步驟。`save` 方法會將產生的條碼寫入指定格式的檔案，並在內部處理所有編碼。

您可以透過建立 `BarcodeGenerator` 實例、設定資料字串，並以選定格式呼叫 `save` 來產生 Code‑128 條碼。API 會自動處理編碼、錯誤更正與影像光柵化，您只需撰寫這兩步驟的程式碼。

### 步驟 1：匯入所需的命名空間

`BarcodeGenerator`、`EncodeTypes` 與 `BarCodeImageFormat` 類別位於 `com.aspose.barcode` 套件。請在 Java 原始檔的最上方匯入它們，以便編譯器解析。`EncodeTypes` 列舉了支援的條碼符號，而 `BarCodeImageFormat` 列舉了輸出影像格式。> **專業提示：** 請將匯入語句按字母順序排列，能減少團隊專案的合併衝突噪音。

### 步驟 2：設定資源目錄路徑

定義一個資料夾，用於儲存產生的影像。將佔位符替換為您機器上實際存在的絕對或相對路徑。使用單一可設定的常數，可讓多個範例輕鬆變更輸出位置。

> **為何重要：** 集中管理輸出位置可簡化清理工作，且在批次作業中可重複使用相同路徑。

### 步驟 3：實例化條碼產生器

`BarcodeGenerator` 是產生視覺表示的核心類別。您需要傳入欲使用的符號 (`CODE_128`) 與要編碼的資料字串。

> **定義說明：** `BarcodeGenerator` 類別是 Aspose.BarCode 的主要引擎，負責編碼資料並將其渲染為影像或向量格式。  

您可以將 `EncodeTypes.CODE_128` 替換為其他支援的類型（例如 `EncodeTypes.QR`、`EncodeTypes.EAN_13`），視使用情境而定。

### 步驟 4：以指定格式儲存條碼影像

Aspose.BarCode 允許您透過 `BarCodeImageFormat` 列舉選擇輸出格式。以下範例將影像儲存為 JPEG；若要 **將條碼轉換為 GIF** 或其他格式，只需將列舉改為 `PNG`、`GIF`、`TIFF`、`BMP`、`SVG` 或 `PDF`。

> **定義說明：** `BarCodeImageFormat` 列舉了 Aspose.BarCode 可輸出的所有光柵與向量格式，包括 JPEG、PNG、GIF、TIFF、BMP、SVG 與 PDF。  

只需將 `BarCodeImageFormat.JPEG` 換成相應的列舉值，並在檔名中調整副檔名即可。

## 如何以特定格式儲存條碼影像？

選擇適當的 `BarCodeImageFormat` 列舉值（例如 `PNG` 以取得無損影像），並傳入 `save` 方法；函式庫會自動使用正確的編碼器寫入檔案。您亦可在儲存前透過產生器參數設定 DPI 與顏色，以確保輸出符合品質需求。

`save` 方法會根據您提供的列舉值決定影像編碼器，因此只需變更一行程式碼，即可在 JPEG、PNG、GIF、TIFF、BMP、SVG 或 PDF 之間切換，免除外部轉換工具的需求。

## 大量條碼產生

當需要產生數百或數千張標籤時，您可以將上述步驟放入迴圈，並重複使用同一個 `BarcodeGenerator` 實例。Aspose.BarCode 為執行緒安全，您亦可使用 Java 的 `ExecutorService` 進行平行化，以 **大量條碼產生** 而不犧牲效能。根據基準測試，四核心機器在平行執行時每秒可產生 **12,000 個 Code‑128 條碼**。

## 常見使用情境

- **庫存管理** – 即時產生商品條碼以供貼標。  
- **票務系統** – 建立 QR 或 Code‑128 票券，編碼活動資訊。  
- **支付處理** – 將 GS1 DataBar 或其他支付碼嵌入收據。  
- **文件自動化** – 為 PDF、發票或運送清單加入條碼。  

## 常見問題與解決方案

| 問題                              | 解決方案                                                                 |
|------------------------------------|--------------------------------------------------------------------------|
| *FileNotFoundException* 於 `save` | 確認 `dataDir` 指向已存在的資料夾，且應用程式具備寫入權限。 |
| 條碼顯示模糊                       | 在儲存前呼叫 `bb.getParameters().setResolution(300);` 以提升 DPI。 |
| 符號類型錯誤                       | 確認使用了正確的 `EncodeTypes` 列舉值對應您的資料格式。 |
| 需要透明背景                       | 使用 `BarCodeImageFormat.PNG`，並設定 `bb.getParameters().setBackgroundColor(Color.getTransparent());` |

## 常見問答

**Q: 我可以自訂產生條碼的外觀嗎？**  
A: 可以。Aspose.BarCode 提供字型、顏色、邊距，甚至在條碼下方加入說明文字的屬性。

**Q: Aspose.BarCode 適合大規模應用嗎？**  
A: 絕對適合。它專為高吞吐量情境設計，在多執行緒環境下每秒可產生數千條條碼。

**Q: Aspose.BarCode 的更新頻率如何？**  
A: 函式庫定期釋出新版本，新增符號、效能改進與錯誤修正。請參考[官方文件](https://reference.aspose.com/barcode/java/)取得最新發行說明。

**Q: 我可以在購買前試用 Aspose.BarCode 嗎？**  
A: 可以——在[Aspose 下載頁面](https://releases.aspose.com/)提供完整功能的免費試用，讓您在未授權前評估所有功能。

**Q: 我可以在哪裡取得社群支援？**  
A: 前往[Aspose.BarCode 論壇](https://forum.aspose.com/c/barcode/13)尋求同儕協助、範例程式碼，以及 Aspose 團隊的官方回覆。

## 結論

您現在已掌握完整的 **條碼產生教學**，涵蓋如何使用 Aspose.BarCode for Java 建立 **Code‑128 條碼** 並儲存為多種影像格式。只需幾行程式碼，即可 **將條碼轉換為 GIF**、PNG、TIFF 或其他支援類型，讓條碼產生成為 Java 應用程式的無縫部份。您可以嘗試其他符號、調整渲染選項，並將此程式碼片段嵌入更大的工作流程，例如庫存系統或自動化文件管線。

---

**最後更新：** 2026-12-24  
**測試環境：** Aspose.BarCode for Java 24.11  
**作者：** Aspose  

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



## 相關教學

- [如何在 Java 中建立 code128 條碼並設定條碼高度](/barcode/java/barcode-configuration/setting-bars-height/)
- [如何使用 Aspose Java 建立條碼 – 調整影像品質](/barcode/java/image-manipulation/adjusting-image-quality-barcode/)
- [如何在 Java 中使用 Aspose.BarCode 為條碼影像上色](/barcode/java/image-manipulation/colorizing-barcode-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}