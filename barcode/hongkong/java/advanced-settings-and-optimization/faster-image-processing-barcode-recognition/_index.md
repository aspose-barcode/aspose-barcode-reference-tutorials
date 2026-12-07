---
date: 2026-12-07
description: 了解如何使用 Aspose.BarCode for Java 的 high performance mode 快速讀取 barcode。快速的
  barcode 識別、故障排除技巧以及效能調校。
images:
- /java/advanced-settings-and-optimization/faster-image-processing-barcode-recognition/og-image.png
keywords:
- enable high performance mode
- high performance barcode reader
- barcode recognition troubleshooting
- fast barcode recognition java
- Aspose.BarCode Java
lastmod: 2026-12-07
linktitle: 更快的影像處理以進行 barcode 識別
og_description: 使用 Aspose.BarCode 在 Java 中啟用 high performance mode 快速讀取 barcode。本指南為開發人員展示設定、效能調校與故障排除技巧。（155
  個字元）
og_image_alt: Screenshot of Aspose.BarCode Java high performance reader in an IDE
og_title: 在 Java 中啟用 high performance mode 讀取 barcode
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to read barcode java quickly using high performance mode
    with Aspose.BarCode for Java. Fast barcode recognition, troubleshooting tips,
    and performance tuning.
  headline: 'Read barcode java: High performance barcode reader for faster image processing'
  type: TechArticle
- description: Learn how to read barcode java quickly using high performance mode
    with Aspose.BarCode for Java. Fast barcode recognition, troubleshooting tips,
    and performance tuning.
  name: 'Read barcode java: High performance barcode reader for faster image processing'
  steps:
  - name: Set the resource directory
    text: Define the folder that contains your sample images. Using an absolute path
      avoids confusion when the application is launched from different working directories.
  - name: Choose the image containing the barcode
    text: Point the reader to the image you want to decode. In this example we use
      a DataMatrix image because it demonstrates 2‑D decoding capabilities.
  - name: Create a BarCodeReader instance
    text: '`BarCodeReader` is Aspose.BarCode’s core class that represents a barcode
      scanner. It loads the image, selects the symbology, and prepares the decoding
      pipeline.'
  - name: Enable high performance mode
    text: Calling `reader.setQualitySettings(QualitySettings.getHighPerformance())`
      switches the engine into the optimized configuration that reduces CPU cycles
      and memory usage.
  - name: Fine‑tune separate options (optional)
    text: You can still adjust individual quality settings to suit your image characteristics.
      Enabling median smoothing often improves results on noisy images, and increasing
      the `MedianSmoothingWindowSize` can help with heavily degraded scans.
  - name: Recognize the barcode from the image
    text: Run the reader and output the decoded information. This completes the **read
      barcode java** process and returns the barcode text, type, and confidence score.
      By following these steps you now have a **high performance barcode reader**
      that can process images quickly and reliably.
  type: HowTo
