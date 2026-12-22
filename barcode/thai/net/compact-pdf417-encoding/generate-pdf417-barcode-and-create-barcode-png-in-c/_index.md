---
category: barcode
date: 2026-12-22
description: สร้างบาร์โค้ด PDF417 ด้วย C# และเรียนรู้วิธีสร้างภาพ PNG ด้วยการจัดวางแบบกำหนดเอง—คู่มือสั้นสำหรับการสร้างบาร์โค้ด
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: th
lastmod: 2026-12-22
og_description: สร้างบาร์โค้ด PDF417 ด้วย C# และเรียนรู้วิธีสร้างภาพ PNG ด้วยการจัดวางแบบกำหนดเอง
  ตามตัวอย่างเต็มเพื่อรับไฟล์บาร์โค้ดพร้อมใช้งาน
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: สร้างบาร์โค้ด PDF417 และสร้างไฟล์ PNG ของบาร์โค้ดใน C# – คู่มือขั้นตอนโดยละเอียด
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: สร้างบาร์โค้ด PDF417 และสร้างไฟล์ PNG ของบาร์โค้ดใน C#
url: /th/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้างบาร์โค้ด PDF417 และสร้างไฟล์ PNG ของบาร์โค้ดใน C#

หากคุณต้องการ **สร้างบาร์โค้ด PDF417** สำหรับบัตรโดยสาร, ตั๋ว, หรือแท็กสินค้าคงคลัง, คู่มือนี้จะแสดงให้คุณเห็นขั้นตอนการทำใน C# อย่างละเอียด ในบรรทัดแรก ๆ คุณจะได้เห็นตัวอย่างที่ทำงานได้เต็มรูปแบบซึ่งสร้างบาร์โค้ด PDF417 และบันทึกเป็นภาพ PNG คุณยังจะได้เรียนรู้ **วิธีสร้าง PDF417** ด้วยการจัดวางแบบกำหนดเองเพื่อให้บาร์โค้ดมีขนาดตรงตามที่คุณต้องการ.

บทแนะนำนี้ครอบคลุมทุกสิ่งที่คุณต้องการ:

* แพ็คเกจ NuGet ที่จำเป็นและเนมสเปซที่ต้องใช้  
* โค้ดแบบขั้นตอนต่อขั้นตอนที่เริ่มต้นตัวสร้าง, กำหนดค่าคอลัมน์, แถว, และการแก้ไขข้อผิดพลาด, และเขียนไฟล์ PNG  
* เคล็ดลับในการจัดการสตริงข้อมูลขนาดใหญ่, ปรับความละเอียดของภาพ, และฝังบาร์โค้ดในเอกสาร PDF  

ไม่จำเป็นต้องมีประสบการณ์ก่อนกับไลบรารีบาร์โค้ด—เพียงแค่สภาพแวดล้อมการพัฒนา .NET เบื้องต้น.

## ข้อกำหนดเบื้องต้น

* .NET 6.0 SDK หรือรุ่นที่ใหม่กว่า (โค้ดนี้ยังทำงานได้กับ .NET Core 3.1+).  
* Visual Studio 2022, VS Code, หรือ IDE ที่รองรับ C# ใด ๆ  
* แพ็คเกจ NuGet **Aspose.BarCode for .NET** (หรือไลบรารีใด ๆ ที่ให้ `BarcodeGenerator` พร้อม `EncodeTypes.Pdf417`). ติดตั้งด้วย:

```bash
dotnet add package Aspose.BarCode
```

## ขั้นตอนที่ 1: เริ่มต้นตัวสร้างบาร์โค้ด PDF417

บรรทัดแรกสร้างอินสแตนซ์ของ `BarcodeGenerator`, บอกไลบรารีให้ใช้สัญลักษณ์ PDF417, และให้ข้อมูลที่คุณต้องการเข้ารหัส.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**ทำไมจึงสำคัญ** – `EncodeTypes.Pdf417` เลือกมาตรฐาน 2‑D PDF417 ซึ่งสามารถเก็บข้อมูลได้สูงสุด 1 800 ตัวอักษร ตัวสร้างยังตรวจสอบความยาวของข้อมูลด้วย, ดังนั้นคุณจะได้รับข้อยกเว้นตั้งแต่ต้นหากสตริงยาวเกินไป.

## ขั้นตอนที่ 2: กำหนดการจัดวางแบบกำหนดเอง (คอลัมน์, แถว, และการแก้ไขข้อผิดพลาด)

PDF417 ให้คุณควบคุมจำนวนคอลัมน์และแถว, ซึ่งมีผลโดยตรงต่อความกว้างและความสูงของบาร์โค้ด การปรับค่าเหล่านี้ช่วยให้คุณทำให้บาร์โค้ดพอดีกับขนาดป้ายกำหนดล่วงหน้า.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**ทำไมคุณอาจต้องเปลี่ยนการตั้งค่าเหล่านี้**  

* **Columns** มีผลต่อขนาดแนวนอน; คอลัมน์น้อยทำให้บาร์โค้ดแคบลง.  
* **Rows** มีผลต่อขนาดแนวตั้ง; แถวมากทำให้ความสูงเพิ่มขึ้นแต่ช่วยให้การอ่านบนสแกนเนอร์ความละเอียดต่ำดีขึ้น.  
* **ErrorLevel** เพิ่มข้อมูลสำรอง, มีประโยชน์เมื่อบาร์โค้ดอาจเสียหายหรือพิมพ์บนสื่อคุณภาพต่ำ.

