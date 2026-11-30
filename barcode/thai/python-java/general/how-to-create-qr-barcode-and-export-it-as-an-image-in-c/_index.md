---
category: general
date: 2026-11-30
description: เรียนรู้วิธีสร้าง QR barcode, สร้างภาพ QR code และเปิดใช้งานการเข้ารหัส
  ECI ใน C# คู่มือแบบขั้นตอนเต็มพร้อมซอร์สโค้ดทั้งหมด
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: th
lastmod: 2026-11-30
og_description: สร้างบาร์โค้ด QR ด้วย C# ด้วยบทเรียนฉบับเต็มนี้ เรียนรู้วิธีสร้างภาพ
  QR code, เปิดใช้งานการเข้ารหัส ECI, และส่งออกผลลัพธ์
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: สร้าง QR barcode ใน C# – คู่มือเต็มสำหรับการสร้างและส่งออกภาพ
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: วิธีสร้างบาร์โค้ด QR และส่งออกเป็นภาพใน C#
url: /th/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้าง QR barcode และส่งออกเป็นภาพใน C#

หากคุณต้อง **สร้าง QR barcode** สำหรับแคมเปญการตลาด ระบบสินค้าคงคลัง หรือกระบวนการยืนยันตัวตน คำแนะนำนี้จะแสดงให้คุณเห็นขั้นตอนทั้งหมด เราจะอธิบายการสร้างภาพ QR code, การเปิดใช้งาน ECI สำหรับอักขระ UTF‑8, และการส่งออกผลลัพธ์เป็นไฟล์ PNG — ทั้งหมดนี้ใช้คลาส **BarcodeGenerator** จากไลบรารี Aspose.BarCode

คุณจะจบบทเรียนด้วยโปรแกรม C# ที่พร้อมรันซึ่งสร้างภาพ QR ที่คมชัด สามารถฝังลงในหน้าเว็บ, พิมพ์บนป้าย, หรือส่งทางอีเมลได้ ขั้นตอนเหล่านี้ยังครอบคลุม **วิธีเปิดใช้งาน ECI** ซึ่งเป็นความต้องการทั่วไปเมื่อข้อมูล QR มีข้อความที่ไม่ใช่ ASCII

## ความต้องการเบื้องต้น

ก่อนเริ่มทำงาน ตรวจสอบให้แน่ใจว่าคุณมี:

* .NET 6.0 หรือใหม่กว่า (โค้ดนี้ยังทำงานกับ .NET Framework 4.7+)
* Visual Studio 2022 หรือ IDE สำหรับ C# ใดก็ได้
* แพ็กเกจ **Aspose.BarCode for .NET** จาก NuGet (`Install-Package Aspose.BarCode`)

ไม่ต้องตั้งค่าพิเศษเพิ่มเติม; ไลบรารีจะจัดการการเข้ารหัส QR ให้โดยอัตโนมัติ

## ขั้นตอนที่ 1: สร้าง QR barcode generator – แกนหลักของ **create qr barcode**

การดำเนินการแรกคือการสร้างอินสแตนซ์ `BarcodeGenerator` ด้วยประเภท `EncodeTypes.QR` และข้อความที่คุณต้องการเข้ารหัส

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*ทำไมต้องทำขั้นตอนนี้?*  
`BarcodeGenerator` เป็นจุดเริ่มต้นสำหรับงานสร้างบาร์โค้ดทั้งหมด โดยการส่ง `EncodeTypes.QR` ให้ไลบรารีสร้างเมทริกซ์ QR และอาร์กิวเมนต์ที่สองเป็นข้อมูลที่ต้องการเข้ารหัส นี่คือส่วนสำคัญของ **create QR barcode**

## ขั้นตอนที่ 2: ตั้งค่าขนาดโมดูล – ปรับปรุงความอ่านง่ายเมื่อคุณ **generate QR code image**

QR code ประกอบด้วยสี่เหลี่ยมเล็ก ๆ ที่เรียกว่าโมดูล การปรับขนาดพิกเซล (`XDimension.Pixels`) จะกำหนดว่ามอดูลแต่ละอันจะแสดงขนาดเท่าไหร่ในภาพสุดท้าย

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

ค่าที่ `4` พิกเซลต่อโมดูลจะให้ภาพขนาด 200 × 200 พิกเซลสำหรับข้อมูลสั้น ๆ ปกติ ซึ่งสมดุลระหว่างขนาดไฟล์และความน่าเชื่อถือในการสแกน คุณสามารถเพิ่มค่านี้เพื่อพิมพ์ขนาดใหญ่ หรือ ลดลงเพื่อแสดงบนหน้าจอที่กระชับได้

## ขั้นตอนที่ 3: เปิดใช้งานการเข้ารหัส ECI – คำตอบสำหรับ **how to enable eci**

ECI (Extended Channel Interpretation) แจ้งสแกนเนอร์ QR ว่าข้อมูลใช้ชุดอักขระเฉพาะ เช่น UTF‑8 ซึ่งสำคัญเมื่อข้อมูลของคุณมีอักขระที่มีเครื่องหมายสำเนียง, อีโมจิ หรือสัญลักษณ์ที่ไม่ใช่ ASCII

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*ทำไมต้องเปิดใช้งาน ECI?*  
หากไม่เปิด ECI, ตัวอ่าน QR จะสมมติว่าใช้ ISO‑8859‑1 ซึ่งอาจทำให้ข้อความหลายภาษาถูกบิดเบือน การตั้งค่า `QrEncodeMode` เป็น `ECIEncoding` และเลือก `UTF8` จะทำให้ไบต์ที่เข้ารหัสตรงกับสตริงต้นฉบับ