- questions:
  - answer: Yes, it supports a wide range of 1‑D and 2‑D symbologies, including Code128,
      QR Code, DataMatrix, and many more.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Absolutely. The library provides full‑featured APIs for creating and reading
      barcodes in Java applications.
    question: Can I use Aspose.BarCode for both barcode generation and recognition?
  - answer: Yes, you can explore various licensing plans on the [Aspose.BarCode purchase
      page](https://purchase.aspose.com/buy).
    question: Are there licensing options available for Aspose.BarCode?
  - answer: Yes, a fully functional trial can be downloaded from the [Aspose releases
      page](https://releases.aspose.com/).
    question: Is there a free trial version of Aspose.BarCode for Java?
  - answer: Visit the official [Aspose.BarCode forum](https://forum.aspose.com/c/barcode/13)
      for help, examples, and community discussions.
    question: How can I get support or join the community?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- barcode reader java
- aspose barcode
- high performance scanning
- java image processing
- barcode recognition
title: 在 Java 中啟用 high performance mode 快速讀取 barcode
url: /zh-hant/java/advanced-settings-and-optimization/faster-image-processing-barcode-recognition/
weight: 18
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中啟用高效能模式快速讀取條碼

在現代 Java 應用程式中，當需要快速且可靠地讀取條碼，特別是在高吞吐量掃描站或處理大量影像批次時，請 **啟用高效能模式**。Aspose.BarCode for Java 提供 **高效能條碼讀取器**，讓您切換至最佳化設定、微調品質參數，並保持辨識精度於最高水平。本指南將逐步說明操作步驟，解釋速度提升的原因，並示範如何排除常見的偵測問題。

## 快速解答
- **「高效能條碼讀取器」是什麼意思？** 這是一種透過最佳化影像處理演算法來最大化掃描速度的設定。  
- **範例中使用哪種條碼符號？** DataMatrix（2‑D 條碼的一種）。  
- **如何啟用高效能模式？** 呼叫 `reader.setQualitySettings(QualitySettings.getHighPerformance())`。  
- **正式環境是否需要授權？** 是的，非試用使用必須購買商業授權。  
- **支援哪個版本的 Java？** 完全支援 Java 8 及以上版本。

## 什麼是高效能條碼讀取器？
高效能條碼讀取器是 Aspose.BarCode 引擎的特別調校版本，可減少處理開銷、套用積極的影像前處理，並加速解碼迴圈。此方案特別適用於高吞吐量掃描站、行動應用程式或大量影像批次處理等情境。

## 為什麼要使用 Aspose.BarCode 的高效能模式？
當您使用 `BarCodeReader` 載入影像並啟用高效能預設時，通常可達到 **2‑3 倍更快的解碼速度**，同時保持偵測精度。此引擎在一般硬體上每分鐘可處理 **數千張影像**，且會自動套用中值平滑等最佳化措施，以降低錯誤率。您仍可完整掌控個別品質設定，以因應特殊影像情況。

## 前置條件
- **Java 開發環境：** JDK 8 或更新版本，您選擇的 IDE（IntelliJ、Eclipse 等）。  
- **Aspose.BarCode for Java：** 從 [Aspose.BarCode 下載頁面](https://releases.aspose.com/barcode/java/) 下載最新的 JAR。

## 匯入命名空間
範例需要以下類別。  
`BarCodeReader`、`QualitySettings` 與 `DecodeType` 位於 `com.aspose.barcode` 套件中。  
BarCodeReader 為核心類別，用於從影像中讀取與解碼條碼。  
QualitySettings 提供條碼引擎的預定義效能設定。

```java
import com.aspose.barcode.barcoderecognition.BarCodeReader;
import com.aspose.barcode.barcoderecognition.BarCodeResult;
import com.aspose.barcode.barcoderecognition.QualitySettings;
```

## 高效能 Java 條碼讀取逐步指南

### 步驟 1：設定資源目錄
定義放置範例影像的資料夾。使用絕對路徑可避免程式在不同工作目錄啟動時產生混淆。

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(FasterImageProcessingForBarcodeRecognition.class) + "BarcodeReader/advanced_features/";
```

### 步驟 2：選取包含條碼的影像
將讀取器指向欲解碼的影像。本範例使用 DataMatrix 影像，以示範 2‑D 解碼功能。

```java
// Read code39 barcode from image
String imageFilePath = dataDir + "datamatrix.bmp";
```

### 步驟 3：建立 BarCodeReader 實例
`BarCodeReader` 為 Aspose.BarCode 的核心類別，代表條碼掃描器。它會載入影像、選擇符號類型，並準備解碼流程。

```java
// Create an instance of BarCodeReader and set image and symbology type to recognize
BarCodeReader reader = new BarCodeReader(imageFilePath, DecodeType.DATA_MATRIX);
```

### 步驟 4：啟用高效能模式
呼叫 `reader.setQualitySettings(QualitySettings.getHighPerformance())` 可將引擎切換至最佳化設定，降低 CPU 週期與記憶體使用量。

```java
// Set high performance mode
reader.setQualitySettings(QualitySettings.getHighPerformance());
```

### 步驟 5：微調其他選項（可選）
您仍可調整個別品質設定，以符合影像特性。啟用中值平滑通常能改善噪點影像的結果，且增大 `MedianSmoothingWindowSize` 可協助處理嚴重退化的掃描。

```java
// Set separate options
reader.getQualitySettings().setAllowMedianSmoothing(true);
reader.getQualitySettings().setMedianSmoothingWindowSize(4);
```

### 步驟 6：從影像辨識條碼
執行讀取器並輸出解碼資訊。此步驟完成 **read barcode java** 流程，並回傳條碼文字、類型與信心分數。

```java
// Try to recognize the barcode from the image
for (BarCodeResult result : reader.readBarCodes()) {
    System.out.println("BarCode CodeText: " + result.getCodeText());
    System.out.println("BarCode CodeType: " + result.getCodeTypeName());
}
```

依照上述步驟，您現在擁有一個 **高效能條碼讀取器**，能快速且可靠地處理影像。

## 常見使用情境
- **零售結帳系統**：每小時掃描上千件商品。  
- **倉儲庫存應用程式**：在 Android 裝置上即時回饋。  
- **批次處理管線**：從掃描文件或 PDF 解碼條碼。  
- **工業自動化**：傳送帶相機高速捕捉條碼。

## 常見問題與解決方案
- **未偵測到條碼：** 確認影像路徑正確且條碼未旋轉超過 45°。可考慮增大 `MedianSmoothingWindowSize`。  
- **即使啟用高效能模式仍然緩慢：** 請確認使用最新的 Aspose.BarCode JAR；舊版可能缺乏效能提升。  
- **不支援的符號類型：** 確認傳入的 `DecodeType` 與影像中的條碼相符。Aspose.BarCode 支援 **超過 50 種符號**，包括 Code128、QR Code、DataMatrix 等。  
- **授權相關錯誤：** 若出現授權例外，請確保已套用有效的商業授權——這是 **條碼讀取器授權** 的最佳實踐之一。

## 常見問答

**Q: Aspose.BarCode 是否相容於不同的條碼符號？**  
A: 是的，它支援廣泛的 1‑D 與 2‑D 符號，包括 Code128、QR Code、DataMatrix 等等。

**Q: 我可以同時使用 Aspose.BarCode 進行條碼產生與辨識嗎？**  
A: 當然可以。此函式庫提供完整的 API，讓 Java 應用程式能產生與讀取條碼。

**Q: Aspose.BarCode 有哪些授權方案？**  
A: 有的，您可在 [Aspose.BarCode 購買頁面](https://purchase.aspose.com/buy) 了解各種授權方案。

**Q: 有提供 Aspose.BarCode 的 Java 免費試用版嗎？**  
A: 有，完整功能的試用版可從 [Aspose 下載頁面](https://releases.aspose.com/) 取得。

**Q: 我要如何取得支援或加入社群？**  
A: 請前往官方的 [Aspose.BarCode 論壇](https://forum.aspose.com/c/barcode/13) 獲取協助、範例與討論。

---

**最後更新：** 2026-12-07  
**測試版本：** Aspose.BarCode 24.12 for Java  
**作者：** Aspose

## 相關教學

- [從影像讀取條碼 – 使用 Aspose.BarCode 精通 Java 條碼區域提取](/barcode/java/advanced-settings-and-optimization/extracting-barcode-region-information/)
- [Aspose.Barcode Java – 取得條碼辨識品質百分比](/barcode/java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/)
- [產生條碼 Java – 使用 Aspose.BarCode 設定影像解析度](/barcode/java/advanced-settings-and-optimization/setting-image-resolution-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}