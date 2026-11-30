---
category: general
date: 2026-11-30
description: تعلم كيفية إنشاء باركود PDF417 في C# وتقليل حجم الباركود. يوضح هذا الدليل
  خطوة بخطوة كيفية ضبط حجم الباركود وحفظ الصورة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: ar
lastmod: 2026-11-30
og_description: إنشاء رمز شريطي PDF417 في C# بسرعة. اتبع هذا الدليل لتعلم كيفية إنشاء
  صورة الرمز الشريطي، تقليل حجمه، وتحديد حجمه للحصول على أفضل النتائج.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: إنشاء رمز شريطي PDF417 في C# – دليل كامل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: كيفية إنشاء باركود PDF417 في C# – دليل كامل
url: /ar/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء شريط رمز PDF417 في C# – دليل كامل

إذا كنت بحاجة إلى **إنشاء شريط رمز PDF417** لتذكرة هاتفية، بطاقة هوية، أو ملصق جرد، فإن هذا الدرس يوضح لك بالضبط كيفية القيام بذلك. ستتعرف على كيفية إنشاء صورة شريط رمز، تقليل حجمها، وتحديد أبعاد شريط الرمز بدقة باستخدام بضع أسطر من كود C#.

في الأقسام التالية ستتعلم كيفية تكوين مولد شريط الرمز، تعديل أبعاد الوحدة، اختيار عدد الأعمدة، تفعيل وضع الضغط، وأخيرًا حفظ النتيجة كملف PNG. لا تحتاج إلى أدوات خارجية—فقط مكتبة Aspose.BarCode for .NET (أو أي API متوافق) وبيئة تطوير .NET.

---

## ما ستحتاجه

* .NET 6.0 أو أحدث (الكود يعمل مع .NET Core و .NET Framework)
* إشارة إلى حزمة NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* إلمام أساسي بصياغة C# و Visual Studio (أو بيئة التطوير المتكاملة التي تفضلها)

هذه المتطلبات المسبقة تضمن أن الكود يُترجم دون إعدادات إضافية.

---

## إنشاء شريط رمز PDF417 باستخدام C# (الخطوة الأساسية)

الخطوة الأولى هي إنشاء مثيل من `BarcodeGenerator` وتحديد النوع `EncodeTypes.Pdf417`. هذا يخبر المكتبة أي رموز سيستخدمها.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*لماذا هذا مهم*: إنشاء المثيل باستخدام `EncodeTypes.Pdf417` يختار تلقائيًا قواعد الترميز الصحيحة لـ PDF417، وهو شريط رمز خطي مكدس قادر على تخزين كميات كبيرة من البيانات.

---

## كيفية ضبط حجم شريط الرمز – تعديل أبعاد الوحدة

حجم شريط الرمز البصري يتحكم فيه **بعد الوحدة (X)**، الذي يحدد عرض أصغر عنصر. يمكنك التحكم فيه بالبكسل:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

تعيين `XDimension.Pixels` إلى **2** ينتج شريط رمز مضغوط لكن قابل للقراءة. القيم الأكبر تزيد العرض الكلي، بينما القيم الأصغر تجعل الشريط أكثر ضيقًا. اضبط هذه القيمة لتتناسب مع DPI الطابعة أو دقة الشاشة.

---

## كيفية إنشاء صورة شريط الرمز – اختيار الأعمدة والتنسيق

يتيح لك PDF417 تحديد عدد الأعمدة، مما يؤثر على توازن ارتفاع وعرض شريط الرمز. عدد أقل من الأعمدة ينتج شريطًا أطول؛ عدد أكبر يجعل الشريط أوسع.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

بعد ضبط الأعمدة، يمكنك إنشاء الصورة بأي تنسيق مدعوم (PNG، JPEG، BMP، إلخ). PNG غير مضغوط ويعمل جيدًا لمعظم سيناريوهات واجهة المستخدم.

---

## كيفية تقليل حجم شريط الرمز – تفعيل وضع الضغط

عند الحاجة إلى مساحة أصغر، فعّل **وضع الضغط** عن طريق تقصير شريط الرمز. هذا يزيل الحشو غير الضروري ويقلل حجم الصورة النهائية دون الإضرار بسلامة البيانات.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*نصيحة*: وضع الضغط مفيد بشكل خاص لتطبيقات الهواتف المحمولة حيث تكون مساحة الشاشة محدودة.

---

## حفظ شريط الرمز المُنشأ – الخطوة النهائية

أخيرًا، اكتب شريط الرمز إلى ملف. طريقة `Save` تقبل مسار الملف وتنسيق الصورة كقيمة تعداد.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

