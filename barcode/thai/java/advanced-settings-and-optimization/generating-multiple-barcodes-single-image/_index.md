---
date: 2026-12-19
description: เรียนรู้วิธีสร้าง QR code java และสร้างบาร์โค้ดหลายรายการบนภาพเดียวโดยใช้
  Aspose.BarCode for Java รวมถึงการตั้งค่า โค้ด และการแก้ไขปัญหา
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: การสร้างบาร์โค้ดหลายรายการบนภาพเดียว
og_description: สร้าง QR code java และรวมหลายประเภทของบาร์โค้ดเป็นภาพเดียวโดยใช้ Aspose.BarCode
  for Java คู่มือขั้นตอนต่อขั้นตอนนี้แสดงตัวอย่างโค้ด เคล็ดลับการกำหนดค่า และคำแนะนำการแก้ไขปัญหาเพื่อการสร้างบาร์โค้ดที่เชื่อถือได้
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: สร้าง QR code java – สร้างบาร์โค้ดหลายรายการบนภาพ
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: สร้าง QR code java – สร้างบาร์โค้ดหลายรายการบนภาพเดียว
url: /th/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# สร้าง QR code java – สร้างบาร์โค้ดหลายรายการบนภาพเดียว

## บทนำ

ในบทเรียนนี้คุณจะได้เรียนรู้ **วิธีสร้าง QR code java** และรวมหลายประเภทบาร์โค้ดต่าง ๆ ไว้บนแคนวาสเดียวโดยใช้ **Aspose.BarCode for Java** ไม่ว่าคุณต้องการป้าย QR ขนาดกะทัดรัด, บาร์โค้ดสินค้า, หรือการผสมผสานระหว่างสัญลักษณ์ 2‑D และเชิงเส้น คู่มือนี้จะพาคุณผ่านทุกขั้นตอน—ตั้งแต่การตั้งค่าโครงการจนถึงการบันทึกรูปภาพรวมสุดท้าย—เพื่อให้คุณเริ่มผสานการสร้างบาร์โค้ดเข้าไปในแอปพลิเคชัน Java ของคุณได้ทันที วิธีการนี้ทำงานบน Java 8 และรุ่นใหม่กว่า, และโค้ดเดียวกันสามารถนำไปใช้ได้ทั้งบนเดสก์ท็อป, เซิร์ฟเวอร์, หรือ Android

## คำตอบอย่างรวดเร็ว
- **ควรใช้ไลบรารีอะไร?** Aspose.BarCode for Java ให้ชุดสัญลักษณ์ที่ครบถ้วนที่สุด  
- **สามารถสร้างบาร์โค้ดประเภทต่าง ๆ พร้อมกันได้หรือไม่?** ได้, คุณสามารถผสม CODE_39, QR, AZTEC และอื่น ๆ บนแคนวาสเดียวได้  
- **ต้องมีลิขสิทธิ์สำหรับการพัฒนาหรือไม่?** ลิขสิทธิ์ทดลองฟรีใช้สำหรับการทดสอบ; ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการผลิต  
- **รองรับเวอร์ชัน Java ใด?** รองรับ Java 8 และรุ่นใหม่ทั้งหมด  
- **รูปแบบผลลัพธ์สามารถกำหนดค่าได้หรือไม่?** สามารถส่งออกภาพรวมเป็น PNG, JPEG, BMP หรือ TIFF

## create QR code java คืออะไร?

`create QR code java` คือกระบวนการแปลงสตริงข้อความเป็นเมทริกซ์สองมิติที่สมาร์ทโฟนหรือสแกนเนอร์บาร์โค้ดสามารถอ่านได้ ใน Java เมทริกซ์นี้จะถูกเรนเดอร์เป็นไฟล์ภาพที่สามารถแสดง, พิมพ์, หรือฝังในเอกสารอื่น ๆ Aspose.BarCode for Java จัดการการเข้ารหัส, ระดับการแก้ไขข้อผิดพลาด, และการเรนเดอร์พิกเซลให้คุณ ไม่ต้องจัดการการปรับแต่งภาพระดับล่างด้วยตนเอง

