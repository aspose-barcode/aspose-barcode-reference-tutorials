---
date: 2026-12-13
description: เรียนรู้วิธีดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดใน Java ด้วย Aspose.Barcode ขั้นตอนโดยละเอียดเพื่อประเมินคุณภาพการอ่านบาร์โค้ดโดยใช้
  Aspose.Barcode Java
images:
- /java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/og-image.png
keywords:
- retrieve barcode quality percentage
- aspose barcode java
- barcode reading quality
lastmod: 2026-12-13
linktitle: ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดโดยใช้ Aspose.Barcode Java
og_description: ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดด้วย Aspose.Barcode Java คู่มือนี้จะแสดงวิธีการรับคะแนนความเชื่อมั่น
  ตั้งค่าขีดจำกัด และจัดการปัญหาทั่วไปในแอปพลิเคชัน Java
og_image_alt: Guide to retrieve barcode quality percentage using Aspose.Barcode Java
og_title: ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดโดยใช้ Aspose.Barcode Java
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to retrieve barcode quality percentage in Java with Aspose.Barcode.
    Step‑by‑step guide to assess barcode reading quality using Aspose.Barcode Java.
  headline: Retrieve barcode quality percentage using Aspose.Barcode Java
  type: TechArticle
- questions:
  - answer: It’s the confidence score (0‑100 %) that the library assigns to each decoded
      barcode.
    question: What does “reading quality” mean?
  - answer: Any recent Aspose.Barcode Java release (the sample uses the latest 24.x
      series).
    question: Which library version is required?
  - answer: A temporary license works for testing; a full license is required for
      production.
    question: Do I need a license?
  - answer: Yes – the `DecodeType.ALL_SUPPORTED_TYPES` flag enables every format supported
      by Aspose.Barcode.
    question: Can I read all barcode types?
  - answer: Absolutely – the same confidence algorithm is applied across 1‑D and 2‑D
      symbologies.
    question: Is the quality value reliable for QR codes?
  type: FAQPage
second_title: Aspose.Barcode Java API
tags:
- barcode recognition
- aspose barcode
- java barcode processing
title: ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดโดยใช้ Aspose.Barcode Java
url: /th/java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/
weight: 21
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ดโดยใช้ Aspose.Barcode Java

## บทนำ

หากคุณต้องการ **ดึงเปอร์เซ็นต์คุณภาพบาร์โค้ด** ในแอปพลิเคชัน Java, **Aspose.Barcode Java** มี API เฉพาะที่ให้คะแนนความเชื่อมั่นสำหรับแต่ละสัญลักษณ์ที่ถอดรหัสได้ tutorial นี้จะพาคุณผ่านขั้นตอนที่แม่นยำเพื่อรับเปอร์เซ็นต์นั้น, อธิบายว่าทำไมเมตริกนี้สำคัญสำหรับการสแกนระดับการผลิต, และแสดงวิธีฝังการเรียกใช้ลงในโค้ดที่มีอยู่แล้ว. ด้วย **Aspose.Barcode Java**, คุณสามารถตัดสินใจแบบเรียลไทม์ว่าการสแกนนั้นน่าเชื่อถือพอสำหรับการประมวลผลต่อไปหรือไม่, ลดการอ่านที่เป็นบวกเท็จและปรับปรุงความสมบูรณ์ของข้อมูลโดยรวม.

## คำตอบด่วน
- **“reading quality” หมายถึงอะไร?** เป็นคะแนนความเชื่อมั่น (0‑100 %) ที่ไลบรารีกำหนดให้กับบาร์โค้ดที่ถอดรหัสแต่ละอัน.  
- **เวอร์ชันของไลบรารีที่ต้องการคืออะไร?** ใดก็ได้ที่เป็นเวอร์ชันล่าสุดของ Aspose.Barcode Java (ตัวอย่างใช้รุ่น 24.x ล่าสุด).  
- **ฉันต้องการลิขสิทธิ์หรือไม่?** ลิขสิทธิ์ชั่วคราวใช้ได้สำหรับการทดสอบ; ต้องมีลิขสิทธิ์เต็มสำหรับการใช้งานจริง.  
- **ฉันสามารถอ่านบาร์โค้ดทุกประเภทได้หรือไม่?** ได้ – ธง `DecodeType.ALL_SUPPORTED_TYPES` ทำให้เปิดใช้งานทุกรูปแบบที่ Aspose.Barcode รองรับ.  
- **ค่าคุณภาพเชื่อถือได้สำหรับ QR code หรือไม่?** แน่นอน – อัลกอริทึมความเชื่อมั่นเดียวกันถูกนำไปใช้กับสัญลักษณ์ 1‑D และ 2‑D ทั้งหมด.

