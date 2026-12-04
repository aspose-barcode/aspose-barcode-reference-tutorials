---
category: general
date: 2026-12-03
description: Aspose สร้าง QR code พร้อมการสนับสนุน ECI ใน Python – เรียนรู้วิธีเพิ่ม
  ECI และสร้างบาร์โค้ด QR จากสตริงที่มีข้อความหลายภาษา
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: th
lastmod: 2026-12-03
og_description: Aspose สร้าง QR code พร้อม ECI ด้วย Python คู่มือนี้แสดงวิธีเพิ่ม
  ECI, สร้างบาร์โค้ด QR จากสตริง, และจัดการข้อมูลหลายภาษา.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose สร้าง QR – QR หลายภาษาแบบผสมกับ ECI ใน Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose สร้าง QR: สร้าง QR โค้ดหลายภาษาโดยใช้ ECI ใน Python'
url: /th/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: สร้าง QR โค้ดหลายภาษาแบบผสมกับ ECI ใน Python

หากคุณต้องการ **aspose generate qr** รูปภาพที่มีภาษามากกว่าหนึ่งภาษา คู่มือฉบับนี้จะแสดงวิธีทำในไม่กี่บรรทัดของ Python คุณจะได้เรียนรู้วิธีเพิ่มส่วน ECI (Extended Channel Identifier) รวมข้อความธรรมดาและข้อความที่เข้ารหัส และสุดท้ายสร้าง QR barcode จากสตริงที่แสดงอักขระภาษาอังกฤษและรัสเซียพร้อมกัน

การสร้าง QR code ที่มีข้อมูลหลายภาษาเป็นความต้องการทั่วไปสำหรับฉลากการจัดส่งระหว่างประเทศ วัสดุการตลาดหลายภาษา หรือแอปพลิเคชันใด ๆ ที่ต้องฝังข้อความ Unicode ไว้ในสัญลักษณ์เดียว เมื่อจบบทเรียนนี้คุณจะมีสคริปต์ทำงานเต็มรูปแบบที่สร้าง QR code รองรับ ECI และคุณจะเข้าใจว่าทำไมแต่ละขั้นตอนจึงสำคัญ

## Prerequisites

ก่อนเริ่มทำงาน ให้ตรวจสอบว่าคุณมี:

- Python 3.8 หรือใหม่กว่า
- ใบอนุญาต **Aspose.BarCode for Python via .NET** ที่ใช้งานได้ (รุ่นประเมินฟรีใช้เพื่อการเรียนรู้ได้)
- รันคำสั่ง `pip install aspose.barcode` ในสภาพแวดล้อม virtual environment ของคุณ
- ความคุ้นเคยพื้นฐานกับมาตรฐาน QR code (ไม่บังคับแต่เป็นประโยชน์)

> **Pro tip:** ให้รักษาเวอร์ชัน Aspose ให้เป็นรุ่นล่าสุด; รุ่นล่าสุด (ณ ธันวาคม 2026) มีการแก้ไขบั๊กสำหรับการจัดการ ECI

## Step 1: Import the required Aspose namespaces