## ทำไมต้องใช้ Aspose.BarCode Java เพื่อสร้างบาร์โค้ดใน Java?

Aspose.BarCode รองรับสัญลักษณ์กว่า 50 รายการ—รวมถึง QR, Data Matrix, Code 128, AZTEC, และโค้ดเชิงเส้นแบบดั้งเดิม—ทำให้เป็นไลบรารีบาร์โค้ด Java ที่หลากหลาย มันเรนเดอร์ภาพที่มีการแอนติเอเลียสจนถึง 1200 dpi และสามารถสร้างไฟล์เรสเตอร์ได้สูงสุด 2000 × 2000 พิกเซล API แบบ pure‑Java ทำงานบน JVM ใดก็ได้ ไม่ว่าจะเป็นเซิร์ฟเวอร์ในองค์กรหรือคอนเทนเนอร์บนคลาวด์

ประโยชน์เพิ่มเติมรวมถึงผลลัพธ์ความละเอียดสูง, ตัวเลือกการปรับแต่งที่กว้างขวาง, และ API ที่ตรงไปตรงมาซึ่งทำงานได้บนแพลตฟอร์มหลักทั้งหมด

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำตามขั้นตอนต่อไปนี้ให้ตรวจสอบว่าคุณมี:

- ความเข้าใจพื้นฐานของ Java อย่างมั่นคง  
- JDK 8 หรือใหม่กว่า ติดตั้งและกำหนดค่าใน `PATH` ของคุณ  
- JAR ของ Aspose.BarCode for Java (ดาวน์โหลดจากหน้า Aspose.BarCode for Java อย่างเป็นทางการ)  
- IDE เช่น IntelliJ IDEA หรือ Eclipse สำหรับแก้ไขและรันตัวอย่าง  
- (ไม่บังคับ) ไฟล์ลิขสิทธิ์ทดลอง หากต้องการประเมินฟีเจอร์เต็มโดยไม่มีข้อจำกัด

## นำเข้า namespace

คำสั่ง import จะนำคลาสของ Aspose.BarCode เข้ามาในสโคป ทำให้คุณสามารถอ้างอิงได้โดยไม่ต้องใช้ชื่อเต็ม  

- `BarcodeGenerator` เป็นคลาสหลักที่สร้างภาพบาร์โค้ดจากสตริงข้อมูล  
- `EncodeTypes` เป็น enum ที่ระบุสัญลักษณ์บาร์โค้ดที่ต้องการสร้าง  
- `BarCodeImageFormat` กำหนดรูปแบบภาพผลลัพธ์สำหรับบาร์โค้ดที่สร้างขึ้น

## ขั้นตอนที่ 1: ตั้งค่าไดเรกทอรีทรัพยากร

**resource directory** คือโฟลเดอร์บนระบบไฟล์ของคุณที่บันทึกภาพบาร์โค้ดที่สร้างทั้งหมด การกำหนดค่าเพียงครั้งเดียวช่วยให้โครงการของคุณเป็นระเบียบและทำความสะอาดไฟล์เก่าได้ง่าย

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## ขั้นตอนที่ 2: สร้างคอลเลกชันของบาร์โค้ด

`HashMap<String, EncodeTypes>` เก็บสตริงข้อมูลของแต่ละบาร์โค้ดพร้อมกับสัญลักษณ์ที่คุณต้องการใช้ `HashMap` เป็นคอลเลกชันของ Java ที่แมปคีย์กับค่า คอลเลกชันนี้เป็นตัวขับลูปการสร้างต่อไป

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## ขั้นตอนที่ 3: สร้างภาพบาร์โค้ด

ลูปการสร้างจะวนผ่าน `HashMap`, สร้าง `BarcodeGenerator` สำหรับแต่ละรายการ, และเรียก `generateBarCodeImage()` เพื่อรับ `BufferedImage`  

