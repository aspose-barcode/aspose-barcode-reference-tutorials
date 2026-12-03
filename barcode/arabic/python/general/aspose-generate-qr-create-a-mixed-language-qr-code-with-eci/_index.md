---
category: general
date: 2026-12-03
description: Aspose يولد رمز QR مع دعم ECI في بايثون – تعلم كيفية إضافة ECI وإنشاء
  باركود QR من سلسلة تحتوي على نص بلغات مختلطة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: ar
lastmod: 2026-12-03
og_description: Aspose تولد رمز QR مع ECI في بايثون. هذا الدليل يوضح كيفية إضافة ECI،
  وإنشاء باركود QR من سلسلة نصية، ومعالجة البيانات متعددة اللغات.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose توليد QR – QR متعدد اللغات مع ECI في بايثون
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
title: 'Aspose توليد QR: إنشاء رمز QR متعدد اللغات مع ECI باستخدام بايثون'
url: /ar/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: إنشاء رمز QR متعدد اللغات مع ECI في بايثون

إذا كنت بحاجة إلى إنشاء صور **aspose generate qr** تحتوي على أكثر من لغة، يوضح لك هذا الدليل كيفية القيام بذلك ببضع أسطر فقط من بايثون. ستتعلم كيفية إضافة مقاطع ECI (Extended Channel Identifier)، دمج النص العادي والنص المشفر، وأخيرًا إنشاء رمز QR من سلسلة يُظهر كلًا من الأحرف الإنجليزية والروسية.

إنشاء رموز QR ببيانات متعددة اللغات هو طلب شائع لملصقات الشحن الدولية، والمواد التسويقية متعددة اللغات، أو أي تطبيق يحتاج إلى تضمين نص Unicode في رمز واحد. بحلول نهاية هذا الدرس ستحصل على سكريبت كامل الوظيفة يُنشئ رمز QR بدعم ECI، وستفهم لماذا كل خطوة مهمة.

## المتطلبات المسبقة

- تثبيت Python 3.8 أو أحدث.
- رخصة **Aspose.BarCode for Python via .NET** سارية (التقييم المجاني يكفي للتعلم).
- تنفيذ `pip install aspose.barcode` في بيئة العمل الافتراضية الخاصة بك.
- إلمام أساسي بمعايير رموز QR (اختياري لكنه مفيد).

> **نصيحة احترافية:** حافظ على تحديث نسخة Aspose الخاصة بك؛ الإصدار الأخير (حتى ديسمبر 2026) يتضمن إصلاحات للأخطاء المتعلقة بمعالجة ECI.

## الخطوة 1: استيراد مساحات الأسماء المطلوبة من Aspose

