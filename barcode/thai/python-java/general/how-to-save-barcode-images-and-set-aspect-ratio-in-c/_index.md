---
category: general
date: 2026-12-19
description: เรียนรู้วิธีบันทึกภาพบาร์โค้ดใน C# และวิธีตั้งอัตราส่วนภาพสำหรับบาร์โค้ด
  DataBar Stacked Omnidirectional พร้อมตัวอย่างที่สมบูรณ์และสามารถรันได้
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: th
lastmod: 2026-12-19
og_description: วิธีบันทึกภาพบาร์โค้ดใน C# และวิธีตั้งอัตราส่วนภาพสำหรับบาร์โค้ด DataBar
  Stacked Omnidirectional – คู่มือขั้นตอนโดยละเอียดพร้อมโค้ดเต็ม
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: วิธีบันทึกภาพบาร์โค้ดและตั้งอัตราส่วนภาพใน C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: วิธีบันทึกภาพบาร์โค้ดและตั้งอัตราส่วนภาพใน C#
url: /th/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีบันทึกรูปภาพบาร์โค้ดและตั้งค่าอัตราส่วนภาพใน C#

หากคุณต้องการทราบ **วิธีบันทึกรูปภาพบาร์โค้ด** ใน C# คู่มือนี้จะแสดงขั้นตอนที่แน่นอนให้คุณ เราจะครอบคลุม **วิธีตั้งค่าอัตราส่วนภาพ** สำหรับบาร์โค้ด DataBar Stacked Omnidirectional เพื่อให้คุณควบคุมความหนาแน่นของสัญลักษณ์ที่สร้างขึ้น ในตอนท้ายของบทเรียนคุณจะมีไฟล์ PNG สองไฟล์—แต่ละไฟล์มีอัตราส่วนภาพที่แตกต่างกัน—ถูกบันทึกลงในโฟลเดอร์ที่คุณเลือก

บทเรียนนี้สมมติว่าคุณมีไลบรารี Aspose.BarCode for .NET รุ่นล่าสุดและมีความเข้าใจพื้นฐานเกี่ยวกับ C# ไม่จำเป็นต้องใช้บริการภายนอก; ทุกอย่างทำงานในเครื่องของคุณ คุณจะได้เรียนรู้วิธี:

* กำหนดไดเรกทอรีผลลัพธ์อย่างปลอดภัย
* สร้างบาร์โค้ด DataBar Stacked Omnidirectional ด้วยข้อมูลตัวอย่าง
* ปรับความกว้างบาร์ที่เล็กที่สุด (X‑Dimension) เพื่อให้แสดงผลคมชัด
* เปลี่ยน **อัตราส่วนภาพ** ของสัญลักษณ์ DataBar
* บันทึกบาร์โค้ดเป็นไฟล์ PNG ด้วยรูปแบบภาพที่ถูกต้อง

---

## วิธีบันทึกรูปภาพบาร์โค้ดใน C#

ขั้นตอนแรกคือการเตรียมสภาพแวดล้อมสำหรับการบันทึกไฟล์ โค้ดด้านล่างจะสร้างโฟลเดอร์ผลลัพธ์หากยังไม่มีอยู่ จากนั้นจะเริ่มต้นตัวสร้างบาร์โค้ด

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**ทำไมเรื่องนี้ถึงสำคัญ:**  
*การสร้างโฟลเดอร์โดยโปรแกรม* ป้องกัน `FileNotFoundException` เมื่อคุณเรียก `Save` การตั้งค่า `XDimension` ควบคุมความกว้างบาร์ขั้นต่ำ ซึ่งส่งผลโดยตรงต่อความอ่านง่ายของภาพที่บันทึก

## วิธีตั้งค่าอัตราส่วนภาพสำหรับบาร์โค้ด DataBar

สัญลักษณ์ DataBar ให้คุณควบคุมความสัมพันธ์ระหว่างความสูงและความกว้างผ่านคุณสมบัติ **AspectRatio** การเปลี่ยนค่าดังกล่าวจะทำให้บาร์โค้ดดู “สูง” มากขึ้นหรือค่อนข้างสั้นโดยไม่กระทบต่อข้อมูลที่เข้ารหัส

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**ทำไมคุณควรตั้งค่าอัตราส่วนภาพ:**  
ค่าอัตราส่วนภาพเริ่มต้นอาจทำให้บาร์โค้ดดูบีบอัดเกินไปสำหรับสแกนเนอร์หรือกระบวนการพิมพ์บางประเภท โดยการปรับอัตราส่วนคุณสามารถ:

