---
category: general
date: 2026-12-30
description: إنشاء صورة باركود في بايثون بسرعة—توليد باركود Databar Expanded Stacked
  مع أعمدة مخصصة، إضافة نص، وتعلم كيفية حفظ الباركود كملف PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: ar
lastmod: 2026-12-30
og_description: إنشاء صورة باركود في بايثون مع هذا الدرس. تعلم كيفية توليد باركود
  مع النص، ضبط الأعمدة، وحفظ الباركود بصيغة PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: إنشاء صورة باركود في بايثون – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: كيفية إنشاء صورة الباركود في بايثون وتكوين الأعمدة
url: /ar/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# كيفية إنشاء صورة باركود في بايثون وتكوين الأعمدة

إذا كنت بحاجة إلى **إنشاء صورة باركود** من خلال كود بايثون، فإن هذا الدليل يوضح لك بالضبط كيفية ذلك. سنقوم بإنشاء باركود Databar Expanded Stacked يتضمن نصًا مخصصًا، وتكوين عدد الأعمدة، ثم حفظ النتيجة كملف PNG.  

يتساءل العديد من المطورين عن كيفية **إنشاء باركود مع نص** مع التحكم أيضًا في تفاصيل التخطيط مثل عدد الأعمدة. يجيب هذا الشرح على هذا السؤال ويقدم مثالًا جاهزًا للتنفيذ.

ستتبع كل خطوة، بدءًا من تثبيت المكتبة المطلوبة إلى تخصيص معلمات الباركود وأخيرًا كتابة الصورة إلى القرص. لا تحتاج إلى أي وثائق خارجية—فقط انسخ الكود، شغّله، وستحصل على صورة باركود يمكنك تضمينها في التقارير أو الملصقات أو صفحات الويب.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

* Python 3.8+ مثبت.
* الوصول إلى حزمة `python-barcode` أو أي SDK للباركود يتيح فئة `BarcodeGenerator` (المثال يستخدم واجهة برمجة تطبيقات تشبه `aspose.barcode` الافتراضية، لكن المفاهيم تنطبق على معظم المكتبات).
* صلاحية كتابة في الدليل الذي تنوي حفظ الصورة فيه.

إذا لم تقم بتثبيت المكتبة بعد، نفّذ:

```bash
pip install aspose-barcode
```

> **نصيحة احترافية:** استخدم بيئة افتراضية (`python -m venv venv`) للحفاظ على عزل الاعتمادات.

## الخطوة 1: استيراد فئات الباركود وإنشاء المولد

أول شيء يجب عليك القيام به لإنشاء **صورة باركود** هو إنشاء كائن مولد مع الترميز المطلوب والنص الذي تريد ترميزه.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*لماذا هذه الخطوة مهمة*: يربط `BarcodeGenerator` بين نوع الباركود (`EncodeTypes.DatabarExpandedStacked`) والنص القابل للقراءة البشرية. إذا تخطيت معامل النص، ستكون الصورة المولدة فارغة أو تحتوي على بيانات افتراضية، مما يفسد هدف **إنشاء باركود مع نص**.

## الخطوة 2: كيفية تكوين الأعمدة للباركود