สิ่งแรกที่คุณทำเมื่อ **aspose generate qr** คือการนำเข้าคลาสสำหรับสร้างบาร์โค้ด การนำเข้าเฉพาะที่จำเป็นทำให้สคริปต์เบาและรวดเร็ว

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` มีคลาส `BarcodeGenerator` ที่ทำหน้าที่เรนเดอร์สัญลักษณ์จริง
- `ExtCodetextBuilder` ช่วยคุณสร้างส่วน **qr code with eci** ซึ่งจำเป็นสำหรับข้อมูลหลายภาษา

## Step 2: Build the extended codetext

**qr barcode from string** สามารถประกอบด้วยข้อความธรรมดา, ข้อความที่เข้ารหัสด้วย ECI หรือการผสมผสานของทั้งสอง `ExtCodetextBuilder` จะจัดการไวยากรณ์ระดับต่ำตามสเปค QR

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Why use `add_eci_codetext`?

ขั้นตอน **how to add eci** มีความสำคัญเพราะ QR code โดยปกติใช้การเข้ารหัส ISO‑8859‑1 การระบุ ECI 26 จะบอก decoder ว่าไบต์ต่อไปเป็น UTF‑8 ทำให้ตัวอักษรอย่าง “Привет” แสดงได้อย่างถูกต้อง หากข้ามขั้นตอนนี้จะทำให้ผลลัพธ์เป็นข้อความเสียหายบนสแกนเนอร์ส่วนใหญ่

## Step 3: Retrieve the combined extended codetext

เมื่อ builder มีทั้งส่วนข้อความธรรมดาและส่วน ECI แล้ว คุณสามารถดึงสตริงเดียวที่ generator ใช้ได้

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

ค่าที่พิมพ์ออกมาจะมีลักษณะคล้ายกับ:

```
Extended codetext: HELLO[ECI26] – Привет
```

ส่วนที่อยู่ในวงเล็บเหลี่ยมเป็นการแสดงผลภายในของส่วน ECI; คุณไม่จำเป็นต้องแก้ไขด้วยตนเองอีกต่อไป

## Step 4: Generate the QR barcode using Aspose

ตอนนี้คุณมี **qr barcode from string** แล้ว ให้ส่งให้ `BarcodeGenerator` พร้อมระบุประเภทการเข้ารหัส (`QR`) และอาจตั้งค่าขนาดภาพหรือระดับการแก้ไขข้อผิดพลาด

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### What the code does

- `EncodeTypes.QR` บอก Aspose ให้ใช้สัญลักษณ์ QR
- `error_correction = H` เพิ่มความทนทานสูงสุด ซึ่งมีประโยชน์เมื่อ QR มีข้อมูลหลายภาษา
- เมธอด `save` จะเขียนไฟล์ PNG ที่คุณสามารถเปิดด้วยโปรแกรมดูรูปใดก็ได้

## Step 5: Verify the result

เปิดไฟล์ `qr_extended.png` ด้วยแอปสแกนบนสมาร์ทโฟนหรือดีมอนออนไลน์ที่รองรับ ECI (เช่น ZXing demo) คุณควรเห็น:

```
HELLO – Привет
```

คำว่าอังกฤษ **HELLO** และคำทักทายรัสเซีย **Привет** ปรากฏอย่างถูกต้อง ยืนยันว่า **qr code with eci** ถูกสร้างสำเร็จ

## Common pitfalls and how to avoid them

| Issue | Cause | Fix |
|-------|-------|-----|
| ข้อความรัสเซียเป็นอักขระเสีย | ค่าหรือการกำหนด ECI ผิด | ใช้ `add_eci_codetext(26, ...)` สำหรับ UTF‑8 |
| สแกนเนอร์อ่านไม่ออก | ระดับการแก้ไขข้อผิดพลาดต่ำ | ตั้ง `error_correction` เป็น `Q` หรือ `H` |
| ไฟล์ไม่ถูกบันทึก | โฟลเดอร์ปลายทางไม่มี | สร้างโฟลเดอร์เป้าหมาย (`os.makedirs("output", exist_ok=True)`) ก่อนบันทึก |
| เกิดข้อผิดพลาดการนำเข้า Aspose | เวอร์ชันแพคเกจไม่ตรง | อัปเกรดด้วย `pip install --upgrade aspose.barcode` |

## Extending the example

คุณสามารถเพิ่มส่วนภาษาอื่น ๆ ได้โดยเรียก `add_eci_codetext` ซ้ำหลายครั้ง:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

แต่ละครั้งจะเพิ่มส่วน ECI อีกหนึ่งส่วน ทำให้คุณสร้าง **mixed language qr** ที่มีอังกฤษ, รัสเซีย, ญี่ปุ่น, จีน อยู่ในสัญลักษณ์เดียวได้จริง

## Full script for quick copy‑paste

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

รันสคริปต์ด้วย `python generate_qr.py` ภาพผลลัพธ์จะอยู่ในโฟลเดอร์ `output`

## Conclusion

ตอนนี้คุณรู้วิธี **aspose generate qr** ที่รวมส่วนข้อความธรรมดาและส่วนที่เข้ารหัสด้วย ECI ทำให้ได้ **qr barcode from string** ที่มีเนื้อหาหลายภาษา ด้วยการใช้ `ExtCodetextBuilder` และเมธอด `add_eci_codetext` คุณสามารถสร้าง **qr code with eci** สำหรับข้อความ Unicode ใด ๆ ที่ต้องการได้อย่างมั่นใจ

ต่อไปลองสำรวจฟีเจอร์ Aspose อื่น ๆ เช่น การกำหนดสีแบบกำหนดเอง, การฝังโลโก้, หรือการสร้าง QR จำนวนมากจากไฟล์ CSV สิ่งเหล่านี้ต่อยอดจากแนวคิดในบทนี้และช่วยให้คุณสร้างโซลูชันบาร์โค้ดหลายภาษาแบบมืออาชีพสำหรับสภาพแวดล้อมการผลิต

---


## What Should You Learn Next?


บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานอื่น ๆ ในโปรเจกต์ของคุณ

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}