`BarcodeGenerator` คือคลาสหลักใน Aspose.BarCode for Java ที่สร้างภาพบาร์โค้ดจากสตริงข้อมูล  

`BufferedImage` เป็นคลาสของ Java ที่แทนภาพในหน่วยความจำ ซึ่งคุณสามารถวาดต่อบนแคนวาสอื่นได้ ภาพทั้งหมดจะถูกเพิ่มเข้าไปใน `ArrayList<BufferedImage>` เพื่อใช้ในการคอมโพสท์ต่อไป `ArrayList` เป็นการทำรายการที่ปรับขนาดได้ใน Java

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## ขั้นตอนที่ 4: สร้างภาพรวม

แรกเริ่มอัลกอริทึมจะคำนวณ **ความกว้างสูงสุด** ของภาพบาร์โค้ดทั้งหมดและ **ความสูงรวม** ที่ต้องการเพื่อจัดเรียงเป็นแนวตั้งพร้อมช่องว่างที่กำหนด จากนั้นจะสร้าง `BufferedImage` ขนาดนั้นและวาดแต่ละบาร์โค้ดลงบนแคนวาสโดยใช้วัตถุ `Graphics2D`  

`Graphics2D` เป็นคลาสของ Java ที่ให้ความสามารถการเรนเดอร์ 2D สำหรับวาดรูปทรงและภาพ การใช้ `Graphics2D` ตัวเดียวซ้ำหลายครั้งช่วยลดภาระการจัดสรรวัตถุและเพิ่มประสิทธิภาพเมื่อประมวลผลหลายสิบบาร์โค้ด

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## ขั้นตอนที่ 5: บันทึกผลลัพธ์

สุดท้ายภาพคอมโพสท์จะถูกเขียนลงดิสก์ด้วย `ImageIO.write` โดยใช้รูปแบบที่คุณระบุ (PNG, JPEG, BMP หรือ TIFF) `ImageIO.write` จะเขียน `BufferedImage` ไปยังไฟล์ในรูปแบบที่เลือก เส้นทางไฟล์เป็นเส้นทางสัมพันธ์กับไดเรกทอรีทรัพยากรที่กำหนดไว้ก่อนหน้า ทำให้คุณค้นหาไฟล์ผลลัพธ์จากสภาพแวดล้อมการพัฒนาได้ง่าย

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## กรณีการใช้งานทั่วไปสำหรับการสร้างบาร์โค้ดหลายรายการ

- **ป้ายบรรจุภัณฑ์** – รวมบาร์โค้ดสินค้า, รหัสล็อต, และรหัสการจัดส่งบนป้ายเดียวเพื่อลดต้นทุนการพิมพ์  
- **บัตรเข้าร่วมงาน** – ฝัง QR, Data Matrix, และ Code 128 สำหรับสถานีสแกนต่าง ๆ ภายในสถานที่จัดงาน  
- **การจัดการสินค้าคงคลัง** – แสดง SKU, ข้อมูลแท็ก RFID, และหมายเลขซีเรียลพร้อมกันเพื่อการตรวจสอบและติดตามที่รวดเร็ว  
- **ป้ายราคาปลีก** – แสดงบาร์โค้ด UPC ควบคู่กับ QR code ที่ลิงก์ไปยังรายละเอียดสินค้าออนไลน์ ทั้งหมดบนแผ่นพิมพ์เดียว

## การแก้ไขปัญหาและเคล็ดลับ

