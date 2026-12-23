---
category: general
date: 2026-12-22
description: เรียนรู้วิธีสร้างบาร์โค้ดใน Python โดยใช้สัญลักษณ์ Planet คู่มือขั้นตอนนี้ยังแสดงวิธีสร้างบาร์โค้ด
  Planet ที่มีแถบว่าง
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: th
lastmod: 2026-12-22
og_description: วิธีสร้างบาร์โค้ดใน Python ด้วยสัญลักษณ์ Planet. ปฏิบัติตามคำแนะนำนี้เพื่อสร้างบาร์โค้ด
  Planet ด้วยขนาดที่กำหนดเองและบาร์ว่าง.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: วิธีสร้างบาร์โค้ดด้วย Planet barcode ใน Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: วิธีสร้างบาร์โค้ดด้วย Planet barcode ใน Python
url: /th/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้างบาร์โค้ดด้วย Planet barcode ใน Python

หากคุณต้องการทราบ **วิธีสร้างบาร์โค้ด** ด้วย Python คู่มือนี้จะพาคุณผ่านขั้นตอนทั้งหมด เราจะยังแสดงวิธี **สร้าง Planet barcode** ที่สามารถปรับขนาดได้และมีบาร์ว่าง แล้วบันทึกผลลัพธ์เป็นไฟล์ PNG

การสร้างบาร์โค้ดโดยอัตโนมัติช่วยขจัดขั้นตอนการใช้โปรแกรมกราฟิกแบบแมนนวลและรับประกันว่าการสแกนทุกครั้งจะสอดคล้องกัน เมื่อจบบทเรียนนี้คุณจะสามารถ:

* ติดตั้งไลบรารีที่จำเป็น
* เริ่มต้นตัวสร้าง Planet barcode ด้วยข้อมูลของคุณ
* ปรับค่า X‑dimension เพื่อรายละเอียดที่ละเอียดขึ้น
* แสดงบาร์โค้ดโดยมีบาร์ว่าง (ไม่เติมสี)
* บันทึกภาพลงดิสก์และตรวจสอบผลลัพธ์

ตัวอย่างนี้ใช้ไลบรารี **Aspose.BarCode for Python via .NET** ซึ่งรองรับสัญลักษณ์บาร์โค้ดกว่า 150 แบบ รวมถึงรูปแบบ Planet ที่ใช้กันน้อย

## ข้อกำหนดเบื้องต้น

| ข้อกำหนด | เหตุผล |
|-------------|--------|
| Python 3.9 or newer | ไลบรารีนี้ทำงานบน .NET 6+ ซึ่งเปิดให้ใช้ใน Python ผ่าน `pythonnet`. |
| `pip` (Python package manager) | เพื่อติดตั้งแพ็กเกจ Aspose.BarCode. |
| A writeable directory for the output image | สคริปต์จะบันทึกไฟล์ PNG ไปยังตำแหน่งนี้. |

### ติดตั้งแพ็กเกจ Aspose.BarCode

```bash
pip install aspose-barcode
```

หากคุณพบ `ImportError` เกี่ยวกับ .NET runtime ที่หายไป ให้ติดตั้ง .NET 6 SDK ล่าสุดจากเว็บไซต์ของ Microsoft และตรวจสอบว่า `dotnet` อยู่ใน PATH ของคุณ

## วิธีสร้างบาร์โค้ด – ตัวอย่าง Python ฉบับเต็ม

สคริปต์ต่อไปนี้เป็นตัวอย่างที่ทำงานได้โดยอิสระและสามารถรันได้ ซึ่ง **สร้าง Planet barcode** ตั้งค่าบาร์ว่าง และบันทึกภาพเป็น `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**ทำไมแต่ละขั้นตอนจึงสำคัญ**

1. **การสร้างตัวสร้าง** – คลาส `BarcodeGenerator` เป็นจุดเริ่มต้นสำหรับบาร์โค้ดทุกประเภท โดยการส่งค่า `EncodeTypes.PLANET` คุณบอกไลบรารีให้ใช้สัญลักษณ์ Planet ซึ่งเหมาะกับบริการไปรษณีย์ในบางประเทศ
2. **การตั้งค่า X‑dimension** – คุณสมบัติ `x_dimension.pixels` ควบคุมความกว้างของโมดูลเดียว ค่า `4` จะให้บาร์โค้ดความละเอียดสูงขึ้นซึ่งยังคงสแกนได้และให้รายละเอียดภาพมากขึ้น
3. **การแสดงบาร์ว่าง** – การตั้งค่า `filled_bars` เป็น `False` บอกให้ตัวเรนเดอร์วาดเฉพาะโครงร่างของบาร์เท่านั้น ซึ่งมีประโยชน์เมื่อคุณต้องการลักษณะ “เปลือยเปล่า” สำหรับแบรนด์หรือข้อจำกัดด้านการออกแบบ
4. **การบันทึกเป็น PNG** – `BarCodeImageFormat.PNG` สร้างภาพแบบ lossless ทำให้คมชัดของขอบที่จำเป็นต่อการสแกนที่เชื่อถือได้

### ผลลัพธ์ที่คาดหวัง

การรันสคริปต์จะสร้างไฟล์ที่คล้ายกับภาพด้านล่าง (ภาพเป็นเพียงตัวอย่างเพื่อการอธิบาย)

![Planet barcode ที่มีบาร์ว่างสร้างโดย Python](/images/planet-empty-bars.png){: .align-center alt="โค้ด Python สร้าง Planet barcode และบันทึกเป็น PNG"}

เปิด `output/PlanetEmptyBars.png` ด้วยโปรแกรมดูภาพใดก็ได้; คุณควรเห็นรูปแบบสี่เหลี่ยมของบาร์ที่ไม่ได้เติมสีซึ่งแทนสตริงตัวเลข `123456`. การสแกนภาพด้วยเครื่องอ่านบาร์โค้ดที่รองรับ Planet จะคืนค่าข้อมูลเดิม

## ขั้นตอนการสร้าง Planet barcode ด้วยตัวเลือกที่กำหนดเอง

หากคุณต้องการปรับบาร์โค้ดเพิ่มเติม API ของ Aspose.BarCode มีพารามิเตอร์เพิ่มเติมหลายอย่าง ด้านล่างเป็นตัวแปรทั่วไปที่คุณอาจพบขณะ **สร้าง Planet barcode**

### ปรับขนาดภาพและสีพื้นหลัง

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### เปลี่ยนสีพื้นหน้า

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### ส่งออกเป็นรูปแบบอื่น

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### การจัดการข้อมูลที่ไม่เป็นตัวเลข

Planet barcode ยอมรับตัวเลขได้สูงสุดหกตัวเท่านั้น การพยายามเข้ารหัส `"ABC123"` จะทำให้เกิด `ArgumentException` ตรวจสอบอินพุตของคุณก่อนเรียก `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## ความผิดพลาดทั่วไปและเคล็ดลับมืออาชีพ