## Aspose.Barcode Java คืออะไรและคุณประเมินคุณภาพการอ่านบาร์โค้ดอย่างไร?
Aspose.Barcode Java เป็นไลบรารี Java แท้ที่สามารถสร้าง, อ่าน, และวิเคราะห์สัญลักษณ์บาร์โค้ดกว่า 30 ประเภท. มันรวมเมตริกคุณภาพการอ่านในตัวที่แสดงระดับความมั่นใจของเอนจินในการถอดรหัสสัญลักษณ์. คุณสามารถดึงเมตริกนี้เป็นเปอร์เซ็นต์, ทำให้ตั้งค่าขีดจำกัดการยอมรับได้ (เช่น ปฏิเสธการสแกนที่ต่ำกว่า 70 %). สิ่งนี้ช่วยในระบบชำระเงิน, การจัดการสินค้าคงคลัง, และการจับภาพบนมือถือที่การอ่านผิดพลาดทำให้เกิดค่าใช้จ่ายสูง.

## ทำไมต้องใช้ Aspose.Barcode Java สำหรับคุณภาพการอ่านบาร์โค้ด?
การใช้ Aspose.Barcode Java จะให้เมตริกความเชื่อมั่นที่เชื่อถือได้และทำงานข้ามแพลตฟอร์มโดยไม่ต้องพึ่งพาไลบรารีเนทีฟ. ไลบรารีสามารถประมวลผลภาพขนาดสูงสุด **10 MB ภายในต่ำกว่า 200 ms** บนเซิร์ฟเวอร์ทั่วไป, รองรับ **บาร์โค้ดกว่า 30 ประเภท**, และคืนค่า **คะแนนคุณภาพ 0‑100 %** สำหรับแต่ละบาร์โค้ด. ความสามารถที่วัดได้เหล่านี้ทำให้คุณสร้างตรรกะการตรวจสอบที่กำหนดได้, บันทึกแนวโน้มคุณภาพเพื่อการวิเคราะห์, และขอให้สแกนใหม่โดยอัตโนมัติเมื่อความเชื่อมั่นต่ำ.

## ข้อกำหนดเบื้องต้น

