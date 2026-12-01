---
category: general
date: 2026-11-30
description: บันทึกรูป QR ใน C# โดยตั้งค่าโหมด QR ปรับแต่งบาร์โค้ด และสร้าง QR โค้ดแบบขยายด้วยข้อความ
  UTF‑8
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: th
lastmod: 2026-11-30
og_description: บันทึกภาพ QR ใน C# โดยตั้งค่าโหมด QR ปรับแต่งบาร์โค้ด และเพิ่มข้อความ
  UTF‑8 เพื่อสร้าง QR โค้ดที่ขยายได้.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: บันทึกภาพ QR ด้วยโหมดกำหนดเองใน C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: บันทึกรูป QR ด้วยโหมดกำหนดเองและข้อความขยายใน C#
url: /th/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# บันทึกภาพ QR ด้วยโหมดกำหนดเองและข้อความขยายใน C#

หากคุณต้องการ **บันทึกภาพ QR** พร้อมควบคุมโหมดการเข้ารหัส คู่มือนี้จะแสดงวิธีทำอย่างละเอียด คุณจะได้เรียนรู้วิธีตั้งค่าโหมด QR ปรับแต่งลักษณะของบาร์โค้ด และสร้าง QR โค้ดขยายที่ผสมหลายชุดอักขระรวมถึงข้อความ UTF‑8

การสร้าง QR โค้ดที่มีการเข้ารหัสต่างกันเป็นประโยชน์เมื่อคุณต้องการฝังข้อมูลหลายภาษาภายในสัญลักษณ์เดียว ตัวอย่างด้านล่างใช้ไลบรารี Aspose.BarCode for .NET แต่แนวคิดสามารถนำไปใช้กับ API การสร้าง QR ใด ๆ ที่รองรับ extended codetext

## บันทึกภาพ QR – คู่มือขั้นตอนโดยละเอียด

ส่วนต่อไปนี้จะพาคุณผ่านแต่ละขั้นตอนที่จำเป็น ทุกส่วนของโค้ดพร้อมใช้งานและสามารถรันได้ทันที

### ข้อกำหนดเบื้องต้น

- .NET 6.0 หรือใหม่กว่า (ตัวอย่างนี้ตั้งเป้าหมายที่ .NET 6)
- Aspose.BarCode for .NET NuGet package (`Install-Package Aspose.BarCode`)
- IDE หรือ editor ที่คุณชอบ (Visual Studio, VS Code, Rider ฯลฯ)

### Full source code

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**สิ่งที่โปรแกรมทำ**

1. **Create a builder for extended QR code text** – the `QrExtCodetextBuilder` lets you concatenate multiple ECI (Extended Channel Interpretations) segments.
2. **Add ECIs** for Windows‑1251, UTF‑8, and UTF‑16BE, showing exactly **how to add UTF8** text alongside other encodings.
3. **Append plain text** (`"!!!"`) that does not need an ECI marker.
4. **Instantiate `BarcodeGenerator`** with `EncodeTypes.QR` and the combined codetext.
5. **Set the QR encoding mode** to `ExtendedCodetext`, answering **how set QR mode**.
6. **Customize the barcode** – pixel size and human‑readable display text illustrate **how customize QR**.
7. **Save the QR image** as a PNG file, fulfilling the primary goal of **save QR image**.

### วิธีตั้งค่าโหมด QR สำหรับข้อความขยาย

QR specification กำหนดหลายโหมดการเข้ารหัส (Numeric, Alphanumeric, Byte, Kanji) เมื่อคุณต้องการผสมชุดอักขระ คุณต้องเปิดใช้งาน **ExtendedCodetext** mode:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

การตั้งค่าคุณสมบัตินี้บอกให้ generator เคารพ ECI markers ที่คุณเพิ่มด้วย `QrExtCodetextBuilder` หากไม่เปิดโหมดนี้ ไลบรารีจะถือสตริงทั้งหมดเป็นลำดับไบต์เดียว ทำให้การจัดเรียงหลายภาษาหายไป

### วิธีปรับแต่งลักษณะของ QR

การปรับแต่ง QR โค้ดไม่ได้เป็นแค่การเปลี่ยนขนาด คุณสามารถควบคุมได้ดังนี้:

