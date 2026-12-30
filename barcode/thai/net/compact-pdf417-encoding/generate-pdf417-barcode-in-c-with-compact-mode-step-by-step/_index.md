---
category: barcode
date: 2026-12-30
description: สร้างบาร์โค้ด PDF417 ด้วย C# อย่างรวดเร็ว เรียนรู้วิธีเปิดใช้งานโหมดคอมแพคต์
  ตั้งค่าจำนวนคอลัมน์ และบันทึกผลลัพธ์เป็นภาพ PNG
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: th
lastmod: 2026-12-30
og_description: สร้างบาร์โค้ด PDF417 ด้วย C# โดยใช้ Aspose.BarCode คู่มือนี้แสดงวิธีเปิดโหมดคอมแพคต์
  ตั้งค่าคอลัมน์ และสร้างภาพ PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: สร้างบาร์โค้ด PDF417 ด้วย C# – บทแนะนำโหมดคอมแพคท์
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: สร้างบาร์โค้ด PDF417 ด้วย C# ในโหมดคอมแพคท์ – คู่มือแบบทีละขั้นตอน
url: /th/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# สร้างบาร์โค้ด PDF417 ด้วย C# ในโหมดคอมแพคท์ – คู่มือแบบขั้นตอน

หากคุณต้อง **สร้างบาร์โค้ด PDF417 ด้วย C#** คู่มือนี้จะพาคุณผ่านโซลูชันที่พร้อมใช้งานและทำงานได้ครบถ้วน คุณจะได้เห็นว่าไลบรารี Aspose.BarCode สร้างสัญลักษณ์ PDF417 แบบคอมแพคท์อย่างไร ปรับขนาดโมดูลได้อย่างไร และบันทึกผลลัพธ์เป็นไฟล์ PNG

การสร้างบาร์โค้ด PDF417 เป็นเรื่องปกติเมื่อคุณต้องเข้ารหัสข้อมูลจำนวนมากสำหรับตั๋ว, บอร์ดดิ้งพาส, หรือป้ายสินค้าคงคลัง เมื่อจบบทเรียนนี้คุณจะมีโปรแกรมคอนโซลแบบสแตนด์อโลนที่สร้างภาพบาร์โค้ด PDF417 แบบคอมแพคท์ด้วยเพียงไม่กี่บรรทัดของโค้ด

## สิ่งที่บทเรียนนี้ครอบคลุม

* การติดตั้งแพ็กเกจ **Aspose.BarCode** จาก NuGet  
* การกำหนดค่า X‑dimension (ขนาดโมดูล) และจำนวนคอลัมน์  
* การเปิดใช้งานโหมดคอมแพคท์โดยการตัดสัญลักษณ์  
* การบันทึกบาร์โค้ดเป็นภาพ PNG และตรวจสอบผลลัพธ์  

**ข้อกำหนดเบื้องต้น**: .NET 6+ SDK, IDE ที่รองรับ C# (Visual Studio, VS Code, Rider) และการเชื่อมต่ออินเทอร์เน็ตเพื่อดาวน์โหลดแพ็กเกจ NuGet ไม่จำเป็นต้องมีประสบการณ์กับบาร์โค้ดมาก่อน

## ขั้นตอนที่ 1: ติดตั้งไลบรารี Aspose.BarCode

เปิดเทอร์มินัลในโฟลเดอร์โปรเจกต์ของคุณและรัน:

```bash
dotnet add package Aspose.BarCode
```

แพ็กเกจ `Aspose.BarCode` จะให้คลาส `BarcodeGenerator`, `EncodeTypes` และ enum `BarCodeImageFormat` ที่ใช้ในตัวอย่าง

## ขั้นตอนที่ 2: สร้างโครงสร้างของแอปพลิเคชันคอนโซล

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### ทำไมแต่ละบรรทัดจึงสำคัญ

* **Initialise the generator** – `EncodeTypes.Pdf417` เลือกสัญลักษณ์ PDF417 ตัวอย่างข้อความแสดงการสนับสนุน Unicode; PDF417 สามารถเข้ารหัสชุดอักขระ 8‑bit ใดก็ได้  
* **X‑dimension** – ควบคุมขนาดจริงของแต่ละโมดูล (สี่เหลี่ยมสีดำหรือสีขาวที่เล็กที่สุด) ค่า `2` พิกเซลให้ภาพคมชัดที่เหมาะกับหน้าจอส่วนใหญ่  
* **Columns** – ปรับความกว้างของบาร์โค้ด คอลัมน์น้อยทำให้สัญลักษณ์แคบลงแต่เพิ่มจำนวนแถว  
* **Compact mode** – การตั้งค่า `Truncate = true` จะลบแถวเติมที่ไม่จำเป็นออก ทำให้สัญลักษณ์กระชับขึ้น  
* **Save** – เมธอด `Save` จะเขียนภาพลงดิสก์ `BarCodeImageFormat.Png` ให้การบีบอัดแบบไม่มีการสูญเสียข้อมูล เหมาะสำหรับการประมวลผลต่อหรือการพิมพ์ต่อไป