أول شيء تقوم به عند **aspose generate qr** هو استيراد فئات توليد الباركود. استيراد ما تحتاجه فقط يحافظ على خفة السكريبت.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` يوفر الفئة `BarcodeGenerator` التي تقوم فعليًا برسم الرمز.
- `ExtCodetextBuilder` يتيح لك بناء **qr code with eci**، وهو أمر أساسي لبيانات متعددة اللغات.

## الخطوة 2: بناء نص الترميز الموسع

يمكن أن يحتوي **qr barcode from string** على نص عادي، أو نص مشفر بـ ECI، أو مزيج من الاثنين. يقوم `ExtCodetextBuilder` بتجريد الصياغة منخفضة المستوى المطلوبة وفقًا لمواصفات QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### لماذا نستخدم `add_eci_codetext`؟

خطوة **how to add eci** حاسمة لأن رموز QR تستخدم الترميز الافتراضي ISO‑8859‑1. بتحديد ECI 26، تخبر القارئ أن البايتات التالية هي UTF‑8، مما يسمح بتفسير أحرف مثل “Привет” بشكل صحيح. تخطي هذه الخطوة سيؤدي إلى مخرجات مشوشة في معظم الماسحات.

## الخطوة 3: استرجاع نص الترميز الموسع المدمج

بعد أن يجمع الباني بين مقاطع النص العادي وECI، تستخرج سلسلة واحدة يمكن للمولد استخدامها.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

القيمة المطبوعة تشبه ما يلي:

```
Extended codetext: HELLO[ECI26] – Привет
```

الجزء داخل الأقواس هو التمثيل الداخلي لمقطع ECI؛ لن تحتاج إلى تعديلها يدويًا مرة أخرى.

## الخطوة 4: توليد رمز QR باستخدام Aspose

الآن بعد أن لديك **qr barcode from string**، مرره إلى `BarcodeGenerator`. كما تحدد نوع الترميز (`QR`) ويمكنك اختيارياً ضبط أبعاد الصورة أو مستوى تصحيح الأخطاء.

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

### ما يفعله الكود

- `EncodeTypes.QR` يخبر Aspose باستخدام رموز QR.
- `error_correction = H` يزيد من التكرار، وهو مفيد عندما يحتوي QR على بيانات متعددة اللغات.
- طريقة `save` تكتب ملف PNG يمكنك فتحه بأي عارض صور.

## الخطوة 5: التحقق من النتيجة

افتح `qr_extended.png` باستخدام ماسح هاتف ذكي أو مُفكك QR على الإنترنت يدعم ECI (مثل عرض ZXing على الويب). يجب أن ترى:

```
HELLO – Привет
```

كلا من الكلمة الإنجليزية **HELLO** والتحية الروسية **Привет** يظهران بشكل صحيح، مما يؤكد أن **qr code with eci** تم إنشاؤه بنجاح.

## الأخطاء الشائعة وكيفية تجنبها

| المشكلة | السبب | الحل |
|-------|-------|-----|
| نص روسي مشوش | قيمة ECI مفقودة أو خاطئة | استخدم `add_eci_codetext(26, ...)` للـ UTF‑8 |
| الماسح لا يستطيع قراءة الرمز | مستوى تصحيح الأخطاء منخفض | عيّن `error_correction` إلى `Q` أو `H` |
| الملف لم يُحفظ | المجلد غير موجود | أنشئ المجلد الهدف (`os.makedirs("output", exist_ok=True)`) قبل الحفظ |
| خطأ في استيراد Aspose | إصدار الحزمة غير صحيح | قم بالترقية باستخدام `pip install --upgrade aspose.barcode` |

## توسيع المثال

يمكنك إضافة المزيد من مقاطع اللغة عن طريق استدعاء `add_eci_codetext` بشكل متكرر:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

كل استدعاء يضيف مقطع ECI آخر، مما يتيح لك إنشاء **mixed language qr** حقيقي يحتوي على الإنجليزية والروسية واليابانية والصينية في رمز واحد.

## السكريبت الكامل للنسخ السريع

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

شغّل السكريبت باستخدام `python generate_qr.py`. ستُحفظ الصورة الناتجة في مجلد `output`.

## الخلاصة

أنت الآن تعرف كيف تُنشئ رموز **aspose generate qr** التي تجمع بين مقاطع النص العادي ومقاطع النص المشفر بـ ECI، مما يتيح **qr barcode from string** يحتوي على محتوى متعدد اللغات. باستخدام `ExtCodetextBuilder` وطريقة `add_eci_codetext`، يمكنك إنشاء **qr code with eci** بثقة لأي نص Unicode تحتاجه.

بعد ذلك، استكشف ميزات Aspose الأخرى مثل الألوان المخصصة، دمج الشعار، أو توليد دفعات من رموز QR من بيانات CSV. هذه المواضيع توسّع المفاهيم التي تم تناولها هنا وتسمح لك ببناء حلول باركود متعددة اللغات وقوية لبيئات الإنتاج.

---

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إنشاء صورة رمز QR في بايثون باستخدام Aspose.Barcode – دليل كامل](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [استخدام extcodetextbuilder Aspose: إنشاء رموز QR بنص ECI مختلط](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [كيفية إنشاء باركود مع ECI باستخدام Aspose.Barcode بايثون](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}