| ข้อผิดพลาด | วิธีหลีกเลี่ยง |
|---------|-----------------|
| **ไม่มี .NET runtime** | ติดตั้ง .NET 6 SDK ล่าสุดและตรวจสอบว่า `dotnet --info` ทำงานโดยไม่มีข้อผิดพลาด. |
| **ความยาวข้อมูลไม่ถูกต้อง** | Planet barcode ยอมรับได้สูงสุดหกหลัก; ตัดหรือเติมข้อความตามต้องการ. |
| **ข้อผิดพลาดสิทธิ์ไฟล์** | ตรวจสอบว่าไดเรกทอรีที่เขียนมีอยู่และคุณมีสิทธิ์เขียน ใช้ `os.makedirs(..., exist_ok=True)` ตามตัวอย่าง. |
| **ขนาดภาพไม่คาดคิด** | ขนาดภาพเริ่มต้นอาจเล็กเกินไปสำหรับการพิมพ์; กำหนดค่า `image.width` และ `image.height` อย่างชัดเจน. |
| **สับสนกับแฟล็ก `filled_bars`** | `True` แสดงบาร์เต็ม; `False` แสดงโครงร่าง ตรวจสอบแฟล็กให้ตรงกับสไตล์ที่ต้องการ. |

**เคล็ดลับ:** เมื่อสร้างบาร์โค้ดจำนวนมากเป็นชุด ให้ใช้ตัวอย่าง `BarcodeGenerator` เพียงหนึ่งอันและอัปเดตเฉพาะคุณสมบัติ `code_text` นี้จะลดภาระการสร้างอ็อบเจกต์และเร่งการประมวลผล

## ตรวจสอบว่าบาร์โค้ดทำงานได้

หลังจากบันทึก PNG แล้ว คุณสามารถใช้แอปสแกนบาร์โค้ดฟรีใดก็ได้ (เช่น ZXing Companion) เพื่อตรวจสอบข้อมูล:

1. เปิดแอปสแกนบนอุปกรณ์มือถือของคุณ
2. ชี้กล้องไปที่ `PlanetEmptyBars.png` ที่แสดงบนหน้าจอของคุณ
3. แอปควรแสดง `123456` (หรือข้อมูลใดก็ตามที่คุณเข้ารหัส)

หากเครื่องสแกนรายงานข้อผิดพลาด ให้ตรวจสอบว่า:

* ภาพไม่ได้ถูกบีบอัด (ใช้ PNG เพื่อคุณภาพ lossless).
* ค่า X‑dimension ไม่ได้ตั้งค่าต่ำเกินไป (ค่าต่ำกว่า 2 พิกเซลอาจทำให้อ่านไม่ได้).
* ข้อมูลบาร์โค้ดต้องเป็นตัวเลขเท่านั้นตามกฎของ Planet.

## สรุป

ในบทเรียนนี้คุณได้เรียนรู้ **วิธีสร้างบาร์โค้ด** ด้วย Python และโดยเฉพาะ **วิธีสร้าง Planet barcode** ที่มีบาร์ว่าง ขนาดโมดูลกำหนดเอง และส่งออกเป็น PNG ตัวอย่างที่ทำงานได้เต็มรูปแบบแสดงขั้นตอนที่จำเป็นทั้งหมด — ตั้งแต่การติดตั้งแพ็กเกจ Aspose.BarCode จนถึงการตรวจสอบภาพสุดท้าย

คุณสามารถต่อยอดจากพื้นฐานนี้ได้โดย:

* สร้างสัญลักษณ์อื่น (QR, Code128, DataMatrix) เพียงเปลี่ยน `EncodeTypes.PLANET`.
* รวมการสร้างบาร์โค้ดเข้ากับเว็บเซอร์วิสหรือกระบวนการประมวลผลเป็นชุด.
* ปรับสี, ขนาด, และรูปแบบภาพให้สอดคล้องกับแนวทางแบรนด์ของคุณ.

ขอให้เขียนโค้ดอย่างสนุกสนาน และสแกนของคุณแม่นยำเสมอ!

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานอื่นในโครงการของคุณ

- [วิธีสร้าง Planet barcode PNG ด้วย Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [วิธีสร้างบาร์โค้ดพร้อมข้อความโดยใช้รูปแบบ Planet ใน Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [วิธีสร้าง Planet barcode พร้อมบาร์เต็มและบาร์ว่าง](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}