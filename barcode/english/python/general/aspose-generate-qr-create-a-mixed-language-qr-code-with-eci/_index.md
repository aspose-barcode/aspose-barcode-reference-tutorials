---
category: general
date: 2026-12-03
description: Aspose generate QR code with ECI support in Python – learn how to add
  ECI and build a QR barcode from string containing mixed language text.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: en
lastmod: 2026-12-03
og_description: Aspose generate QR code with ECI in Python. This guide shows how to
  add ECI, create a QR barcode from string, and handle mixed language data.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose generate QR – mixed‑language QR with ECI in Python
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
title: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
url: /python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: create a mixed‑language QR code with ECI in Python

If you need to **aspose generate qr** images that contain more than one language, this guide shows you how to do it in just a few lines of Python. You’ll learn how to add ECI (Extended Channel Identifier) segments, combine plain and encoded text, and finally produce a QR barcode from string that displays both English and Russian characters.

Generating QR codes with mixed language data is a common requirement for international shipping labels, multilingual marketing material, or any application that must embed Unicode text in a single symbol. By the end of this tutorial you will have a fully functional script that creates a QR code with ECI support, and you’ll understand why each step matters.

## Prerequisites

Before you start, make sure you have:

- Python 3.8 or newer installed.
- An active **Aspose.BarCode for Python via .NET** license (the free evaluation works for learning).
- `pip install aspose.barcode` executed in your virtual environment.
- Basic familiarity with QR code standards (optional but helpful).

> **Pro tip:** Keep your Aspose version up‑to‑date; the latest release (as of December 2026) includes bug fixes for ECI handling.

## Step 1: Import the required Aspose namespaces

The first thing you do when you **aspose generate qr** is import the barcode generation classes. Importing only what you need keeps the script lightweight.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` provides the `BarcodeGenerator` class that actually renders the symbol.
- `ExtCodetextBuilder` lets you build **qr code with eci** segments, which is essential for mixed language data.

## Step 2: Build the extended codetext

An **qr barcode from string** can contain plain text, ECI‑encoded text, or a combination of both. The `ExtCodetextBuilder` abstracts the low‑level syntax required by the QR specification.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Why use `add_eci_codetext`?

The **how to add eci** step is crucial because QR codes default to ISO‑8859‑1 encoding. By specifying ECI 26 you tell the decoder that the following bytes are UTF‑8, allowing characters like “Привет” to be interpreted correctly. Skipping this step would result in garbled output on most scanners.

## Step 3: Retrieve the combined extended codetext

Once the builder has both the plain and ECI segments, you extract a single string that the generator can consume.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

The printed value looks similar to:

```
Extended codetext: HELLO[ECI26] – Привет
```

The bracketed part is the internal representation of the ECI segment; you never need to manipulate it manually again.

## Step 4: Generate the QR barcode using Aspose

Now that you have the **qr barcode from string**, pass it to `BarcodeGenerator`. You also specify the encode type (`QR`) and optionally set image dimensions or error correction level.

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

### What the code does

- `EncodeTypes.QR` tells Aspose to use the QR symbology.
- `error_correction = H` maximizes redundancy, which is helpful when the QR contains multilingual data.
- The `save` method writes a PNG file that you can open in any image viewer.

## Step 5: Verify the result

Open `qr_extended.png` with a smartphone scanner or an online QR decoder that supports ECI (e.g., ZXing’s online demo). You should see:

```
HELLO – Привет
```

Both the English word **HELLO** and the Russian greeting **Привет** appear correctly, confirming that the **qr code with eci** was generated successfully.

## Common pitfalls and how to avoid them

| Issue | Cause | Fix |
|-------|-------|-----|
| Garbled Russian text | Missing or wrong ECI value | Use `add_eci_codetext(26, ...)` for UTF‑8 |
| Scanner cannot read the code | Low error correction level | Set `error_correction` to `Q` or `H` |
| File not saved | Directory does not exist | Create the target folder (`os.makedirs("output", exist_ok=True)`) before saving |
| Aspose import error | Incorrect package version | Upgrade with `pip install --upgrade aspose.barcode` |

## Extending the example

You can add more language segments by calling `add_eci_codetext` repeatedly:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Each call appends another ECI segment, allowing you to create a truly **mixed language qr** that contains English, Russian, Japanese, and Chinese in a single symbol.

## Full script for quick copy‑paste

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

Run the script with `python generate_qr.py`. The output image will be located in the `output` folder.

## Conclusion

You now know how to **aspose generate qr** codes that combine plain and ECI‑encoded segments, enabling a **qr barcode from string** that contains mixed language content. By using `ExtCodetextBuilder` and the `add_eci_codetext` method, you can reliably create a **qr code with eci** for any Unicode text you need.

Next, explore other Aspose features such as custom colors, logo embedding, or batch generation of QR codes from CSV data. Those topics naturally extend the concepts covered here and let you build robust, multilingual barcode solutions for production environments.

---


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}