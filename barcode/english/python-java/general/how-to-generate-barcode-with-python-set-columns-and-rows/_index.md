---
category: general
date: 2026-12-22
description: Learn how to generate barcode in Python, set columns, set rows, and save
  the image using a barcode generator.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator python
language: en
lastmod: 2026-12-22
og_description: How to generate barcode in Python, configure columns and rows, and
  export as PNG with a barcode generator.
og_image_alt: Python code generating a Databar Expanded Stacked barcode saved as PNG
og_title: How to generate barcode with Python – set columns & rows
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  headline: How to generate barcode with Python, set columns and rows
  type: TechArticle
- description: Learn how to generate barcode in Python, set columns, set rows, and
    save the image using a barcode generator.
  name: How to generate barcode with Python, set columns and rows
  steps:
  - name: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
    text: '**Validate input** – never trust external data for `columns` and `rows`.
      Ensure they fall within the allowed range.'
  - name: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
    text: '**Cache generated images** – if the same barcode is requested repeatedly,
      store the PNG on disk or in memory to avoid recomputation.'
  - name: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
    text: '**Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create
      a new instance per request in a web service.'
  - name: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
    text: '**Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU.
      For batch processing, consider reusing a single generator and only updating
      the `text` property.'
  type: HowTo
tags:
- barcode
- python
- image generation
title: How to generate barcode with Python, set columns and rows
url: /python-java/general/how-to-generate-barcode-with-python-set-columns-and-rows/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to generate barcode with Python, set columns and rows

If you need to **how to generate barcode** in a Python application, this guide shows you the complete workflow. You’ll see how to set columns, how to set rows, and how to export the result as a PNG file using a popular barcode‑generator library.

Creating barcodes programmatically removes the manual steps of using a desktop tool and lets you embed the images directly into reports, invoices, or mobile apps. The example below uses the `aspose-barcode` package, which supports the Databar Expanded Stacked format, but the concepts apply to any library that exposes a `BarcodeGenerator`‑style API.

## Prerequisites

Before you start, make sure you have:

* Python 3.8 or newer installed.
* A pip‑compatible environment (virtualenv, conda, or the system interpreter).
* Internet access to install the `aspose-barcode` package (or any other barcode generator that follows the same pattern).

```bash
pip install aspose-barcode
```

> **Pro tip:** If you prefer a pure‑Python implementation, the `python-barcode` package also works, but it does not currently support the Databar Expanded Stacked symbology used in this tutorial.

## Step 1: Import the library and create a generator (how to generate barcode)

The first step is to import the required classes and instantiate a `BarcodeGenerator`. The constructor takes two arguments: the barcode type (`EncodeTypes.DatabarExpandedStacked`) and the text you want to encode.

```python
from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat

# Create a generator for a Databar Expanded Stacked barcode with the desired text
generator = BarCodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long"
)
```

*Why this matters:* Instantiating the generator allocates the internal rendering engine and prepares it to accept layout parameters. Without this object you cannot modify columns or rows.

## Step 2: Configure the barcode layout – set 4 columns and 3 rows (how to set columns, how to set rows)

Most 2‑D barcodes expose layout properties such as the number of columns and rows. In the Aspose API these are accessed through `generator.parameters.barcode.data_bar`.

```python
# Set 4 columns
generator.parameters.barcode.data_bar.columns = 4

# Set 3 rows
generator.parameters.barcode.data_bar.rows = 3
```

*Why you should set columns and rows:* The Databar Expanded Stacked format can encode more data when you increase its matrix size. Adjusting columns and rows lets you balance readability against the amount of information stored.

### Understanding column and row limits

* **Maximum columns:** 9 (depends on the symbology version).
* **Maximum rows:** 9.
* **Minimum values:** 1 column and 1 row.

If you request a value outside these ranges, the library throws a `ValueError`. Always validate user input before applying it.

## Step 3: Save the generated barcode as a PNG image (barcode generator python)

