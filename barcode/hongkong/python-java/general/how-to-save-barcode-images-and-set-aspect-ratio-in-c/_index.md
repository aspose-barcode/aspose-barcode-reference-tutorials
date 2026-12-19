---
category: general
date: 2026-12-19
description: 學習如何在 C# 中儲存條碼圖像，並了解如何為 DataBar Stacked Omnidirectional 條碼設定長寬比，附帶完整可執行的範例。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: zh-hant
lastmod: 2026-12-19
og_description: 如何在 C# 中儲存條碼圖像，以及如何為 DataBar Stacked Omnidirectional 條碼設定長寬比 – 完整程式碼的逐步教學。
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: 如何在 C# 中儲存條碼圖像並設定長寬比
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: 如何在 C# 中儲存條碼圖片並設定長寬比
url: /zh-hant/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中儲存條碼影像並設定長寬比

如果您想了解 **如何在 C# 中儲存條碼** 影像，本指南將一步步說明。 我們同時會說明 **如何為 DataBar Stacked Omnidirectional 條碼設定長寬比**，讓您能控制產生符號的視覺密度。 完成本教學後，您將在自行選擇的資料夾中得到兩個 PNG 檔案——每個檔案都有不同的長寬比。

本教學假設您已安裝最新版的 Aspose.BarCode for .NET 並具備 C# 基礎知識。 不需要任何外部服務，全部在本機執行。 您將學會：

* 安全地定義輸出目錄。
* 使用範例資料產生 DataBar Stacked Omnidirectional 條碼。
* 調整最小條寬（X‑Dimension）以獲得清晰的渲染。
* 變更 DataBar 符號的 **長寬比**。
* 使用正確的影像格式將條碼儲存為 PNG 檔案。

---

## 如何在 C# 中儲存條碼影像

第一步是為儲存檔案做好環境準備。 以下程式碼會在輸出資料夾不存在時自動建立，然後初始化條碼產生器。

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**為什麼這很重要：**  
*以程式方式建立資料夾* 可避免在呼叫 `Save` 時拋出 `FileNotFoundException`。 `XDimension` 設定控制最小條寬，直接影響儲存影像的可讀性。

---

## 如何為 DataBar 條碼設定長寬比

DataBar 符號允許透過 **AspectRatio** 屬性控制高寬比例。 調整此值會改變條碼的「高度」感受，而不會影響編碼資料。

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**為什麼要設定長寬比：**  
預設的長寬比可能會讓條碼在某些掃描器或列印流程中顯得過於壓縮。 調整比例後，您可以：

* 增加垂直空間以提升掃描容差（`AspectRatio = 30`）。
* 在需要緊湊標籤時減少垂直空間（`AspectRatio = 15`）。

**邊緣案例提示：** 超出 10–40 範圍的值可能導致變形或渲染錯誤。 請務必使用目標掃描器測試產生的影像。

---

## 完整、可執行的範例

以下是完整程式，您可以直接複製、貼上並執行。 內含所有必要的 `using` 指令、資料夾處理、條碼設定與儲存邏輯。

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**預期輸出**

執行程式後會在 `~/Desktop/Barcodes` 產生兩個 PNG 檔案：

* `DatabarAspectRatio15.png` – 較為緊湊的條碼。
* `DatabarAspectRatio30.png` – 具有較多垂直間距的較高條碼。

兩個檔案皆編碼相同資料 `(01)12345678901231`，可被任何支援 DataBar 的讀取器掃描。

---

## 常見陷阱與實用技巧

| 問題 | 如何避免 / 修正 |
|------|----------------|
| **輸出資料夾不存在** | 如範例所示使用 `Directory.CreateDirectory`；此方法具冪等性。 |
| **寫入權限不足** | 儲存至使用者可寫入的位置（例如 Desktop 或 `Environment.SpecialFolder.MyDocuments`）。 |
| **影像格式錯誤** | `BarCodeImageFormat.Png` 產生無損影像；只有在檔案大小成問題時才改用 `Jpeg`。 |
| **長寬比超出範圍** | 保持值在 10 到 40 之間；以您的掃描器測試以找出最佳比例。 |
| **條碼模糊** | 提升 `XDimension.Pixels`（例如 3 或 4）以獲得更高解析度，特別是列印媒介。 |

---

## 結論

現在您已掌握 **如何在 C# 中儲存條碼** 影像以及 **如何為 DataBar Stacked Omnidirectional 符號設定長寬比**。 完整範例示範了資料夾準備、條碼建立、長寬比調整與檔案儲存——全部在單一自包含程式中完成。

接下來您可以探索：

* 產生其他條碼類型（`EncodeTypes.QR`, `EncodeTypes.Code128` 等）。
* 匯出至其他格式（`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`）。
* 依輸出解析度動態調整 `XDimension`。
* 將產生的影像整合至 PDF 或報表中。

歡迎嘗試不同的長寬比與影像格式，以符合您專案的掃描需求。 祝開發順利！

## 接下來您可以學習什麼？

以下教學與本指南緊密相關，能進一步深化您所學的技巧。 每篇資源皆提供完整可執行的程式碼範例與逐步說明，協助您掌握更多 API 功能並在實際專案中探索不同實作方式。

- [How to generate barcode image in C# with DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [How to create barcode image and adjust its aspect ratio in C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [How to save barcode images in C# using the BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}