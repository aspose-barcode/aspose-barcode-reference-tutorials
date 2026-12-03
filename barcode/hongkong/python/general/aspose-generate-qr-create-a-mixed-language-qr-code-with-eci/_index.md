---
category: general
date: 2026-12-03
description: Aspose 於 Python 中產生支援 ECI 的 QR 碼 – 學習如何加入 ECI，並從包含混合語言文字的字串建立 QR 條碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: zh-hant
lastmod: 2026-12-03
og_description: Aspose 在 Python 中產生帶 ECI 的 QR 碼。本指南說明如何加入 ECI、從字串建立 QR 條碼，以及處理混合語言資料。
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose 產生 QR – 含 ECI 的混合語言 QR（Python）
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
title: Aspose 產生 QR：在 Python 中使用 ECI 建立混合語言 QR 碼
url: /zh-hant/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR：在 Python 中使用 ECI 建立混合語言 QR 代碼

如果您需要 **aspose generate qr** 圖像，且其中包含多種語言，本指南將向您展示如何僅用幾行 Python 代碼完成。您將學會如何加入 ECI（Extended Channel Identifier）段落、結合純文字與編碼文字，最終產生一個顯示英語與俄語字元的 QR 條碼字串。

產生含有混合語言資料的 QR 代碼是國際運輸標籤、多語言行銷素材，或任何必須在單一符號中嵌入 Unicode 文字的應用程式的常見需求。完成本教學後，您將擁有一個完整可運作的腳本，能建立支援 ECI 的 QR 代碼，並了解每一步的意義。

## 前置條件

- 已安裝 Python 3.8 或更新版本。
- 具備有效的 **Aspose.BarCode for Python via .NET** 授權（免費評估版可用於學習）。
- 在您的虛擬環境中執行 `pip install aspose.barcode`。
- 基本了解 QR 代碼標準（非必須，但有助於理解）。

> **專業提示：** 請保持 Aspose 版本為最新；截至 2026 年 12 月的最新發行版已修正 ECI 處理相關的錯誤。

## Step 1：匯入所需的 Aspose 命名空間

當您 **aspose generate qr** 時，第一件事就是匯入條碼產生類別。只匯入必要的元件可讓腳本保持輕量。

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` 提供實際渲染符號的 `BarcodeGenerator` 類別。
- `ExtCodetextBuilder` 讓您建構 **qr code with eci** 段落，這對混合語言資料至關重要。

## Step 2：建構擴充的 codetext

一個 **qr barcode from string** 可以包含純文字、ECI 編碼文字，或兩者的組合。`ExtCodetextBuilder` 抽象化了 QR 規範所需的低階語法。

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### 為何使用 `add_eci_codetext`？

**how to add eci** 步驟相當關鍵，因為 QR 代碼預設使用 ISO‑8859‑1 編碼。指定 ECI 26 後，您告訴解碼器後續位元組為 UTF‑8，從而正確解讀「Привет」等字元。若省略此步，絕大多數掃描器會顯示亂碼。

## Step 3：取得合併後的擴充 codetext

當建構器同時擁有純文字與 ECI 段落時，您即可提取單一字串供產生器使用。

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

列印出的值大致如下：

```
Extended codetext: HELLO[ECI26] – Привет
```

方括號內的部分是 ECI 段落的內部表示；您之後不需要再手動操作它。

## Step 4：使用 Aspose 產生 QR 條碼

既然已取得 **qr barcode from string**，即可將其傳入 `BarcodeGenerator`。同時指定編碼類型（`QR`），並可選擇設定影像尺寸或錯誤更正等級。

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

### 程式碼說明

- `EncodeTypes.QR` 告訴 Aspose 使用 QR 符號。
- `error_correction = H` 提高冗餘度，對於包含多語言資料的 QR 代碼特別有幫助。
- `save` 方法會寫入 PNG 檔，您可使用任何影像檢視器開啟。

## Step 5：驗證結果

使用智慧手機掃描器或支援 ECI 的線上 QR 解碼器（例如 ZXing 的線上示範）開啟 `qr_extended.png`。您應該會看到：

```
HELLO – Привет
```

英文字 **HELLO** 與俄文問候 **Привет** 均正確顯示，證實 **qr code with eci** 已成功產生。

## 常見問題與避免方式

| 問題 | 原因 | 解決方式 |
|------|------|----------|
| 俄文顯示為亂碼 | 缺少或使用錯誤的 ECI 值 | 使用 `add_eci_codetext(26, ...)` 以取得 UTF‑8 |
| 掃描器無法讀取代碼 | 錯誤更正等級過低 | 將 `error_correction` 設為 `Q` 或 `H` |
| 檔案未儲存 | 目錄不存在 | 在儲存前建立目標資料夾（`os.makedirs("output", exist_ok=True)`） |
| Aspose 匯入錯誤 | 套件版本不正確 | 使用 `pip install --upgrade aspose.barcode` 進行升級 |

## 延伸範例

您可以多次呼叫 `add_eci_codetext` 以加入更多語言段落：

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

每次呼叫都會在字串中加入另一個 ECI 段落，讓您能建立真正的 **mixed language qr**，同時容納英語、俄語、日語與中文等多種文字於單一符號中。

## 完整腳本（可直接複製貼上）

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

使用 `python generate_qr.py` 執行腳本。輸出影像會放在 `output` 資料夾內。

## 結論

現在您已掌握如何 **aspose generate qr** 代碼，結合純文字與 ECI 編碼段落，從而產生包含混合語言內容的 **qr barcode from string**。透過 `ExtCodetextBuilder` 與 `add_eci_codetext` 方法，您可以可靠地為任何 Unicode 文字建立 **qr code with eci**。

接下來，您可以探索 Aspose 的其他功能，例如自訂顏色、嵌入商標，或從 CSV 資料批次產生 QR 代碼。這些主題自然延伸本教學的概念，讓您在生產環境中構建穩健的多語言條碼解決方案。

---


## 接下來該學什麼？

以下教學與本指南所示技術密切相關，並在此基礎上進一步延伸。每個資源皆包含完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [如何在 Python 中使用 Aspose.Barcode 產生 QR 代碼圖像 – 完整指南](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [使用 extcodetextbuilder aspose：產生混合 ECI 文字的 QR 代碼](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [如何使用 Aspose.Barcode Python 產生帶 ECI 的條碼](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}