## ขั้นตอนที่ 4: บันทึกภาพ QR code – ส่วนสุดท้ายของ **how to export qr**

หลังจากตั้งค่า generator แล้ว เพียงเรียก `Save` วิธีนี้รับพาธไฟล์และรูปแบบภาพเป็น enum

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

รูปแบบ PNG รักษาขอบคมชัด ซึ่งสแกนเนอร์ชอบ ไฟล์ `QrEncodeModeECIEncoding.png` จะปรากฏในโฟลเดอร์เอาต์พุตของโปรเจค (โดยทั่วไปคือ `bin\Debug\net6.0`)

## ตัวอย่างเต็ม – จาก **create qr barcode** สู่ภาพพร้อมใช้งาน

รวมทุกขั้นตอนเข้าด้วยกัน นี่คือโปรแกรมเต็มรูปแบบที่ทำงานได้โดยอิสระ:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### ผลลัพธ์ที่คาดหวัง

เมื่อรันโปรแกรมจะสร้างไฟล์ `UnicodeQr.png` เปิดไฟล์จะเห็นเมทริกซ์ QR มาตรฐานที่เมื่อสแกนด้วยสมาร์ทโฟนจะถอดรหัสเป็น:

```
Пример текста с Unicode 🚀
```

เนื่องจากเรา **เปิดใช้งาน ECI** ตัวสแกนจะแสดงอักขระ Cyrillic และอีโมจิจรวดอย่างถูกต้อง

## วิธีสร้างภาพ QR code ในรูปแบบต่าง ๆ

หากต้องการ JPEG, BMP หรือ SVG แทน PNG เพียงเปลี่ยนค่าอาร์กิวเมนต์ `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

รูปแบบทั้งหมดจะรักษาการตั้งค่าการเข้ารหัสเดียวกัน ดังนั้น **how to generate QR** จะคงที่ไม่ว่าภาพจะอยู่ในรูปแบบใด

## วิธีส่งออก QR สำหรับแอปพลิเคชันเว็บ

Web API มักจะส่งภาพ QR กลับเป็นอาเรย์ไบต์ คุณสามารถปรับโค้ดด้านบนได้ดังนี้:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

ส่วนโค้ดนี้ตอบ **how to export QR** จาก endpoint ฝั่งเซิร์ฟเวอร์โดยไม่ต้องเขียนไฟล์ลงดิสก์

## ข้อผิดพลาดทั่วไปและแนวทางปฏิบัติที่ดีที่สุด

| ปัญหา | ทำไมเกิดขึ้น | วิธีแก้ |
|-------|--------------|---------|
| ตัวสแกนแสดงข้อความผิด | ไม่เปิด ECI เมื่อ payload มี Unicode | ตั้งค่า `QrEncodeMode = ECIEncoding` และ `QrECIEncoding = UTF8` |
| ภาพดูเบลอหลังขยาย | ค่า `XDimension.Pixels` ต่ำเกินไป | เพิ่มค่าพิกเซล (เช่น `6` หรือ `8`) ก่อนบันทึก |
| เกิด `UnauthorizedAccessException` ขณะบันทึกไฟล์ | พยายามเขียนนอกไดเรกทอรีที่เขียนได้ | ใช้พาธสัมพันธ์หรือโฟลเดอร์ `%TEMP%` |
| ไฟล์ PNG มีขนาดใหญ่ | โมดูลขนาดใหญ่ + ไม่มีการบีบอัด | ใช้ `BarCodeImageFormat.Jpeg` สำหรับการบีบอัดแบบเสียคุณภาพ หรือ ลด `XDimension` |

### เคล็ดลับพิเศษ

เมื่อคุณ **สร้าง QR barcode** สำหรับการพิมพ์บนสื่อจริง ควรสร้างเป็นรูปแบบเวกเตอร์ (`Svg`) แล้วให้เครื่องพิมพ์ทำการแรสเตอร์ไลซ์เอง ภาพเวกเตอร์ขยายได้โดยไม่เสียความคมชัด ทำให้ QR ยังคงสแกนได้ที่ขนาดใด ๆ

## ขั้นตอนต่อไป

* **สร้างภาพ QR code** ด้วยสีที่กำหนดเอง (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* เพิ่มโลโก้ที่ศูนย์กลาง QR ด้วย `generator.Parameters.Barcode.QR.QrLogo`.
* สำรวจประเภทบาร์โค้ดอื่น ๆ (DataMatrix, PDF417) ด้วยคลาส `BarcodeGenerator` เดียวกัน

โดยการเชี่ยวชาญ **create QR barcode**, **generate QR code image**, **how to enable ECI**, และ **how to export QR** คุณจะสามารถฝัง QR code ที่รองรับหลายภาษาอย่างมั่นคงในแอปพลิเคชัน .NET ใดก็ได้

---


## สิ่งที่คุณควรเรียนต่อไป?


บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจคของคุณ

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}