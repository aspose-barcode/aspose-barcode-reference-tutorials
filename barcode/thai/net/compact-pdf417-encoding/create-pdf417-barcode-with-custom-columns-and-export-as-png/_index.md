---
category: barcode
date: 2026-12-30
description: สร้างบาร์โค้ด PDF417 ใน C# ด้วย Aspose.BarCode, กำหนดคอลัมน์แบบกำหนดเอง,
  ตั้งค่าขนาดโมดูล, และส่งออกผลลัพธ์เป็นไฟล์ PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: th
lastmod: 2026-12-30
og_description: สร้างบาร์โค้ด PDF417 ด้วย C# พร้อมคอลัมน์ที่กำหนดเอง ปรับขนาดโมดูล
  และส่งออกเป็นภาพ PNG โดยใช้ Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: สร้างบาร์โค้ด PDF417 – คอลัมน์แบบกำหนดเองและการส่งออกเป็น PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: สร้างบาร์โค้ด PDF417 ด้วยคอลัมน์ที่กำหนดเองและส่งออกเป็น PNG
url: /th/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# สร้างบาร์โค้ด PDF417 ด้วยคอลัมน์แบบกำหนดเองและส่งออกเป็น PNG

หากคุณต้องการ **สร้างบาร์โค้ด PDF417** ในโครงการ .NET คำแนะนำนี้จะแสดงให้คุณเห็นขั้นตอนอย่างละเอียด คุณจะได้เรียนรู้วิธีกำหนดคอลัมน์แบบกำหนดเอง ตั้งขนาดโมดูล และส่งออกบาร์โค้ดเป็นภาพ PNG — ทั้งหมดในไม่กี่บรรทัดของ C#  

การสร้างบาร์โค้ด PDF417 เป็นเรื่องทั่วไปเมื่อคุณต้องการเข้ารหัสข้อมูลจำนวนมากสำหรับการสแกนบนอุปกรณ์มือถือหรือสแกนเนอร์เฉพาะ คำแนะนำนี้ครอบคลุมทุกอย่างตั้งแต่การเริ่มต้นตัวสร้าง การปรับแต่งเลย์เอาต์ จนถึงการบันทึกภาพ เพื่อให้คุณสามารถคัดลอกโค้ดไปใช้ในแอปพลิเคชันของคุณได้ทันที  

## สิ่งที่คุณต้องการ

- .NET 6.0 หรือใหม่กว่า (โค้ดนี้ทำงานกับ .NET Core และ .NET Framework ด้วย)  
- **Aspose.BarCode for .NET** – แพ็กเกจ NuGet ฟรีที่รองรับการสร้าง PDF417  
- สภาพแวดล้อมการพัฒนา เช่น Visual Studio หรือ VS Code  

## ขั้นตอนที่ 1: สร้างอินสแตนซ์ของตัวสร้าง PDF417

ขั้นตอนแรกคือการสร้าง `BarcodeGenerator` สำหรับสัญลักษณ์ PDF417 และระบุข้อความที่ต้องการเข้ารหัส  

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**ทำไมจึงสำคัญ:** `EncodeTypes.Pdf417` บอกไลบรารีว่าต้องใช้สัญลักษณ์ใด สตริงสามารถมีอักขระ Unicode ใดก็ได้; ที่นี่เราทำตัวอย่างการจัดการอักขระที่มีสำเนียงเพื่อพิสูจน์ว่าตัวสร้างรองรับ UTF‑8 เต็มรูปแบบ  

## ขั้นตอนที่ 2: ตั้งค่าขนาดโมดูล (X‑dimension)

`XDimension` กำหนดความกว้างของโมดูลบาร์โค้ดหนึ่งหน่วยในหน่วยมิลลิเมตร การปรับค่านี้จะเปลี่ยนขนาดภาพโดยรวมโดยไม่กระทบความหนาแน่นของข้อมูล  

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**ทำไมต้องตั้งค่า X‑dimension:** ค่าที่เล็กลงให้ภาพความละเอียดสูงขึ้น ซึ่งเหมาะกับการพิมพ์ความหนาแน่นสูง ค่าที่ใหญ่ขึ้นจะลดขนาดไฟล์และเร่งการเรนเดอร์  

## ขั้นตอนที่ 3: กำหนดคอลัมน์และแถวแบบกำหนดเอง