* เพิ่มพื้นที่แนวตั้งเพื่อเพิ่มความทนทานของสแกนเนอร์ (`AspectRatio = 30`)
* ลดพื้นที่แนวตั้งเมื่อคุณต้องการป้ายที่กะทัดรัด (`AspectRatio = 15`)

**เคล็ดลับกรณีขอบ:** ค่าที่อยู่นอกช่วง 10–40 อาจทำให้เกิดการบิดเบือนหรือข้อผิดพลาดในการเรนเดอร์ ควรทดสอบภาพที่สร้างขึ้นกับสแกนเนอร์เป้าหมายของคุณเสมอ

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นโปรแกรมเต็มที่คุณสามารถคัดลอก วาง และรันได้ รวมถึงคำสั่ง `using` ที่จำเป็น การจัดการโฟลเดอร์ การกำหนดค่าบาร์โค้ด และตรรกะการบันทึก

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**ผลลัพธ์ที่คาดหวัง**

การรันโปรแกรมจะสร้างไฟล์ PNG สองไฟล์ใน `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – บาร์โค้ดที่ค่อนข้างกะทัดรัด
* `DatabarAspectRatio30.png` – บาร์โค้ดที่สูงขึ้นพร้อมกับพื้นที่แนวตั้งเพิ่มขึ้น

ไฟล์ทั้งสองมีข้อมูลที่เข้ารหัสเดียวกัน `(01)12345678901231` และสามารถสแกนได้ด้วยเครื่องอ่านที่รองรับ DataBar ใดก็ได้

## ข้อผิดพลาดทั่วไปและเคล็ดลับปฏิบัติ

| ปัญหา | วิธีหลีกเลี่ยง / แก้ไข |
|-------|------------------------|
| **โฟลเดอร์ผลลัพธ์ไม่มีอยู่** | ใช้ `Directory.CreateDirectory` ตามที่แสดง; คำสั่งนี้ทำงานแบบ idempotent |
| **สิทธิ์การเขียนไม่เพียงพอ** | บันทึกไปยังตำแหน่งที่ผู้ใช้เขียนได้ (เช่น Desktop หรือ `Environment.SpecialFolder.MyDocuments`). |
| **รูปแบบภาพไม่ถูกต้อง** | `BarCodeImageFormat.Png` ให้ภาพแบบ lossless; เปลี่ยนเป็น `Jpeg` เฉพาะเมื่อขนาดไฟล์เป็นปัญหา |
| **อัตราส่วนภาพอยู่นอกช่วง** | รักษาค่าให้อยู่ระหว่าง 10 ถึง 40; ทดสอบกับสแกนเนอร์ของคุณเพื่อหาค่าอัตราส่วนที่เหมาะที่สุด |
| **บาร์โค้ดดูเบลอ** | เพิ่ม `XDimension.Pixels` (เช่น เป็น 3 หรือ 4) เพื่อความละเอียดสูงขึ้น โดยเฉพาะสำหรับสื่อพิมพ์ |

## สรุป

ตอนนี้คุณรู้ **วิธีบันทึกรูปภาพบาร์โค้ด** ใน C# และ **วิธีตั้งค่าอัตราส่วนภาพ** สำหรับสัญลักษณ์ DataBar Stacked Omnidirectional ตัวอย่างเต็มแสดงการเตรียมโฟลเดอร์ การสร้างบาร์โค้ด การปรับอัตราส่วนภาพ และการบันทึกไฟล์—ทั้งหมดในโปรแกรมเดียวที่ทำงานอิสระ

ต่อจากนี้คุณสามารถสำรวจ:

* การสร้างบาร์โค้ดประเภทอื่น (`EncodeTypes.QR`, `EncodeTypes.Code128`, เป็นต้น)
* การส่งออกเป็นรูปแบบเพิ่มเติม (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`)
* การปรับค่า `XDimension` อย่างไดนามิกตามความละเอียดผลลัพธ์
* การรวมภาพที่สร้างเข้าไปใน PDF หรือรายงาน

คุณสามารถทดลองกับอัตราส่วนภาพและรูปแบบภาพต่าง ๆ เพื่อให้ตรงกับความต้องการการสแกนของโครงการของคุณได้อย่างอิสระ ขอให้สนุกกับการเขียนโค้ด!

## สิ่งที่คุณควรเรียนต่อไป

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการนำไปใช้แบบอื่นในโครงการของคุณ

- [วิธีสร้างรูปภาพบาร์โค้ดใน C# ด้วย DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [วิธีสร้างรูปภาพบาร์โค้ดและปรับอัตราส่วนภาพใน C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [วิธีบันทึกรูปภาพบาร์โค้ดใน C# ด้วย BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}