## การตั้งค่า PDF417 เพิ่มเติมที่อาจเป็นประโยชน์

| Setting | Description | Typical value |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | จำนวนแถวสูงสุด; `0` ให้ไลบรารีคำนวณอัตโนมัติ | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | ระดับการแก้ไขข้อผิดพลาด (0‑8) ค่าที่สูงขึ้นเพิ่มความซ้ำซ้อน | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | จำนวนโค้ดเวิร์ดสำหรับการแก้ไขข้อผิดพลาด | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | ระยะขอบสีขาวรอบบาร์โค้ด (พิกเซล) | `10` |

ลองปรับค่าต่าง ๆ เหล่านี้เพื่อให้ตรงกับข้อกำหนดของสแกนเนอร์หรือข้อจำกัดด้านภาพที่คุณต้องการ

## วิธีทำงานของโหมดคอมแพคท์ – รายละเอียดเชิงลึก

โหมดคอมแพคท์ทำงานโดย **การตัด** (truncating) สัญลักษณ์หลังแถวข้อมูลสุดท้าย ไลบรารีจะคำนวณจำนวนแถวที่จำเป็นอย่างน้อยที่สุดสำหรับข้อมูลของคุณและละทิ้งแถวเติมที่ว่างเปล่า ทำให้ความสูงโดยรวมลดลง ซึ่งเป็นประโยชน์อย่างยิ่งสำหรับการจำหน่ายตั๋วบนมือถือที่พื้นที่หน้าจอจำกัด

> **Pro tip:** เมื่อเปิดใช้งาน `Truncate` ควรทดสอบบาร์โค้ดกับสแกนเนอร์เป้าหมายของคุณเสมอ สแกนเนอร์รุ่นเก่าอาจคาดหวังสัญลักษณ์เต็มขนาดและอาจปฏิเสธเวอร์ชันที่ถูกตัด ส่วนสแกนเนอร์สมัยใหม่โดยทั่วไปรองรับ PDF417 แบบคอมแพคท์ได้โดยไม่มีปัญหา

## การคำนวณจำนวนคอลัมน์แบบไดนามิก

หากคุณต้องการบาร์โค้ดที่พอดีกับความกว้างที่กำหนด ให้คำนวณจำนวนคอลัมน์จากขนาดโมดูลที่ต้องการ:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

การปรับจำนวนคอลัมน์ในขณะรันไทม์ทำให้คุณสร้างบาร์โค้ดที่ปรับตัวตามขนาดป้ายหรือคอมโพเนนต์ UI ต่าง ๆ ได้

## ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมจะสร้างไฟล์ชื่อ **CompactPdf417.png** ในโฟลเดอร์โปรเจกต์ ภาพที่ได้จะคล้ายกับภาพตัวอย่างด้านล่าง:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

บาร์โค้ดนี้มีสตริง Unicode `"Åspóse.Barcóde©"` และถูกเรนเดอร์ในโหมดคอมแพคท์ จึงใช้แถวให้น้อยกว่าสัญลักษณ์ PDF417 มาตรฐาน

## ข้อผิดพลาดทั่วไปและวิธีหลีกเลี่ยง

1. **Unicode characters not rendering** – ตรวจสอบให้แน่ใจว่าสตริงต้นทางเข้ารหัสเป็น UTF‑8 คอนสตรัคเตอร์ `BarcodeGenerator` จะจัดการให้โดยอัตโนมัติ แต่หากคุณอ่านข้อความจากไฟล์ต้องเปิดไฟล์ด้วย `Encoding.UTF8`  
2. **X‑dimension too small** – ค่าใต​ `1` พิกเซลอาจทำให้ภาพเบลอบนเครื่องพิมพ์ความละเอียดสูง ควรใช้ค่า `1` px หรือมากกว่า  
3. **Scanner incompatibility with compact mode** – ทดสอบกับฮาร์ดแวร์จริง หากสแกนเนอร์ล้มเหลวให้ตั้งค่า `Truncate = false` เป็นวิธีสำรอง  
4. **File‑path issues** – ใช้พาธแบบเต็มหรือ `Path.Combine(Environment.CurrentDirectory, "output.png")` เพื่อหลีกเลี่ยงข้อผิดพลาดเรื่องสิทธิ์การเข้าถึง

## โค้ดเต็มของโปรเจกต์



## คุณควรเรียนรู้อะไรต่อไป?

บทความต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)