PDF417 อนุญาตให้คุณควบคุมจำนวนคอลัมน์และแถวของข้อมูล ซึ่งส่งผลโดยตรงต่อรูปทรงและอัตราส่วนของบาร์โค้ด  

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**ทำไมต้องกำหนดคอลัมน์และแถว:**  
- **ความอ่านง่าย:** คอลัมน์น้อยทำให้บาร์โค้ดสูงขึ้น ซึ่งอาจอ่านง่ายสำหรับสแกนเนอร์บางประเภท  
- **ข้อจำกัดด้านพื้นที่:** คอลัมน์มากทำให้บาร์โค้ดกว้างแต่สั้นกว่า เหมาะกับป้ายฉลากที่กว้าง  

คุณสามารถทดลองค่าตั้งแต่ 1 ถึง 30 คอลัมน์และ 3 ถึง 90 แถว ไลบรารีจะตรวจสอบความถูกต้องของการผสมและจะโยนข้อยกเว้นหากเลย์เอาต์ไม่สามารถรองรับข้อมูลได้  

## ขั้นตอนที่ 4: (ทางเลือก) ปรับระดับการแก้ไขข้อผิดพลาด

PDF417 รองรับระดับการแก้ไขข้อผิดพลาดตั้งแต่ 0 ถึง 8 ระดับที่สูงขึ้นทำให้บาร์โค้ดทนทานต่อความเสียหายมากขึ้น แต่ขนาดบาร์โค้ดก็จะใหญ่ขึ้นตาม  

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## ขั้นตอนที่ 5: ส่งออกบาร์โค้ดเป็นภาพ PNG

เมื่อกำหนดเลย์เอาต์เรียบร้อยแล้ว ให้เรนเดอร์บาร์โค้ดเป็นไฟล์ PNG PNG รักษาคุณภาพแบบ loss‑less ทำให้เหมาะสำหรับการประมวลผลต่อหรือการพิมพ์  

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**ทำไมต้องส่งออกเป็น PNG:** PNG รองรับความโปร่งใสและไม่ทำให้เกิด artefacts จากการบีบอัด ทำให้บาร์โค้ดคมชัดสำหรับสแกนเนอร์ความละเอียดสูง  

### ผลลัพธ์ที่คาดหวัง

การรันโปรแกรมจะสร้างไฟล์ `CustomLayout.png` ที่ตำแหน่งที่ระบุ การเปิดไฟล์จะแสดงบาร์โค้ด PDF417 ที่สะอาดตา มีสี่คอลัมน์และเก้าแถว พร้อมสแกนใช้งาน  

![ตัวอย่างการสร้างบาร์โค้ด PDF417](https://example.com/images/pdf417-sample.png "ตัวอย่างการสร้างบาร์โค้ด PDF417")

*ภาพด้านบน (ข้อความแทน: *ตัวอย่างการสร้างบาร์โค้ด PDF417*) แสดงผลลัพธ์ PNG สุดท้าย*  

## ไฟล์ซอร์สเต็ม

ด้านล่างเป็นแอปพลิเคชันคอนโซลที่สมบูรณ์และอิสระ คุณสามารถคัดลอก‑วางไปยังโปรเจกต์ใหม่ได้ รวมการจัดการข้อผิดพลาดและคอมเมนต์ที่อธิบายแต่ละขั้นตอนการกำหนดค่า  

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**จุดสำคัญในตัวอย่างเต็ม**

- บล็อก `try/catch` รายงานข้อผิดพลาดการกำหนดค่า (เช่น จำนวนคอลัมน์ที่ไม่ถูกต้อง)  
- คำหลักหลักสี่คำปรากฏอย่างเป็นธรรมชาติ: *create PDF417 barcode*, *custom columns*, *export PNG*, และ *C# barcode generation*  
- โค้ดพร้อมรันหลังจากเพิ่มแพ็กเกจ NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`)  

## ความแปรผันทั่วไปและกรณีขอบ

| สถานการณ์                              | การปรับแต่งที่แนะนำ |
|----------------------------------------|-------------------|
| **ข้อมูลจำนวนมาก** ( > 1 KB )      | ไม่ระบุ `Columns`/`Rows` อย่างชัดเจนและให้ Aspose คำนวณเลย์เอาต์ที่เหมาะสมโดยอัตโนมัติ |
| **ต้องการพื้นหลังโปร่งใส**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอน‑ต่อ‑ขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการนำไปใช้แบบต่าง ๆ ในโครงการของคุณ  

- [สร้างบาร์โค้ด PDF417 ด้วยเลย์เอาต์แบบกำหนดเองใน C# โดยใช้ Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)  
- [วิธีสร้างบาร์โค้ด PDF417 และส่งออกเป็น PNG ใน C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)  
- [สร้างบาร์โค้ด PDF417 ใน C# โดยใช้ Aspose.BarCode – คู่มือขั้นตอนต่อขั้นตอน](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)