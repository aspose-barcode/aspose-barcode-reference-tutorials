---
category: barcode
date: 2026-12-30
description: إنشاء رمز شريطي PDF417 في C# بسرعة. تعلّم كيفية تمكين وضع الضغط، ضبط
  عدد الأعمدة، وحفظ النتيجة كصورة PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: ar
lastmod: 2026-12-30
og_description: إنشاء رمز شريطي PDF417 في C# باستخدام Aspose.BarCode. يوضح هذا الدليل
  كيفية تمكين وضع الضغط، وتحديد عدد الأعمدة، وإنشاء صورة PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: إنشاء باركود PDF417 في C# – دليل الوضع المضغوط
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: إنشاء باركود PDF417 في C# مع الوضع المضغوط – دليل خطوة بخطوة
url: /ar/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# إنشاء باركود PDF417 في C# مع وضعية الضغط – دليل خطوة بخطوة

إذا كنت بحاجة إلى **إنشاء باركود PDF417 في C#**، يقدّم لك هذا الدليل حلاً كاملاً وجاهزًا للتنفيذ. سترى كيف تقوم مكتبة Aspose.BarCode بإنشاء رمز PDF417 مضغوط، وتخصيص حجم الوحدة، وحفظ النتيجة كملف PNG.

إنشاء باركود PDF417 شائع عندما تحتاج إلى ترميز كميات كبيرة من البيانات لتذاكر، بطاقات الصعود، أو ملصقات المخزون. بنهاية هذا الدرس ستحصل على برنامج كونسول مستقل ينتج صورة باركود PDF417 مضغوط ببضع أسطر من الشيفرة فقط.

## ما يغطيه هذا الدرس

* تثبيت حزمة **Aspose.BarCode** عبر NuGet.  
* تهيئة البُعد X (حجم الوحدة) وعدد الأعمدة.  
* تمكين وضعية الضغط عن طريق تقصير الرمز.  
* حفظ الباركود كصورة PNG والتحقق من النتيجة.  

**المتطلبات المسبقة**: .NET 6+ SDK، بيئة تطوير متوافقة مع C# (Visual Studio، VS Code، Rider)، واتصال بالإنترنت لتثبيت حزمة NuGet. لا تحتاج إلى خبرة سابقة في الباركود.

## الخطوة 1: تثبيت مكتبة Aspose.BarCode

افتح الطرفية في مجلد المشروع وشغّل:

```bash
dotnet add package Aspose.BarCode
```

توفر حزمة `Aspose.BarCode` الكائنات `BarcodeGenerator` و `EncodeTypes` والعدد `BarCodeImageFormat` المستخدم في المثال.

## الخطوة 2: إنشاء هيكل تطبيق كونسول

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### لماذا كل سطر مهم

* **تهيئة المولد** – `EncodeTypes.Pdf417` يختار رموز PDF417. يُظهر النص التجريبي دعم Unicode؛ يمكن لـ PDF417 ترميز أي مجموعة أحرف 8‑بت.  
* **البُعد X** – يتحكم في الحجم الفعلي لكل وحدة (أصغر مربع أسود أو أبيض). قيمة `2` بكسل تُنتج صورة واضحة مناسبة لمعظم الشاشات.  
* **الأعمدة** – تُضبط عرض الباركود. عدد أقل من الأعمدة يجعل الرمز أضيق لكنه يزيد عدد الصفوف.  
* **وضعية الضغط** – ضبط `Truncate = true` يزيل الصفوف الفارغة غير الضرورية، مما ينتج رمزًا أكثر إحكامًا.  
* **الحفظ** – طريقة `Save` تكتب الصورة إلى القرص. `BarCodeImageFormat.Png` توفر ضغطًا بدون فقد، مثالي للمعالجة اللاحقة أو الطباعة.

## إعدادات إضافية لـ PDF417 قد تجدها مفيدة

| الإعداد | الوصف | القيمة النموذجية |
|---------|-------|-------------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | الحد الأقصى للصفوف؛ `0` يتيح للمكتبة حساب القيمة تلقائيًا. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | مستوى تصحيح الأخطاء (0‑8). القيم الأعلى تزيد من التكرار. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | عدد كلمات تصحيح الأخطاء. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | الهامش الأبيض حول الباركود (بكسل). | `10` |

جرّب هذه القيم لتلبية متطلبات الماسح المحددة أو القيود البصرية.

## كيف تعمل وضعية الضغط – نظرة أعمق

تعمل وضعية الضغط عن طريق **تقصير** الرمز بعد آخر صف بيانات. تحدد المكتبة الحد الأدنى لعدد الصفوف اللازمة لتخزين الحمولة وتستبعد أي صفوف حشو فارغة. هذا يقلل من الارتفاع الكلي، وهو مفيد بشكل خاص لتذاكر الهواتف المحمولة حيث تكون مساحة الشاشة محدودة.

> **نصيحة احترافية:** عند تمكين `Truncate`، اختبر دائمًا الباركود مع الماسح المستهدف. بعض الماسحات القديمة تتوقع الرمز بالحجم الكامل وقد ترفض النسخ المقصرة. الماسحات الحديثة، مع ذلك، تتعامل مع PDF417 المضغوط دون مشاكل.

## حساب عدد الأعمدة ديناميكيًا

إذا كنت تحتاج إلى باركود يتناسب مع عرض محدد، احسب عدد الأعمدة بناءً على حجم الوحدة المطلوب:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

تعديل عدد الأعمدة أثناء التشغيل يتيح لك إنشاء باركودات تتكيف مع أحجام ملصقات مختلفة أو مكونات واجهة المستخدم.

## النتيجة المتوقعة

تشغيل البرنامج ينشئ ملفًا باسم **CompactPdf417.png** في مجلد المشروع. الصورة تشبه الشكل التالي:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="باركود PDF417 مضغوط تم عرضه كصورة PNG"}

الباركود يحتوي على السلسلة Unicode `"Åspóse.Barcóde©"` وتم عرضه في وضعية الضغط، لذا يشغل صفوفًا أقل من رمز PDF417 القياسي.

## الأخطاء الشائعة وكيفية تجنّبها

1. **عدم عرض الأحرف Unicode** – تأكد من أن السلسلة المصدر مشفّرة كـ UTF‑8. يتعامل مُنشئ `BarcodeGenerator` مع ذلك تلقائيًا، ولكن إذا قرأت النص من ملف، افتحه باستخدام `Encoding.UTF8`.  
2. **البُعد X صغير جدًا** – القيم الأقل من `1` بكسل قد تنتج صورة غير واضحة على الطابعات عالية الدقة. التزم بـ `1` بكسل أو أكثر.  
3. **عدم توافق الماسح مع وضعية الضغط** – اختبر مع الجهاز الفعلي. إذا فشل الماسح، اضبط `Truncate = false` كحل احتياطي.  
4. **مشكلات مسار الملف** – استخدم مسارًا مطلقًا أو `Path.Combine(Environment.CurrentDirectory, "output.png")` لتجنب أخطاء الأذونات.

## ملخص الشيفرة المصدرية الكاملة



## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [إنشاء باركودات PDF417 باستخدام Aspose.BarCode لـ .NET – ترميز PDF417 مضغوط](/barcode/english/net/compact-pdf417-encoding/)
- [إنشاء باركود PDF417 كصورة PNG في C# – دليل خطوة بخطوة](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [كيفية إنشاء باركود micro pdf417 في C# – دليل خطوة بخطوة](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)