بشكل افتراضي، يستخدم تنسيق Databar Expanded Stacked عمودًا واحدًا. لضبط الكثافة البصرية، يمكنك تعيين خاصية `columns` في مجموعة المعاملات `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### فهم إعداد العمود

* **ما الذي يفعله:** زيادة عدد الأعمدة توزع البيانات المشفرة عبر مزيد من الشرائح العمودية، مما يجعل الباركود أوسع ولكن أسهل للماسحات للقراءة عند طباعته بأحجام أكبر.  
* **متى تستخدمه:** إذا كان لملصقك مساحة أفقية كافية أو كنت تحتاج إلى موثوقية مسح أعلى، يُنصح بتكوين الأعمدة.  
* **حالة حافة:** تعيين `columns` إلى قيمة خارج النطاق المسموح (عادةً 1‑4) يثير استثناءً. يجب دائمًا التحقق من صحة القيمة إذا كانت من مدخلات المستخدم.

## الخطوة 3: كيفية حفظ الباركود كملف صورة

الآن بعد أن تم تكوين المولد بالكامل، يمكنك **حفظ الباركود** كملف PNG (أو أي تنسيق مدعوم). طريقة `save` تأخذ مسار الهدف وتعداد تنسيق الصورة.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*لماذا هذا مهم*: عملية `save` تكتب التمثيل النقطي إلى القرص، مما يتيح لك تضمين الملف في ملفات PDF أو صفحات HTML أو طباعته مباشرة. استخدام `BarCodeImageFormat.PNG` يضمن ضغطًا بدون فقدان وتوافقًا واسعًا.

### النتيجة المتوقعة

تشغيل الخطوات الثلاث أعلاه ينتج ملفًا باسم `DatabarExpandedCols4.png`. فتح الملف يظهر **صورة باركود** تشبه الشكل التالي:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="باركود Databar Expanded Stacked تم إنشاؤه بواسطة بايثون مع 4 أعمدة محفوظ كملف PNG"}

تحتوي الصورة على النص المشفر “Databar Expanded Stacked long” أسفل الخطوط، مما يؤكد أننا نجحنا في **إنشاء باركود مع نص**.

## مثال كامل قابل للتنفيذ

بجمع كل شيء معًا، إليك سكريبت مستقل يمكنك نسخه ولصقه في `create_barcode.py` وتشغيله:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

تشغيل هذا السكريبت ينتج نفس ملف PNG المذكور سابقًا. لا تتردد في تغيير قيمة `columns` أو تعداد `EncodeTypes` أو سلسلة النص لتناسب حالتك الخاصة.

## الأسئلة الشائعة وحلول المشكلات

| السؤال | الجواب |
|----------|--------|
| **هل يمكنني إنشاء أنواع أخرى من الباركود؟** | نعم. استبدل `EncodeTypes.DatabarExpandedStacked` بأي قيمة تعداد مدعومة، مثل `EncodeTypes.Code128` أو `EncodeTypes.QR`. |
| **ماذا إذا كان الدليل غير موجود؟** | طريقة `save` تُطلق استثناء `FileNotFoundError`. أنشئ الدليل أولاً (`os.makedirs(output_dir, exist_ok=True)`). |
| **كيف يمكنني تغيير تنسيق الصورة؟** | مرّر قيمة مختلفة لـ `BarCodeImageFormat`، مثل `BarCodeImageFormat.JPEG` أو `BarCodeImageFormat.BMP`. |
| **هل هناك طريقة لتحديد دقة الصورة؟** | نعم. اضبط `generator.parameters.image.resolution` قبل استدعاء `save`. |
| **ماذا إذا احتجت إلى تضمين الباركود في ملف PDF؟** | أنشئ ملف PNG أولاً، ثم استخدم مكتبة PDF (مثل `reportlab`) لإدراج الصورة. |

## نصائح للاستخدام في الإنتاج

* **تحقق من صحة الإدخال** – دائمًا قم بتنقية النص الذي تمرره إلى المولد لتجنب هجمات الحقن إذا كان المصدر من تحكم المستخدم.  
* **تخزين الصور المولدة مؤقتًا** – إذا تم طلب نفس الباركود بشكل متكرر، احفظ ملف PNG وقدّمه من القرص أو شبكة CDN.  
* **معالجة دفعات** – غلف منطق الإنشاء داخل حلقة لتوليد عدة باركودات في تشغيل واحد، مع إعادة استخدام كائن `BarcodeGenerator` واحد لتحسين الأداء.

## الخلاصة

أنت الآن تعرف كيف **تنشئ ملفات صورة باركود** في بايثون، **تنشئ باركود مع نص**، **تضبط الأعمدة**، و**تحفظ الباركود** كملف PNG. باتباع عملية الثلاث خطوات—تهيئة المولد، ضبط عدد الأعمدة، وكتابة الصورة—يمكنك تضمين الباركود في أي سير عمل يعتمد على بايثون، من أنظمة المخزون إلى توليد التقارير الآلية.

هل أنت مستعد لاستكشاف المزيد؟ جرّب إنشاء رموز QR، تعديل الألوان، أو دمج النتيجة مباشرةً في ملف PDF باستخدام `reportlab`. كل من هذه الإضافات يبني على الأساسيات نفسها التي تم تغطيتها هنا، مما يضمن منحنى تعلم سلس.

برمجة سعيدة!

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إنشاء صورة باركود في بايثون باستخدام Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [كيفية إنشاء باركود QR وتصديره كصورة PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [كيفية إنشاء صورة باركود بريدي باستخدام بايثون](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)