عند تشغيل البرنامج، سيحتوي `CompactPdf417.png` على شريط رمز PDF417 واضح يحترم إعدادات الحجم التي حددتها.

---

## مثال كامل قابل للتنفيذ

دمج جميع الأجزاء معًا ينتج برنامجًا مستقلًا يمكنك نسخه، لصقه، وتنفيذه:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**الناتج المتوقع**: يطبع الطرفية مسار الملف، وتظهر صورة PNG شريط رمز PDF417 مضغوط يشفّر السلسلة `"Åspóse.Barcóde©"`.

---

## أسئلة شائعة ومعالجة الحالات الخاصة

| السؤال | الجواب |
|----------|--------|
| *ماذا لو احتوت البيانات على عدد أحرف أكثر مما يستطيع رمز PDF417 واحد استيعابه؟* | يقوم PDF417 تلقائيًا بتقسيم البيانات إلى عدة صفوف. يمكنك زيادة `Columns` أو ترك المكتبة تتعامل مع تجاوز الصفوف. |
| *هل يمكنني تغيير مستوى تصحيح الأخطاء؟* | نعم. استخدم `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). المستويات الأعلى تزيد من التكرار ولكنها تزيد أيضًا من الحجم. |
| *كيف يمكنني إنشاء شريط رمز بخلفية شفافة؟* | قم بتعيين `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` قبل استدعاء `Save`. |
| *هل يدعم Unicode؟* | بالطبع. يستخدم المثال أحرفًا مثل `Å` و `©`. تقوم المكتبة بترميزها باستخدام UTF‑8 داخليًا. |
| *ماذا لو احتجت إلى JPEG بدلاً من PNG؟* | استبدل `BarCodeImageFormat.Png` بـ `BarCodeImageFormat.Jpeg`. عدّل الجودة عبر `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## أفضل الممارسات ونصائح الأداء

* **إعادة استخدام المولد** إذا كنت بحاجة لإنشاء العديد من شفرات الباركود في حلقة—قم بتغيير خاصية `CodeText` فقط بدلاً من إنشاء كائن جديد.
* **تخزين قيم XDimension** في الذاكرة المؤقتة عند إنشاء شفرات الباركود لنفس DPI الطابعة لتجنب إعادة حساب الحجم.
* **تحقق من صحة بيانات الإدخال** قبل الترميز؛ PDF417 يطرح استثناءً إذا كانت السلسلة فارغة أو null.
* **تخلص من الكائنات** عند الانتهاء (مثلاً، ضع المولد داخل كتلة `using`) لتحرير الموارد الأصلية بسرعة.

---

## الخطوات التالية

الآن بعد أن عرفت **كيفية إنشاء صورة شريط الرمز**، **كيفية تقليل حجم شريط الرمز**، و**كيفية ضبط حجم شريط الرمز**، يمكنك استكشاف المواضيع ذات الصلة:

* **إدراج شريط الرمز في PDF** – استخدم Aspose.PDF لوضع صورة PNG مباشرةً على صفحة المستند.
* **مسح شفرات PDF417** – دمج `BarcodeReader` من Aspose.BarCode لفك تشفير الصورة التي أنشأتها للتو.
* **إنشاء شفرات باركود ديناميكي في ASP.NET Core** – إرجاع صورة PNG كاستجابة HTTP لتوليدها في الوقت الفعلي.

كل من هذه الإضافات يبني على المفاهيم التي تم تغطيتها في هذا الدليل ويوسع فائدة سير عمل شفرات الباركود لديك.

---

## الخلاصة

أصبح لديك الآن طريقة كاملة وجاهزة للإنتاج **لإنشاء شريط رمز PDF417** في C#. من خلال تكوين أبعاد الوحدة، عدد الأعمدة، ووضع الضغط يمكنك التحكم في **كيفية ضبط حجم شريط الرمز** و**كيفية تقليل حجم شريط الرمز**، بينما تُظهر طريقة `Save` **كيفية إنشاء صورة شريط الرمز** بتنسيق PNG. جرّب إعدادات مختلفة، دمج الكود في خدماتك الخاصة، واستمتع بإنشاء شفرات باركود موثوقة دون أدوات خارجية.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية إنشاء شريط رمز PDF417 في C# وتحديد حجم شريط الرمز](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [كيفية إنشاء شريط رمز PDF417 في C# – دليل خطوة بخطوة](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [كيفية إنشاء شريط رمز micro PDF417 في C# – دليل خطوة بخطوة](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}