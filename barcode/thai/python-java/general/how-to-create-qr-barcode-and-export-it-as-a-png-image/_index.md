---
category: general
date: 2026-11-30
description: สร้างบาร์โค้ด QR ด้วย C# และบันทึกเป็นภาพ PNG เรียนรู้วิธีสร้าง QR, สร้าง
  micro QR, และสร้างภาพ QR ด้วย Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: th
lastmod: 2026-11-30
og_description: สร้างบาร์โค้ด QR ด้วย C# และบันทึกเป็นภาพ PNG. ปฏิบัติตามคู่มือขั้นตอนต่อขั้นตอนนี้เพื่อเรียนรู้วิธีสร้าง
  QR, สร้าง micro QR, และสร้างภาพ QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: วิธีสร้างบาร์โค้ด QR และส่งออกเป็นภาพ PNG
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
title: วิธีสร้าง QR บาร์โค้ดและส่งออกเป็นภาพ PNG
url: /th/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้าง QR barcode และส่งออกเป็นไฟล์ภาพ PNG

หากคุณต้องการ **สร้าง QR barcode** ในแอปพลิเคชัน .NET คู่มือนี้จะแสดงให้คุณเห็นอย่างชัดเจน **วิธีสร้าง QR** โค้ด, กำหนดเวอร์ชัน **Micro QR**, และ **สร้างไฟล์ภาพ QR** ที่สามารถใช้ในรายงาน, แอปมือถือ, หรือวัสดุที่พิมพ์ได้. โซลูชันนี้ทำงานกับ Aspose.BarCode for .NET รุ่นล่าสุด (v23.9) และต้องการเพียงไม่กี่บรรทัดของโค้ด C#.

คุณจะจบบทเรียนนี้ด้วยไฟล์ PNG ที่พร้อมใช้งานซึ่งบรรจุ Micro QR (M4) ที่เข้ารหัสข้อความ “ASPOSE”. วิธีเดียวกันนี้ทำงานกับข้อความใดก็ได้, เวอร์ชัน QR ใดก็ได้, และรูปแบบภาพที่รองรับทั้งหมด.

## ข้อกำหนดเบื้องต้น

| ข้อกำหนด | เหตุผล |
|-------------|--------|
| .NET 6.0 SDK หรือใหม่กว่า | ให้ runtime สำหรับโครงการ C#. |
| Visual Studio 2022 (หรือ IDE ใดก็ได้ที่รองรับ .NET) | ทำให้การสร้างโปรเจกต์และการดีบักง่ายขึ้น. |
| แพ็กเกจ NuGet Aspose.BarCode for .NET | จัดหา class `BarcodeGenerator` ที่ใช้ในตัวอย่าง. |
| สิทธิ์การเขียนไปยังโฟลเดอร์เป้าหมาย | จำเป็นสำหรับการทำงานของ `qrGenerator.Save(...)` ให้สำเร็จ. |

คุณสามารถเพิ่มแพ็กเกจ NuGet ด้วยคำสั่ง CLI ต่อไปนี้:

```bash
dotnet add package Aspose.BarCode
```

> **เคล็ดลับ:** หากคุณทำงานใน pipeline CI/CD ให้ระบุเวอร์ชันของแพ็กเกจเพื่อหลีกเลี่ยงการเปลี่ยนแปลงที่ทำให้โค้ดเสียหายโดยไม่คาดคิด.

## ขั้นตอนที่ 1: เริ่มต้นตัวสร้าง QR barcode

