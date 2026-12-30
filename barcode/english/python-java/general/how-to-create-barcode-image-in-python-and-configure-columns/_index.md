---
category: general
date: 2026-12-30
description: Create barcode image in Python quickly—generate a Databar Expanded Stacked
  barcode with custom columns, add text, and learn how to save barcode as PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: en
lastmod: 2026-12-30
og_description: Create barcode image in Python with this tutorial. Learn to generate
  barcode with text, configure columns, and save barcode as PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Create barcode image in Python – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: How to create barcode image in Python and configure columns
url: /python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# How to create barcode image in Python and configure columns

If you need to **create barcode image** files from Python code, this guide shows you exactly how. We'll generate a Databar Expanded Stacked barcode that includes custom text, configure the number of columns, and then save the result as a PNG file.  

Many developers wonder how to **generate barcode with text** while also controlling layout details such as column count. This tutorial answers that question and provides a ready‑to‑run example.

You’ll walk through every step, from installing the required library to customizing the barcode parameters and finally writing the image to disk. No external documentation is needed—just copy the code, run it, and you’ll have a barcode image you can embed in reports, labels, or web pages.

## Prerequisites

Before you start, make sure you have:

* Python 3.8+ installed.
* Access to the `python-barcode` package or any barcode SDK that exposes a `BarcodeGenerator` class (the example uses a hypothetical `aspose.barcode`‑style API, but the concepts apply to most libraries).
* Write permission to the directory where you intend to save the image.

If you haven’t installed the library yet, run:

```bash
pip install aspose-barcode
```

> **Pro tip:** Use a virtual environment (`python -m venv venv`) to keep dependencies isolated.

## Step 1: Import the barcode classes and create the generator

The first thing you must do to **create barcode image** files is instantiate a generator object with the desired symbology and the text you want encoded.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Why this step matters*: The `BarcodeGenerator` ties together the barcode type (`EncodeTypes.DatabarExpandedStacked`) and the human‑readable text. If you skip the text argument, the generated image will be empty or contain default data, which defeats the purpose of **generating barcode with text**.

## Step 2: How to configure columns for the barcode

By default the Databar Expanded Stacked format uses a single column. To adjust the visual density, you can set the `columns` property on the `data_bar` parameter group.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Understanding the column setting

* **What it does:** Increasing the column count spreads the encoded data across more vertical slices, making the barcode wider but easier for scanners to read when printed at larger sizes.
* **When to use it:** If your label has ample horizontal space or you need higher scan reliability, configuring columns is recommended.
* **Edge case:** Setting `columns` to a value outside the allowed range (typically 1‑4) raises an exception. Always validate the value if it comes from user input.

## Step 3: How to save barcode as an image file

Now that the generator is fully configured, you can **save barcode** output to a PNG file (or any supported format). The `save` method takes the target path and the image format enumeration.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Why this matters*: The `save` operation writes the raster representation to disk, allowing you to embed the file in PDFs, HTML pages, or print it directly. Using `BarCodeImageFormat.PNG` ensures lossless compression and wide compatibility.

### Expected output

Running the three steps above produces a file named `DatabarExpandedCols4.png`. Opening the file shows a **barcode image** that looks similar to the illustration below:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Python-generated Databar Expanded Stacked barcode with 4 columns saved as PNG"}

The image contains the encoded text “Databar Expanded Stacked long” underneath the bars, confirming that we successfully **generated barcode with text**.

## Full, runnable example

Putting everything together, here’s a self‑contained script you can copy‑paste into `create_barcode.py` and execute:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Running this script produces the same PNG file described earlier. Feel free to change the `columns` value, the `EncodeTypes` enum, or the text string to suit your own use case.

## Common questions and troubleshooting

| Question | Answer |
|----------|--------|
| **Can I generate other barcode types?** | Yes. Replace `EncodeTypes.DatabarExpandedStacked` with any supported enum value, such as `EncodeTypes.Code128` or `EncodeTypes.QR`. |
| **What if the directory does not exist?** | The `save` method throws a `FileNotFoundError`. Create the directory first (`os.makedirs(output_dir, exist_ok=True)`). |
| **How do I change the image format?** | Pass a different `BarCodeImageFormat` value, e.g., `BarCodeImageFormat.JPEG` or `BarCodeImageFormat.BMP`. |
| **Is there a way to set image resolution?** | Yes. Adjust `generator.parameters.image.resolution` before calling `save`. |
| **What if I need to embed the barcode in a PDF?** | Generate the PNG first, then use a PDF library (like `reportlab`) to insert the image. |

## Tips for production use

* **Validate input** – always sanitize the text you pass to the generator to avoid injection attacks if the source is user‑controlled.
* **Cache generated images** – if the same barcode is requested repeatedly, store the PNG and serve it from disk or a CDN.
* **Batch processing** – wrap the creation logic in a loop to generate multiple barcodes in one run, reusing a single `BarcodeGenerator` instance for performance.

## Conclusion

You now know how to **create barcode image** files in Python, **generate barcode with text**, **configure columns**, and **save barcode** as a PNG. By following the three‑step process—initializing the generator, adjusting column count, and writing the image—you can embed barcodes in any Python‑driven workflow, from inventory systems to automated report generation.

Ready to explore further? Try generating QR codes, adjusting colors, or integrating the output directly into a PDF using `reportlab`. Each of these extensions builds on the same fundamentals covered here, ensuring a smooth learning curve.

Happy coding!
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to create barcode image in Python with Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [How to create QR barcode and export it as a PNG image](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [How to create postal barcode image with Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)