- **ปัญหาขนาดภาพ** – ปรับค่า `offset` เพื่อเพิ่มหรือ ลดช่องว่างระหว่างบาร์โค้ด  
- **สัญลักษณ์ที่ไม่รองรับ** – ตรวจสอบว่าเวอร์ชัน Aspose.BarCode ของคุณรองรับประเภทบาร์โค้ดที่ต้องการ; รุ่นใหม่มักเพิ่มโค้ด 2‑D เพิ่มเติม  
- **ประสิทธิภาพ** – ใช้ `Graphics2D` ตัวเดียวเมื่อสร้างภาพจำนวนมากในลูปเพื่อให้การจัดสรรวัตถุลดลง  
- **การใช้หน่วยความจำ** – สำหรับชุดข้อมูลขนาดใหญ่, พิจารณาเขียนบาร์โค้ดแต่ละอันลงไฟล์ชั่วคราวและคอมโพสท์โดยใช้ API สตรีมมิ่งเพื่อหลีกเลี่ยงการเก็บ `BufferedImage` ทั้งหมดในหน่วยความจำพร้อมกัน

## คำถามที่พบบ่อย

**Q: สามารถปรับแต่งลักษณะของบาร์โค้ดแต่ละอันในภาพที่สร้างได้หรือไม่?**  
A: ได้. ใช้คุณสมบัติของ `BarcodeGenerator` เช่น `setBarColor`, `setBackgroundColor`, และ `setXDimension` เพื่อกำหนดสไตล์ให้แต่ละบาร์โค้ดแยกกันก่อนเพิ่มลงบนแคนวาส

**Q: Aspose.BarCode รองรับสัญลักษณ์บาร์โค้ดหลายประเภทหรือไม่?**  
A: แน่นอน. ไลบรารีรองรับสัญลักษณ์กว่า 50 รายการ รวมถึง CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13, และ AZTEC ตามที่แสดงในบทเรียนนี้

**Q: จะนำ Aspose.BarCode ไปใช้ในโครงการ Java ของฉันอย่างไร?**  
A: ดาวน์โหลด JAR จากหน้า Aspose.BarCode for Java library download page, เพิ่มเข้าไปใน classpath ของโครงการ, แล้ว import namespace ที่จำเป็นตามส่วน “นำเข้า namespace”

**Q: สามารถใช้ Aspose.BarCode สำหรับแอปพลิเคชันเชิงพาณิชย์ได้หรือไม่?**  
A: ได้. ซื้อไลเซนส์จากหน้า Aspose.BarCode license purchase page เพื่อยกเลิกข้อจำกัดของรุ่นทดลองและรับการสนับสนุนเต็มรูปแบบสำหรับการผลิต

**Q: มีตัวเลือกรุ่นทดลองสำหรับ Aspose.BarCode หรือไม่?**  
A: มี. ไฟล์ลิขสิทธิ์ทดลองฟรีพร้อมให้ดาวน์โหลดจากหน้า Aspose.BarCode free trial download page, ให้คุณเข้าถึง API ทั้งหมดเพื่อการประเมินผล

**Q: จะสร้าง QR code ความละเอียดสูงสำหรับการพิมพ์อย่างไร?**  
A: ตั้งค่าคุณสมบัติ `setResolutionDpi` บน `BarcodeGenerator` ก่อนเรียก `generateBarCodeImage()`, แล้วบันทึกผลลัพธ์ในรูปแบบที่ไม่มีการสูญเสียคุณภาพเช่น PNG

**Q: ถ้าภาพรวมดูเหมือนถูกตัดขาดควรทำอย่างไร?**  
A: ตรวจสอบว่าการคำนวณ `offset` และขนาดแคนวาสได้คำนึงถึงความสูงของบาร์โค้ดทั้งหมดหรือไม่; การเพิ่มความสูงของแคนวาสหรือการลดขนาดบาร์โค้ดแต่ละอันจะช่วยแก้ปัญหาการตัดขาดส่วนใหญ่

## บทความที่เกี่ยวข้อง

- [How to Create Barcode Image Java – Add Border with Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [How to Generate Barcode Java: Save to Streams with Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [How to Generate Barcode Java and Print Barcode with Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Last Updated:** 2026-12-19  
**Tested With:** Aspose.BarCode for Java 24.11  
**Author:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}