## ขั้นตอนที่ 3: บันทึกบาร์โค้ดเป็นภาพ PNG

PNG เป็นรูปแบบที่ไม่มีการสูญเสียข้อมูล, ทำให้เหมาะสำหรับการพิมพ์และการแสดงบนหน้าจอ เมธอด `Save` จะเขียนภาพที่สร้างขึ้นลงดิสก์.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**สิ่งที่คุณจะเห็น** – ไฟล์ชื่อ `CustomPdf417.png` จะปรากฏในโฟลเดอร์โปรเจกต์ของคุณ การเปิดไฟล์จะแสดงบาร์โค้ด PDF417 ที่สะอาดและเข้ารหัส URL ที่คุณให้ไว้.

## ตัวอย่างเต็มที่สามารถเรียกใช้ได้

สร้างโปรเจกต์คอนโซลใหม่ (`dotnet new console`), แทนที่ไฟล์ `Program.cs` ที่สร้างขึ้นด้วยโค้ดด้านล่าง, แล้วรันมัน โปรแกรมจะสร้างไฟล์ PNG ในโฟลเดอร์เดียวกับไฟล์ปฏิบัติการ.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**ผลลัพธ์ที่คาดว่าจะเห็นในคอนโซล**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

เปิดไฟล์ PNG ด้วยโปรแกรมดูภาพใด ๆ เพื่อยืนยันว่าบาร์โค้ดถูกสร้างอย่างถูกต้อง.

## การจัดการสตริงข้อมูลขนาดใหญ่

PDF417 สามารถเข้ารหัสได้สูงสุด 1 800 ตัวอักษร, แต่การตั้งค่าคอลัมน์/แถวเริ่มต้นอาจไม่เพียงพอสำหรับสตริงที่ยาวมาก หากคุณได้รับ `ArgumentException` เกี่ยวกับแถวไม่เพียงพอ, ให้ให้ไลบรารีคำนวณขนาดที่เหมาะสม:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

การตั้งค่า `AutoSize` เป็น `true` จะทำให้ Aspose เลือกการผสมคอลัมน์/แถวที่เหมาะกับข้อมูลโดยอัตโนมัติ, ลดความจำเป็นในการปรับค่าเอง.

## ฝังบาร์โค้ดในไฟล์ PDF (ตัวเลือกเพิ่มเติม)

หากคุณต้องการบาร์โค้ดภายในรายงาน PDF, คุณสามารถบันทึกลง `MemoryStream` แล้วเพิ่มลงในเอกสาร Aspose.PDF โดยไม่ต้องเขียนไฟล์ชั่วคราว:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

วิธีนี้ทำให้ทุกอย่างอยู่ในหน่วยความจำ, ซึ่งเร็วขึ้นสำหรับเว็บเซอร์วิสที่สร้าง PDF แบบเรียลไทม์.

## ข้อผิดพลาดทั่วไปและวิธีหลีกเลี่ยง

| ปัญหา | สาเหตุ | วิธีแก้ |
|---|---|---|
| บาร์โค้ดดูเบลอเมื่อพิมพ์ | บันทึก PNG ที่ DPI ต่ำ | ตั้งค่า `generator.Parameters.ImageResolution = 300;` ก่อน `Save`. |
| สแกนเนอร์ไม่สามารถอ่านบาร์โค้ดได้ | การแก้ไขข้อผิดพลาดไม่เพียงพอ | เพิ่ม `ErrorLevel` (0‑8). |
| ข้อยกเว้นไฟล์ไม่พบ | เส้นทางเอาต์พุตไม่ถูกต้อง | ใช้ `Path.Combine(Directory.GetCurrentDirectory(), ...)` หรือระบุเส้นทางแบบเต็ม. |
| ข้อมูลถูกตัด | ข้อมูลเกิน 1 800 ตัวอักษร | แบ่งข้อมูลเป็นหลายบาร์โค้ดหรือเปลี่ยนไปใช้สัญลักษณ์ที่มีความจุสูงกว่า (เช่น QR). |

## เคล็ดลับพิเศษ: เพิ่มข้อความที่อ่านได้โดยมนุษย์

หากคุณต้องการให้ค่าที่เข้ารหัสแสดงด้านล่างบาร์โค้ด, ให้เปิดใช้งานคำบรรยาย:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

ข้อความจะถูกเรนเดอร์โดยอัตโนมัติเมื่อคุณบันทึกภาพ.

## สรุป

ตอนนี้คุณรู้วิธี **สร้างบาร์โค้ด PDF417** ใน C# และ **สร้างไฟล์ PNG ของบาร์โค้ด** ด้วยการจัดวางแบบกำหนดเอง ตัวอย่างเต็มครอบคลุมการเริ่มต้น, การกำหนดค่าการจัดวาง, การปรับการแก้ไขข้อผิดพลาด, ความละเอียดของภาพ, และการบันทึกไฟล์. Optional sections

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดที่ทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจกต์ของคุณ.

- [วิธีสร้างบาร์โค้ด PDF417 ด้วย Aspose – คู่มือเต็ม](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [สร้างบาร์โค้ด PDF417 ด้วยการจัดวางแบบกำหนดเองใน C# โดยใช้ Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [วิธีสร้างบาร์โค้ด PDF417 ใน C# – ตัวอย่างสั้น](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}