บรรทัดแรกสร้างอินสแตนซ์ `BarcodeGenerator` ที่รู้ว่าต้องสร้าง QR code (`EncodeTypes.QR`) และข้อมูลที่เข้ารหัสคือสตริง `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**ทำไมเรื่องนี้ถึงสำคัญ:**  
`EncodeTypes.QR` บอกไลบรารีให้ใช้สัญลักษณ์ QR. หากคุณละเว้นอาร์กิวเมนต์นี้ ตัวสร้างจะกลับไปใช้ค่าเริ่มต้น (Code128) และภาพที่ได้จะไม่สามารถสแกนเป็น QR code ได้.

## ขั้นตอนที่ 2: กำหนดขนาดโมดูล (มิติพิกเซล)

QR code ประกอบด้วยโมดูลสี่เหลี่ยมจัตุรัส. คุณสมบัติ `XDimension` ควบคุมจำนวนพิกเซลที่แต่ละโมดูลใช้. การตั้งค่าเป็น `4` จะได้โมดูลขนาด 4 × 4 พิกเซล, ซึ่งทำให้สมดุลระหว่างความอ่านง่ายบนหน้าจอและขนาดไฟล์.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**ทำไมเรื่องนี้ถึงสำคัญ:**  
หากขนาดโมดูลเล็กเกินไป (เช่น 1 พิกเซล) โค้ดอาจอ่านไม่ออกบนจอแสดงผลความละเอียดต่ำ. ในทางกลับกัน โมดูลใหญ่เกินไป (เช่น 10 พิกเซล) จะทำให้ขนาดภาพเพิ่มขึ้นโดยไม่มีประโยชน์จริง.

## ขั้นตอนที่ 3: เลือกเวอร์ชัน Micro QR ที่คุณต้องการ

Micro QR มีทั้งหมดสี่เวอร์ชัน (M1‑M4). เวอร์ชัน M4 สามารถเก็บได้สูงสุด 35 ตัวเลขหรือ 21 ตัวอักษรแบบอัลฟานูเมอริก, ทำให้เหมาะสำหรับตัวระบุสั้น. บรรทัดต่อไปบังคับให้ตัวสร้างใช้ **Micro QR เวอร์ชัน M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**ทำไมเรื่องนี้ถึงสำคัญ:**  
หากไม่ได้กำหนดเวอร์ชันอย่างชัดเจน ไลบรารีจะเลือกเวอร์ชันที่เล็กที่สุดที่พอดีกับข้อมูล. สำหรับการจัดวางที่กำหนดได้อย่างแน่นอน—โดยเฉพาะเมื่อคุณต้องการจำนวนโมดูลที่รู้จักเพื่อจัดตำแหน่งกับกราฟิกอื่น—การระบุ `VersionM4` จะรับประกันขนาดเดียวกันทุกครั้ง.

## ขั้นตอนที่ 4: บันทึก barcode เป็นภาพ PNG

ขั้นตอนสุดท้ายเขียน QR code ที่สร้างขึ้นลงดิสก์. PNG เป็นรูปแบบ loss‑less ซึ่งรักษาขอบคมที่จำเป็นสำหรับการสแกนที่เชื่อถือได้.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **สำคัญ:** แทนที่ `YOUR_DIRECTORY` ด้วยพาธแบบ absolute หรือ relative ที่มีอยู่บนเครื่องที่รันโค้ด. เมธอด `Save` จะโยน `DirectoryNotFoundException` หากโฟลเดอร์ไม่มีอยู่.

### ผลลัพธ์ที่คาดหวัง

หลังจากโปรแกรมทำงานเสร็จ คุณจะพบไฟล์ชื่อ **QRVersionM4.png** ในโฟลเดอร์เป้าหมาย. เปิดไฟล์ในโปรแกรมดูภาพใดก็ได้จะแสดง Micro QR (M4) ที่เข้ารหัสคำว่า “ASPOSE”. การสแกนภาพด้วยแอป QR reader บนสมาร์ทโฟนจะคืนข้อความเดียวกัน.

![QR code ที่สร้างโดย Aspose.BarCode แสดงข้อความ “ASPOSE”. ภาพถูกบันทึกเป็นไฟล์ PNG.](/images/qr-version-m4.png){: .center width="250"}

*ข้อความแทนภาพ (สำหรับ SEO & การเข้าถึง):* **QR barcode ที่สร้างโดย Aspose.BarCode แสดงวิธีสร้าง QR barcode และบันทึกเป็นไฟล์ PNG**.

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นแอปพลิเคชันคอนโซลที่รวมขั้นตอนสี่ขั้นตอนเข้าด้วยกัน. คัดลอกโค้ดไปยังไฟล์ `Program.cs` ใหม่, เรียกคืนแพ็กเกจ NuGet, และรันมัน.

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

**คำอธิบายของตัวอย่างเต็ม**

* คำสั่ง `using` นำเข้า namespace ของ Aspose.BarCode.
* การกำหนดค่าทั้งหมดทำผ่านคุณสมบัติ `Parameters` ซึ่งจัดกลุ่มการตั้งค่าเฉพาะ barcode.
* เมธอด `Save` รับอาร์กิวเมนต์สองค่า: ชื่อไฟล์ (รวมพาธ) และรูปแบบภาพที่ต้องการ (`BarCodeImageFormat.Png`).

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

และสร้างไฟล์ภาพในโฟลเดอร์เดียวกับไฟล์ executable.

## การจัดการกับความแปรผันทั่วไป

| สถานการณ์ | สิ่งที่ต้องเปลี่ยน | เหตุผล |
|-----------|----------------|--------|
| **ข้อมูลที่แตกต่าง** | แทนที่ `"ASPOSE"` ด้วยสตริง UTF‑8 ใดก็ได้ (เช่น `"https://example.com"`). | QR code สามารถเข้ารหัส URL, ข้อมูลติดต่อ, หรือข้อความสั้นใดก็ได้. |
| **เวอร์ชัน QR ที่ใหญ่ขึ้น** | ตั้งค่า `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (หรือเวอร์ชันที่ไม่ใช่ Micro ใดก็ได้). | จำเป็นเมื่อข้อมูลเกินความจุของ Micro QR. |
| **ความละเอียดสูงขึ้น** | เพิ่ม `XDimension.Pixels` เป็น `6` หรือ `8`. | มีประโยชน์สำหรับการพิมพ์บนพื้นผิวขนาดใหญ่ที่ต้องการให้แต่ละโมดูลมองเห็นได้ชัดเจน. |
| **รูปแบบภาพที่แตกต่าง** | ใช้ `BarCodeImageFormat.Jpeg` หรือ `BarCodeImageFormat.Bmp`. | JPEG ลดขนาดไฟล์สำหรับการใช้งานบนเว็บ, BMP อาจจำเป็นสำหรับระบบเก่า. |
| **พื้นหลังโปร่งใส** | ตั้งค่า `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | ทำให้ QR code สามารถวางบนองค์ประกอบ UI ที่มีสีได้โดยไม่มีกล่องสีขาว. |

### พิจารณากรณีขอบ

* **สิทธิ์โฟลเดอร์:** หากแอปทำงานภายใต้บัญชีบริการที่จำกัด, ตรวจสอบให้แน่ใจว่าโฟลเดอร์เป้าหมายให้สิทธิ์การเขียน.
* **อักขระ Unicode:** Aspose.BarCode รองรับ UTF‑8, แต่สแกนเนอร์รุ่นเก่าอาจไม่รองรับสคริปต์บางประเภท. ทดสอบกับฮาร์ดแวร์สแกนเนอร์ที่ต้องการ.
* **การเลือกเวอร์ชันอัตโนมัติ:** หากละเว้นการตั้งค่า `QrVersion` ไลบรารีจะเลือกเวอร์ชันที่เล็กที่สุดที่พอดี. สิ่งนี้สะดวกสำหรับข้อมูลแบบไดนามิกแต่ทำให้ขนาดภาพสุดท้ายไม่สามารถคาดเดาได้.

## แนวทางปฏิบัติที่ดีที่สุดสำหรับโค้ดในสภาพการผลิต

1. **ตรวจสอบความยาวของอินพุต** ก่อนกำหนดให้กับตัวสร้าง. หากสตริงเกินความจุของเวอร์ชันที่เลือก, ไลบรารีจะโยนข้อยกเว้น.
2. **ห่อการสร้างในบล็อก `try/catch`** เพื่อแสดงข้อผิดพลาดที่มีความหมาย (เช่น out‑of‑memory, พาธไม่ถูกต้อง).
3. **แคชตัวสร้าง** หากต้องสร้าง QR code จำนวนมากด้วยการตั้งค่าเดียวกัน; เพียงสตริง payload ที่ต้องเปลี่ยน.
4. **ทำการ Dispose ตัวสร้าง** เมื่อเสร็จ (มัน implements `IDisposable`) เพื่อปล่อยทรัพยากรเนทีฟ:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## สรุป

ตอนนี้คุณรู้วิธี **สร้าง QR barcode**, ควบคุมขนาด, เลือกเวอร์ชัน **Micro QR**, และ **สร้างไฟล์ภาพ QR** ใน C#. ด้วยการทำตามสี่ขั้นตอน—การเริ่มต้น, การกำหนดขนาดโมดูล, การเลือกเวอร์ชัน, และการบันทึก—คุณสามารถฝัง QR code ได้ทุกที่ที่แอปพลิเคชันของคุณต้องการ, ตั้งแต่ไฟล์แนบอีเมลจนถึงการวางซ้อนบนหน้าจอ.

ต่อไป, สำรวจหัวข้อที่เกี่ยวข้องเช่น **วิธีสร้าง QR** โค้ดด้วยระดับการแก้ไขข้อผิดพลาดที่ต่างกัน, การฝังโลโก้ภายในสัญลักษณ์ QR, หรือการสร้าง QR images เป็นชุดจากรายการ CSV. แต่ละหัวข้อนี้ต่อยอดจากพื้นฐานที่อธิบายไว้ที่นี่และสามารถทำได้ด้วย API ของ Aspose.BarCode เดียวกัน.

อย่าลังเลที่จะทดลองกับโมดูลที่ใหญ่ขึ้น, รูปแบบอื่น, หรือแหล่งข้อมูลแบบไดนามิก. หากคุณมีคำถาม, เอกสาร Aspose.BarCode และฟอรั่มชุมชนมีตัวอย่างละเอียดและเคล็ดลับการแก้ปัญหา. ขอให้เขียนโค้ดสนุก!

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดซึ่งต่อยอดจากเทคนิคที่แสดงในคู่มือนี้. แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานครบถ้วนพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโครงการของคุณ.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}