After configuring the layout, you can render the barcode to an image file. The `save` method takes the target path and the desired image format.

```python
# Save the generated barcode as a PNG image
output_path = "output/DatabarExpandedStacked_4x3.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Why PNG:* PNG preserves lossless quality, which is essential for scanners that rely on crisp edges. If you need a smaller file, you can switch to `BarCodeImageFormat.Jpeg`, but be aware of compression artifacts.

### Expected output

Opening `DatabarExpandedStacked_4x3.png` will show a high‑contrast black‑on‑white barcode with a 4 × 3 matrix. Scanning the image with a standard barcode reader should return the original text `"Databar Expanded Stacked long"`.

![Python barcode generator output showing Databar Expanded Stacked barcode](https://example.com/images/databar-expanded-stacked.png){.align-center alt="Python barcode generator output showing Databar Expanded Stacked barcode"}

## Full, runnable script

Putting all the pieces together gives you a single script you can copy, paste, and run:

```python
# -*- coding: utf-8 -*-
"""
How to generate barcode in Python, set columns and rows,
and save as PNG using Aspose.BarCode.
"""

from aspose.barcode import BarCodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    out_dir = "output"
    os.makedirs(out_dir, exist_ok=True)

    # Step 1: create the generator (how to generate barcode)
    generator = BarCodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Step 2: configure layout (how to set columns, how to set rows)
    generator.parameters.barcode.data_bar.columns = 4  # set 4 columns
    generator.parameters.barcode.data_bar.rows = 3     # set 3 rows

    # Step 3: save as PNG (barcode generator python)
    output_file = os.path.join(out_dir, "DatabarExpandedStacked_4x3.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"Barcode generated and saved to: {output_file}")

if __name__ == "__main__":
    main()
```

Running the script produces the PNG file described earlier. You can change the `columns` and `rows` values to experiment with different matrix sizes.

## Common variations and edge cases

| Situation | What to change | Why |
|-----------|----------------|-----|
| **Different symbology** | Replace `EncodeTypes.DatabarExpandedStacked` with `EncodeTypes.QR` or `EncodeTypes.Code128`. | Allows you to generate QR codes, Code‑128, etc., using the same generator pattern. |
| **Dynamic text** | Pass a variable instead of the hard‑coded string. | Useful when encoding order numbers, URLs, or user IDs. |
| **Custom colors** | Use `generator.parameters.barcode.back_color = Color.White` and `generator.parameters.barcode.fore_color = Color.Blue`. | Improves visual integration with brand guidelines. |
| **Error handling** | Wrap the generation block in `try/except` to catch `ValueError` for invalid column/row numbers. | Prevents crashes when user input is out of range. |

## Tips for production use

1. **Validate input** – never trust external data for `columns` and `rows`. Ensure they fall within the allowed range.
2. **Cache generated images** – if the same barcode is requested repeatedly, store the PNG on disk or in memory to avoid recomputation.
3. **Thread safety** – `BarcodeGenerator` instances are not thread‑safe. Create a new instance per request in a web service.
4. **Performance** – Rendering a barcode takes ~10‑30 ms on a modern CPU. For batch processing, consider reusing a single generator and only updating the `text` property.

## Conclusion

You now know **how to generate barcode** in Python, how to **set columns**, how to **set rows**, and how to save the result with a **barcode generator python** library. The complete script demonstrates the end‑to‑end flow—from installing the package to producing a PNG file ready for scanning.

Next, explore related topics such as **how to generate QR codes in Python**, **how to embed barcodes in PDF reports**, or **how to create barcodes on the fly in a Flask API**. Each of these builds on the same fundamental steps covered here, so you can extend the solution with confidence.

Happy coding, and may your scans always be error‑free!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to generate barcode images in Python using Aspose.BarCode](/barcode/english/python-java/general/how-to-generate-barcode-images-in-python-using-aspose-barcod/)
- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}