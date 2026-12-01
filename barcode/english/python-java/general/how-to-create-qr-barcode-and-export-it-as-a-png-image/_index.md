---
category: general
date: 2026-11-30
description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
  QR, generate micro QR, and create QR image with Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: en
lastmod: 2026-11-30
og_description: Create QR barcode in C# and save it as a PNG image. Follow this step‑by‑step
  guide to learn how to generate QR, generate micro QR, and create QR image.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: How to create QR barcode and export it as a PNG image
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: How to create QR barcode and export it as a PNG image
url: /python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create QR barcode and export it as a PNG image

If you need to **create QR barcode** in a .NET application, this guide shows you exactly **how to generate QR** codes, configure a **Micro QR** version, and **create QR image** files that can be used in reports, mobile apps, or printed materials. The solution works with the latest Aspose.BarCode for .NET (v23.9) and requires only a few lines of C# code.

You’ll finish this tutorial with a ready‑to‑use PNG file that contains a Micro QR (M4) encoding the text “ASPOSE”. The same approach works for any string, any QR version, and any supported image format.

## Prerequisites

Before writing code, make sure you have:

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK or later | Provides the runtime for C# projects. |
| Visual Studio 2022 (or any IDE that supports .NET) | Makes project creation and debugging easier. |
| Aspose.BarCode for .NET NuGet package | Supplies the `BarcodeGenerator` class used in the example. |
| Write permission to the target folder | Required for `qrGenerator.Save(...)` to succeed. |

You can add the NuGet package with the following CLI command:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** If you work in a CI/CD pipeline, pin the package version to avoid unexpected breaking changes.

## Step 1: Initialize the QR barcode generator

The first line creates a `BarcodeGenerator` instance that knows it must produce a QR code (`EncodeTypes.QR`) and that the encoded payload is the string `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Why this matters:**  
`EncodeTypes.QR` tells the library to use the QR symbology. If you omitted this argument, the generator would fall back to the default (Code128), and the resulting image would not be scannable as a QR code.

## Step 2: Define the module size (pixel dimension)

A QR code consists of square modules. The `XDimension` property controls how many pixels each module occupies. Setting it to `4` yields a 4 × 4 pixel module, which balances readability on screen and file size.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Why this matters:**  
If the module size is too small (e.g., 1 pixel), the code may become unreadable on low‑resolution displays. Conversely, a very large module (e.g., 10 pixels) inflates the image size without adding practical benefit.

## Step 3: Choose the Micro QR version you need

Micro QR codes come in four versions (M1‑M4). Version M4 can store up to 35 numeric characters or 21 alphanumeric characters, making it ideal for short identifiers. The following line forces the generator to use **Micro QR version M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Why this matters:**  
Without explicitly setting the version, the library picks the smallest version that fits the data. For deterministic layouts—especially when you need a known module count for alignment with other graphics—specifying `VersionM4` guarantees the same dimensions every time.

## Step 4: Save the barcode as a PNG image

The final step writes the generated QR code to disk. PNG is loss‑less, which preserves the crisp edges required for reliable scanning.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important:** Replace `YOUR_DIRECTORY` with an absolute or relative path that exists on the machine running the code. The `Save` method will throw a `DirectoryNotFoundException` if the folder does not exist.

### Expected output

After the program runs, you’ll find a file named **QRVersionM4.png** in the target folder. Opening it in any image viewer shows a clean Micro QR (M4) encoding the word “ASPOSE”. Scanning the image with a smartphone QR reader returns the same text.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Image alt text (for SEO & accessibility):* **QR barcode generated with Aspose.BarCode showing how to create QR barcode and save it as a PNG image**.

## Full, runnable example

Below is a self‑contained console application that puts all four steps together. Copy the code into a new `Program.cs` file, restore NuGet packages, and run it.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Explanation of the full example**

* The `using` statements import the Aspose.BarCode namespace.
* All configuration is performed through the `Parameters` property, which groups barcode‑specific settings.
* The `Save` method receives two arguments: the file name (including path) and the desired image format (`BarCodeImageFormat.Png`).

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

and creates the image file in the same folder as the executable.

## Handling common variations

| Situation | What to change | Reason |
|-----------|----------------|--------|
| **Different payload** | Replace `"ASPOSE"` with any UTF‑8 string (e.g., `"https://example.com"`). | QR codes can encode URLs, contact info, or any short text. |
| **Larger QR version** | Set `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (or any non‑Micro version). | Needed when the data exceeds the capacity of Micro QR. |
| **Higher resolution** | Increase `XDimension.Pixels` to `6` or `8`. | Useful for printing on large surfaces where each module must be clearly visible. |
| **Different image format** | Use `BarCodeImageFormat.Jpeg` or `BarCodeImageFormat.Bmp`. | JPEG reduces file size for web use, BMP may be required by legacy systems. |
| **Transparent background** | Set `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Allows the QR code to be placed over colored UI elements without a white box. |

### Edge‑case considerations

* **Directory permissions:** If the application runs under a restricted service account, ensure the target folder grants write access.
* **Unicode characters:** Aspose.BarCode supports UTF‑8, but some older scanners may not handle certain scripts. Test with the intended scanner hardware.
* **Version‑auto selection:** When you omit the `QrVersion` setting, the library picks the smallest fitting version. This is convenient for dynamic data but makes the final image size unpredictable.

## Best practices for production code

1. **Validate input length** before assigning it to the generator. If the string exceeds the capacity of the chosen version, the library throws an exception.
2. **Wrap the generation in a `try/catch` block** to surface meaningful errors (e.g., out‑of‑memory, invalid path).
3. **Cache the generator** if you need to produce many QR codes with the same settings; only the payload string needs to change.
4. **Dispose of the generator** when done (it implements `IDisposable`) to free native resources:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusion

You now know how to **create QR barcode**, control its size, select a **Micro QR** version, and **create QR image** files in C#. By following the four steps—initialization, module sizing, version selection, and saving—you can embed QR codes anywhere your application needs them, from email attachments to on‑screen overlays.

Next, explore related topics such as **how to generate QR** codes with different error‑correction levels, embedding logos inside QR symbols, or batch‑generating QR images from a CSV list. Each of these builds on the fundamentals covered here and can be implemented with the same Aspose.BarCode API.

Feel free to experiment with larger modules, alternative formats, or dynamic data sources. If you run into questions, the Aspose.BarCode documentation and community forums provide detailed examples and troubleshooting tips. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}