| Property                              | ผล |
|---------------------------------------|----|
| `XDimension.Pixels`                   | Width of a single QR module (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Text shown under the QR symbol |
| `BarCodeColor` (optional)            | Foreground color of the bars |
| `BackgroundColor` (optional)         | Background fill color |

ตัวอย่างจากโค้ด:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

การตั้งค่าเหล่านี้ทำให้คุณได้ QR โค้ดที่สแกนได้และดูสวยงามสอดคล้องกับ UI ของคุณ

### สร้าง QR โค้ดขยายด้วยการเข้ารหัสหลายแบบ

`QrExtCodetextBuilder` ทำหน้าที่แยก ECI syntax ระดับล่างออก คุณสามารถเรียก `AddECICodetext` เพื่อสร้างแต่ละส่วน:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – มีประโยชน์สำหรับสคริปต์ Cyrillic
- **UTF‑8** – ครอบคลุมภาษาสมัยใหม่ส่วนใหญ่ ซึ่งเป็นเหตุผลที่คุณมักถาม **how to add UTF8**
- **UTF‑16BE** – จำเป็นสำหรับอักขระบางประเภทของเอเชียตะวันออก

เมื่อเรียก `GetExtendedCodetext()` ตัว builder จะคืนสตริงเดียวที่มี ECI markers ที่เหมาะสม QR generator จะฝังแต่ละส่วนตามที่คุณกำหนดไว้

### วิธีเพิ่มข้อความ UTF‑8 ลงใน QR โค้ด

การเพิ่ม UTF‑8 ทำได้ในบรรทัดเดียว:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

เนื่องจาก QR generator อยู่ใน **ExtendedCodetext** mode อยู่แล้ว ส่วน UTF‑8 จะถูกเข้ารหัสด้วยตัวระบุ ECI ที่ถูกต้อง (26) ทำให้สแกนเนอร์ที่รองรับ ECI สามารถถอดรหัสข้อความได้อย่างถูกต้อง

### ตรวจสอบว่าภาพถูกบันทึกแล้ว

หลังจากรันโปรแกรม คุณควรเห็นไฟล์ชื่อ `QrEncodeModeExtendedCodetext.png` ในโฟลเดอร์การทำงาน การเปิดไฟล์จะแสดง QR สัญลักษณ์ที่มีสามบล็อกข้อความที่เข้ารหัสแยกกัน สแกนโค้ดด้วย QR รีดเดอร์สมัยใหม่จะแสดงผล:

```
Aspose
常に先
を行く!!!
```

หากไฟล์ไม่พบ ให้ตรวจสอบว่าแอปพลิเคชันมีสิทธิ์เขียนไปยังโฟลเดอร์เป้าหมายหรือไม่

## ข้อผิดพลาดทั่วไปและเคล็ดลับมืออาชีพ

- **Do not forget to set `QrEncodeMode`** – without this, the ECI markers are ignored and the QR becomes a plain byte stream.
- **Pixel size matters** – a value lower than 2 px can make the symbol unreadable on low‑resolution displays.
- **UTF‑8 vs UTF‑16** – choose UTF‑8 unless you have a specific requirement for UTF‑16, because UTF‑8 produces a smaller QR symbol.
- **Testing** – always test the generated QR code with at least two different scanner apps (e.g., Android Camera, ZXing) to confirm that all ECI segments are interpreted correctly.

## สรุป

ตอนนี้คุณรู้วิธี **บันทึกภาพ QR** พร้อมควบคุมโหมด QR ปรับแต่งคุณลักษณะภาพ และสร้าง **QR โค้ดขยาย** ที่ผสมหลายการเข้ารหัสรวมถึง **how to add UTF8** text ตัวอย่างเต็มแสดงขั้นตอนทั้งหมดตั้งแต่การสร้าง extended codetext จนถึงการบันทึกไฟล์ PNG สุดท้าย

จากนี้คุณสามารถสำรวจต่อได้:

- Adding error‑correction levels (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Embedding logos or images inside the QR symbol
- Generating other 2‑D barcodes (DataMatrix, Aztec) with similar extended‑text techniques

Feel free to experiment with different ECIs, module sizes, and colors to match your application’s branding. Happy coding!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจกต์ของคุณ

- [วิธีบันทึกบาร์โค้ดเป็นภาพ – คู่มือ C# ฉบับสมบูรณ์](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [สร้างภาพบาร์โค้ดและบันทึกเป็น PNG ใน C# ด้วย Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [วิธีสร้างภาพ QR Code ใน Python ด้วย Aspose.Barcode – คู่มือเต็ม](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}