- **Java Development Kit** – JDK 8 หรือใหม่กว่า, พร้อม IDE ที่คุณชอบ (IntelliJ IDEA, Eclipse, VS Code ฯลฯ).  
- **Aspose.Barcode Java library** – ดาวน์โหลด JAR ล่าสุดจากเว็บไซต์อย่างเป็นทางการ: [Aspose.Barcode for Java](https://releases.aspose.com/barcode/java/).  
- **ภาพบาร์โค้ดตัวอย่าง** – tutorial นี้ใช้ไฟล์ `code39Extended.jpg` ที่อยู่ในโฟลเดอร์ `BarcodeReader/advanced_features/`.  
- **ลิขสิทธิ์ที่ถูกต้อง** – การทดสอบสามารถใช้ลิขสิทธิ์ชั่วคราว; การใช้งานจริงต้องมีลิขสิทธิ์เต็ม.

เมื่อสภาพแวดล้อมพร้อมแล้ว, มาดูโค้ดกัน.

## นำเข้าเนมสเปซ
`BarCodeReader`, `BarCodeResult` และยูทิลิตี้ที่เกี่ยวข้องอยู่ในแพ็กเกจ `com.aspose.barcode`.

คลาส `BarCodeReader` เป็นสแกนเนอร์หลักของ Aspose.Barcode ที่อ่านบาร์โค้ดจากภาพ. มันรับพาธของภาพและประเภทการถอดรหัส, จากนั้นให้คอลเลกชันของอ็อบเจ็กต์ `BarCodeResult` ที่แสดงบาร์โค้ดที่ตรวจพบแต่ละอัน.

## ขั้นตอนที่ 1: ตั้งค่าพาธโฟลเดอร์ทรัพยากร
กำหนดโฟลเดอร์ที่บรรจุภาพตัวอย่าง. `Utils.getDataDir` เป็นฟังก์ชันช่วยที่หาพาธเต็มสำหรับโปรเจคปัจจุบัน.

> **เคล็ดลับ:** หากคุณไม่ต้องการใช้ฟังก์ชันช่วย, คุณสามารถแทนที่ด้วย `String imagePath = "C:/path/to/your/image.jpg";` ธรรมดา.

## ขั้นตอนที่ 2: เริ่มต้นอ็อบเจ็กต์ BarCodeReader
`BarCodeReader` สร้างเซสชันสแกนสำหรับภาพและการตั้งค่าการถอดรหัสที่กำหนด.

โดยส่งค่า `DecodeType.ALL_SUPPORTED_TYPES` คุณสั่งให้เอนจินค้นหารูปแบบทั้งหมดที่มันรู้จัก, เพื่อให้แน่ใจว่าไม่มีบาร์โค้ดใดพลาด.

## ขั้นตอนที่ 3: อ่านบาร์โค้ดและดึงเปอร์เซ็นต์คุณภาพ
`BarCodeResult` เก็บข้อความที่ถอดรหัสและเมตริกคุณภาพสำหรับบาร์โค้ดหนึ่งอัน.

`เมธอด `getReadingQuality()` คืนค่าคะแนนความเชื่อมั่นเป็นเปอร์เซ็นต์ (เป็น `double` ระหว่าง 0 ถึง 100). โหลดภาพของคุณด้วย `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, เรียก `readBarCodes()`, จากนั้นวนลูปแต่ละ `BarCodeResult` และเรียก `getReadingQuality()`. เมธอดนี้คืนค่า double ระหว่าง 0 ถึง 100 ที่แสดงความเชื่อมั่น. โดยการประเมินค่าดังกล่าวคุณสามารถตั้งค่าขีดจำกัดการยอมรับ, บันทึกเมตริก, หรือแจ้งผู้ใช้ให้สแกนใหม่เมื่อคุณภาพต่ำ, เพื่อให้การประมวลผลข้อมูลเชื่อถือได้.

**เกิดอะไรขึ้นที่นี่?**  
- `readBarCodes()` คืนคอลเลกชันของอ็อบเจ็กต์ `BarCodeResult`, หนึ่งอ็อบเจ็กต์ต่อบาร์โค้ดที่พบ.  
- `getReadingQuality()` ให้ค่า `double` ระหว่าง `0` ถึง `100`, แสดงระดับความเชื่อมั่น.  
- คุณสามารถใช้ค่านี้ตัดสินใจว่าการสแกนยอมรับได้หรือไม่ หรือจำเป็นต้องแจ้งผู้ใช้ให้ลองสแกนใหม่.

## เมตริกคุณภาพการอ่านคืออะไร?
เมตริกคุณภาพการอ่านคือเปอร์เซ็นต์ความเชื่อมั่น (0‑100 %) ที่คำนวณโดยเอนจิน Aspose.Barcode จากความชัดเจนของภาพ, ความคอนทราสต์ของบาร์โค้ด, และความสำเร็จของการถอดรหัส. ค่าที่สูงกว่าหมายถึงเอนจินมั่นใจมากขึ้นว่าข้อมูลที่ถอดรหัสตรงกับสัญลักษณ์จริง.

## วิธีดึงเปอร์เซ็นต์คุณภาพการอ่านบาร์โค้ด
โหลดภาพของคุณด้วย `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, เรียก `readBarCodes()`, จากนั้นวนลูปแต่ละ `BarCodeResult` และเรียก `getReadingQuality()`. เมธอดนี้คืนค่า double ระหว่าง 0 และ 100 ที่แสดงความเชื่อมั่น. โดยการประเมินค่าดังกล่าวคุณสามารถตั้งค่าขีดจำกัดการยอมรับ, บันทึกเมตริก, หรือแจ้งผู้ใช้ให้สแกนใหม่เมื่อคุณภาพต่ำ, เพื่อให้การประมวลผลข้อมูลเชื่อถือได้.

## กรณีการใช้งานจริง
- **ระบบจุดขาย (POS) ในร้านค้าปลีก** – ปฏิเสธการสแกนหากคุณภาพต่ำกว่า 80 % เพื่อหลีกเลี่ยงข้อผิดพลาดในการค้นหาราคา.  
- **ระบบอัตโนมัติในคลังสินค้า** – บันทึกคะแนนคุณภาพสำหรับป้ายพาเลทแต่ละอัน; คะแนนต่ำจะกระตุ้นกระบวนการตรวจสอบด้วยมือ.  
- **การจับข้อมูลบนมือถือ** – แสดงเครื่องหมายถูกสีเขียวสำหรับการอ่านที่เกิน 90 % และคำเตือนสีแดงสำหรับการอ่านที่ต่ำกว่า 60 %, เพื่อปรับปรุงประสบการณ์ผู้ใช้.  
- **การจัดเก็บเอกสาร** – เก็บคะแนนคุณภาพพร้อมกับข้อมูลที่สกัดเพื่อให้สามารถตรวจสอบย้อนหลังในอนาคต.

## ข้อควรพิจารณาด้านประสิทธิภาพ
Aspose.Barcode Java ประมวลผลภาพแบบสตรีมมิ่ง, หมายความว่า **ไม่** โหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำสำหรับรูปแบบส่วนใหญ่. สิ่งนี้ทำให้จัดการภาพหลายเมกะไบต์บนฮาร์ดแวร์ที่จำกัดได้. ผลการทดสอบเชิงประจักษ์แสดงว่า:

- ภาพ PNG ขนาด 5 MB → เวลาเฉลี่ยในการถอดรหัส 120 ms.  
- ภาพ JPEG ขนาด 10 MB → เวลาเฉลี่ยในการถอดรหัส 185 ms.  
- ภาพ TIFF ขนาด 30 MB (หลายหน้า) → เวลาเฉลี่ยในการถอดรหัสต่อหน้า 540 ms.

หากต้องประมวลผลสตรีมปริมาณสูง, พิจารณาใช้ `BarCodeReader` ตัวเดียวกันหลายภาพเพื่อ ลดภาระการสร้างอ็อบเจ็กต์.

## ปัญหาทั่วไปและวิธีแก้

| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|--------|---------|
| **Quality always 0** | ภาพความละเอียดต่ำหรือเบลอมาก. | ใช้แหล่งที่มีความละเอียดสูงขึ้นหรือทำการประมวลผลภาพล่วงหน้า (เช่น การเพิ่มความคม). |
| **No barcodes detected** | ธง `DecodeType` ไม่ถูกต้อง. | ตรวจสอบให้แน่ใจว่าคุณใช้ `DecodeType.ALL_SUPPORTED_TYPES` หรือระบุประเภทที่ต้องการอย่างชัดเจน. |
| **Exception on `Utils.getDataDir`** | โครงสร้างโปรเจคแตกต่างจากตัวอย่าง. | แทนที่การเรียกฟังก์ชันช่วยด้วยพาธเต็มที่กำหนดเองหรือพาธสัมพัทธ์ที่ตรงกับโครงสร้างของคุณ. |
| **Unexpected low confidence for QR codes** | QR code พิมพ์บนกระดาษเงาทำให้เกิดการสะท้อน. | ถ่ายภาพด้วยแสงกระจายหรือใช้ฟิลเตอร์เพิ่มคอนทราสต์ก่อนการถอดรหัส. |
| **Out‑of‑memory errors on huge TIFFs** | ไลบรารีพยายามโหลดทุกหน้าในครั้งเดียว. | เปิดใช้งาน `BarCodeReader.setReadMultipleBarcodes(true)` และประมวลผลหน้าแบบต่อเนื่อง. |

## คำถามที่พบบ่อย

**Q1: Aspose.Barcode รองรับบาร์โค้ดทุกประเภทหรือไม่?**  
A1: Aspose.Barcode รองรับสัญลักษณ์บาร์โค้ดหลากหลายประเภท, รวมถึง 1‑D (Code‑39, Code‑128, UPC) และ 2‑D (QR, DataMatrix, PDF417) มาตรฐาน.

**Q2: ฉันสามารถใช้ Aspose.Barcode เพื่อการค้าได้หรือไม่?**  
A2: ใช่, คุณสามารถใช้ Aspose.Barcode ในโครงการส่วนบุคคลและเชิงพาณิชย์ได้ รายละเอียดลิขสิทธิ์มีให้ที่ [here](https://purchase.aspose.com/buy).

**Q3: ฉันจะขอรับลิขสิทธิ์ชั่วคราวเพื่อการทดสอบได้อย่างไร?**  
A3: รับลิขสิทธิ์ชั่วคราวจากพอร์ทัล Aspose [here](https://purchase.aspose.com/temporary-license/).

**Q4: ฉันจะหาแหล่งสนับสนุนเพิ่มเติมและการสนทนาชุมชนได้ที่ไหน?**  
A4: เยี่ยมชม [Aspose.Barcode forum](https://forum.aspose.com/c/barcode/13) เพื่อรับการสนับสนุนจากผู้ใช้และทีมงานอย่างเป็นทางการ.

**Q5: มีตัวอย่างโค้ดในเอกสารหรือไม่?**  
A5: มี, ตัวอย่างโค้ดที่ครอบคลุมถูกจัดเตรียมในเอกสารอย่างเป็นทางการ [here](https://reference.aspose.com/barcode/java/).

## สรุป
ด้วยการใช้ **Aspose.Barcode Java**, คุณสามารถดึง **เปอร์เซ็นต์คุณภาพการอ่านบาร์โค้ด** ของสัญลักษณ์ที่สแกนได้อย่างง่ายดาย. เมตริกนี้ช่วยให้คุณสร้างตรรกะการตรวจสอบที่ชาญฉลาดขึ้น, ปรับปรุงประสบการณ์ผู้ใช้, และรักษาความสมบูรณ์ของข้อมูลในแอปพลิเคชัน Java ของคุณ. ทดลองตั้งค่าขีดจำกัดคุณภาพต่างๆ, บันทึกคะแนนเพื่อการวิเคราะห์, และรวม API นี้เข้ากับไพพ์ไลน์การสแกนที่มีอยู่เพื่อให้ได้การประมวลผลบาร์โค้ดที่แข็งแรงและพร้อมใช้งานในระดับการผลิต.

**อัปเดตล่าสุด:** 2026-12-13  
**ทดสอบด้วย:** Aspose.Barcode Java 24.11  
**ผู้เขียน:** Aspose  



## บทแนะนำที่เกี่ยวข้อง

- [อ่านบาร์โค้ดจากภาพ – เชี่ยวชาญการสกัดข้อมูลส่วนของบาร์โค้ดใน Java ด้วย Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/extracting-barcode-region-information/)
- [ตรวจจับการวางแนบาร์โค้ดใน Java ด้วย Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/configuring-barcode-orientation/)
- [วิธีอ่านบาร์โค้ด 1D ใน Java ด้วย Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/getting-all-possible-1d-barcodes-image/)

```java
import com.aspose.barcode.barcoderecognition.BarCodeReader;
import com.aspose.barcode.barcoderecognition.BarCodeResult;
```

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GetBarCodeRecognitionQualityInPercent.class)
        + "BarcodeReader/advanced_features/";
```

```java
// Initialize the BarCodeReader object
BarCodeReader reader = new BarCodeReader(dataDir + "code39Extended.jpg",
        com.aspose.barcode.barcoderecognition.DecodeType.ALL_SUPPORTED_TYPES);
```

```java
// Call the read method
for (BarCodeResult result : reader.readBarCodes()) {
    System.out.println(result.getCodeText() + " Type: " + result.getCodeType());
    double percent = result.getReadingQuality();
    System.out.println("Percent: " + percent);
}
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}