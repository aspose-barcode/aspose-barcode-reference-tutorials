---
category: general
date: 2026-12-30
description: Barcode generator python tutorial shows how to generate a Planet barcode,
  create empty bars, and save the barcode image as PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: en
lastmod: 2026-12-30
og_description: Barcode generator python lets you generate a Planet barcode, configure
  empty bars, and save the barcode image. Follow this step‑by‑step tutorial to master
  barcode creation in Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Barcode generator python – full guide to creating a Planet barcode
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Barcode generator python: generate a Planet barcode'
url: /python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Barcode generator python: generate a Planet barcode

If you need to **generate a Planet barcode** from Python code, **barcode generator python** makes it straightforward. This tutorial shows exactly **how to generate planet barcode** with empty bars and how to **barcode image save** the result as a PNG file.

You’ll learn how to:

* Install the Aspose.BarCode library for Python.
* Create a **planet barcode** using the generator.
* Adjust bar width and switch to empty (unfilled) bars.
* Save the barcode image with the **barcode image save** method.
* Extend the example for different sizes, formats, or custom data.

The guide assumes basic Python knowledge and a working development environment (Python 3.8+ recommended).

---

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| Python 3.8 or newer | The Aspose.BarCode Python package targets Python 3.8+. |
| `pip` (Python package manager) | Needed to install the barcode library. |
| Write permission to a folder where the PNG will be stored | The **barcode image save** step writes a file to disk. |

If you meet these prerequisites, you’re ready to start.

---

## Step 1 – install the barcode library

The most reliable way to get **barcode generator python** is via PyPI. Run the following command in your terminal:

```bash
pip install aspose-barcode
```

The `aspose-barcode` package bundles the `BarcodeGenerator` class used throughout this tutorial. After installation, you can import the necessary symbols:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Pro tip:** Use a virtual environment (`python -m venv venv`) to keep dependencies isolated from other projects.

---

## Step 2 – create planet barcode with barcode generator python

Now that the library is available, instantiate the generator with the **planet barcode** format and the data you want to encode:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* tells the generator to use the Planet symbology, which is commonly used for postal services. The second argument is the raw data string; you can replace `"123456"` with any numeric string that matches Planet’s specifications.

---

## Step 3 – how to create empty barcode – configure empty (unfilled) bars

A typical Planet barcode prints solid bars, but many postal systems require **empty bars** (bars that are not filled). The following line toggles that behavior:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Setting `filled_bars` to `False` instructs the renderer to draw only the outlines of each bar, leaving the interior transparent. This is the core of **how to create empty barcode** in the Planet format.

---

## Step 4 – set bar width (pixels) for better readability

You can control the visual weight of each bar using the `x_dimension` property. A value of `4` pixels works well for most screen displays:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

If you need a finer or coarser appearance, adjust the integer value accordingly. Larger numbers produce thicker bars, which can be helpful when printing on low‑resolution printers.

---

## Step 5 – barcode image save – export the barcode to PNG

Finally, write the generated image to disk. The **barcode image save** method accepts the target path and the desired image format:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Make sure the `output` directory exists before running the script, or Python will raise a `FileNotFoundError`. You can create the folder programmatically:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

The resulting PNG file contains an empty‑bar Planet barcode that looks like this (illustrative only):

![barcode generator python example output showing empty Planet barcode PNG](https://example.com/planet-empty.png "Empty Planet barcode generated by barcode generator python")

*Alt text: barcode generator python example output showing empty Planet barcode PNG.*

---

## Full working example

Putting everything together, here is a complete, runnable script that demonstrates **how to generate planet barcode**, **create planet barcode** with empty bars, and **barcode image save** the result:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Running `python full_example.py` creates `output/PostalPlanetEmptyBars.png`. Open the file with any image viewer to verify that the barcode is rendered correctly.

---

## Common questions & edge‑case handling

| Question | Answer |
|----------|--------|
| **Can I generate a filled Planet barcode?** | Set `filled=True` (or omit the line) to use solid bars. |
| **What formats are supported for `barcode image save`?** | Aspose.BarCode supports PNG, JPEG, BMP, GIF, TIFF, and SVG. Change `BarCodeImageFormat.PNG` to another enum value. |
| **What if my data contains non‑numeric characters?** | Planet barcode only accepts numeric data. Supplying letters will raise a validation error. |
| **How do I change the image size without affecting bar width?** | Adjust `generator.parameters.image.width` and `height` properties; the bars will scale proportionally. |
| **Is there a way to add a human‑readable caption?** | Use `generator.parameters.caption.visible = True` and set `generator.parameters.caption.text = "Your text"` before saving. |

---

## Tips for production use

* **Cache the generator** if you need to create many barcodes with the same settings; re‑using the instance reduces overhead.
* **Validate input** before calling `generate_planet_barcode` to avoid runtime exceptions.
* **Batch processing**: Loop over a list of data strings and write each PNG to a uniquely named file.
* **Performance**: For large batches, consider
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Complete barcode generator tutorial for creating a Planet barcode in Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [How to save PNG from a barcode generator example in Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)