---
category: general
date: 2026-12-22
description: Learn how to generate barcode in Python using the Planet symbology. This
  step‑by‑step guide also shows how to create planet barcode with empty bars.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: en
lastmod: 2026-12-22
og_description: How to generate barcode in Python using Planet symbology. Follow this
  guide to create planet barcode with custom dimensions and empty bars.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: How to generate barcode with a Planet barcode in Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: How to generate barcode with a Planet barcode in Python
url: /python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to generate barcode with a Planet barcode in Python

If you need to know **how to generate barcode** in Python, this guide walks you through the entire process. We'll also show you how to **create planet barcode** with customizable dimensions and empty bars, then save the result as a PNG image.

Generating barcodes programmatically removes the manual step of using a graphic editor and guarantees that every scan is consistent. By the end of this tutorial you will be able to:

* Install the required library.
* Initialise a Planet barcode generator with your own data.
* Adjust the X‑dimension for finer detail.
* Render the barcode with empty (unfilled) bars.
* Save the image to disk and verify the output.

The example uses the **Aspose.BarCode for Python via .NET** library, which supports more than 150 barcode symbologies, including the rarely‑used Planet format.

## Prerequisites

Before you start, make sure you have:

| Requirement | Reason |
|-------------|--------|
| Python 3.9 or newer | The library targets .NET 6+, which is exposed to Python through `pythonnet`. |
| `pip` (Python package manager) | To install the Aspose.BarCode package. |
| A writeable directory for the output image | The script saves a PNG file to this location. |

### Install the Aspose.BarCode package

```bash
pip install aspose-barcode
```

If you encounter a `ImportError` about missing .NET runtime, install the latest .NET 6 SDK from Microsoft’s site and ensure `dotnet` is on your PATH.

## How to generate barcode – complete Python example

The following script is a self‑contained, runnable example that **creates a Planet barcode**, configures empty bars, and writes the image as `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Why each step matters**

1. **Creating the generator** – The `BarcodeGenerator` class is the entry point for any barcode type. By passing `EncodeTypes.PLANET` you tell the library to use the Planet symbology, which is ideal for postal services in some countries.
2. **Setting the X‑dimension** – The `x_dimension.pixels` property controls the width of a single module. A value of `4` yields a higher‑resolution barcode that remains scannable while providing more visual detail.
3. **Empty bar rendering** – Setting `filled_bars` to `False` tells the renderer to draw only the outlines of the bars. This is useful when you need a “hollow” appearance for branding or design constraints.
4. **Saving as PNG** – `BarCodeImageFormat.PNG` produces a lossless image, preserving the crisp edges required for reliable scanning.

### Expected output

Running the script creates a file similar to the one shown below (the image is a placeholder for illustration purposes).

![Planet barcode with empty bars generated by Python](/images/planet-empty-bars.png){: .align-center alt="Python code generating a Planet barcode saved as PNG"}

Open `output/PlanetEmptyBars.png` in any image viewer; you should see a rectangular pattern of unfilled bars representing the numeric string `123456`. Scanning the image with a barcode reader that supports Planet will return the original data.

## Steps to create planet barcode with custom options

If you need to tweak the barcode further, the Aspose.BarCode API offers many additional parameters. Below are common variations you might encounter while **creating planet barcode** images.

### Adjusting image size and background color

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Changing the foreground color

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exporting to other formats

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Handling non‑numeric data

Planet barcodes only accept up to six numeric characters. Attempting to encode `"ABC123"` raises an `ArgumentException`. Validate your input before calling `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Common pitfalls and pro tips

| Pitfall | How to avoid it |
|---------|-----------------|
| **Missing .NET runtime** | Install the latest .NET 6 SDK and verify `dotnet --info` runs without error. |
| **Incorrect data length** | Planet barcodes accept a maximum of six digits; truncate or pad the string as needed. |
| **File permission errors** | Ensure the directory you write to exists and you have write permission. Use `os.makedirs(..., exist_ok=True)` as shown. |
| **Unexpected image size** | The default image size may be too small for printing; explicitly set `image.width` and `image.height`. |
| **Confusing `filled_bars` flag** | `True` renders solid bars; `False` renders outlines. Double‑check the flag for the visual style you need. |

**Pro tip:** When generating many barcodes in a batch, reuse a single `BarcodeGenerator` instance and only update the `code_text` property. This reduces object‑creation overhead and speeds up processing.

## Verify the barcode works

After saving the PNG, you can use any free barcode scanner app (e.g., ZXing Companion) to confirm the data:

1. Open the scanner app on your mobile device.
2. Point the camera at `PlanetEmptyBars.png` displayed on your monitor.
3. The app should display `123456` (or whatever data you encoded).

If the scanner reports an error, check that:

* The image is not compressed (use PNG for lossless quality).
* The X‑dimension is not set too low (values < 2 pixels can become unreadable).
* The barcode data respects Planet’s numeric‑only rule.

## Conclusion

In this tutorial you learned **how to generate barcode** in Python and, specifically, how to **create planet barcode** with empty bars, custom module size, and PNG output. The complete, runnable example demonstrates every required step—from installing the Aspose.BarCode package to verifying the final image.

You can now extend this foundation to:

* Generate other symbologies (QR, Code128, DataMatrix) by swapping `EncodeTypes.PLANET`.
* Integrate barcode generation into a web service or batch‑processing pipeline.
* Customize colors, sizes, and image formats to match your branding guidelines.

Happy coding, and may your scans always be spot‑on!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [How to create planet barcode with filled and empty bars](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}