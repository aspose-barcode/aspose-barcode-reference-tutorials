---
category: barcode
date: 2026-12-30
description: إنشاء باركود PDF417 في C# باستخدام Aspose.BarCode، ضبط الأعمدة المخصصة،
  تعيين حجم الوحدة، وتصدير النتيجة كصورة PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: ar
lastmod: 2026-12-30
og_description: إنشاء رمز شريطي PDF417 في C# بأعمدة مخصصة، وضبط حجم الوحدة، وتصديره
  كصورة PNG باستخدام Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: إنشاء رمز شريطي PDF417 – أعمدة مخصصة وتصدير PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: إنشاء رمز شريطي PDF417 بأعمدة مخصصة وتصديره كملف PNG
url: /ar/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# إنشاء رمز شريطي PDF417 بأعمدة مخصصة وتصديره كـ PNG

إذا كنت بحاجة إلى **إنشاء رمز شريطي PDF417** في مشروع .NET، فإن هذا الدليل يوضح لك بالضبط كيفية القيام بذلك. ستتعلم كيفية تكوين الأعمدة المخصصة، ضبط حجم الوحدة، وتصدير الرمز الشريطي كصورة PNG—كل ذلك في بضع أسطر من C#.

إنشاء رمز شريطي PDF417 شائع عندما تريد ترميز كميات كبيرة من البيانات للمسح على الأجهزة المحمولة أو الماسحات المخصصة. يغطي هذا البرنامج التعليمي كل شيء بدءًا من تهيئة المُولد إلى تعديل التخطيط وأخيرًا حفظ الصورة، بحيث يمكنك نسخ الشيفرة مباشرةً إلى تطبيقك الخاص.

## ما ستحتاجه

- .NET 6.0 أو أحدث (تعمل الشيفرة مع .NET Core و .NET Framework أيضًا)  
- **Aspose.BarCode for .NET** – حزمة NuGet مجانية تدعم إنشاء PDF417  
- بيئة تطوير مثل Visual Studio أو VS Code  

## الخطوة 1: إنشاء مُولد PDF417

الخطوة الأولى هي إنشاء `BarcodeGenerator` لرمز PDF417 وتوفير النص الذي تريد ترميزه.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**لماذا هذا مهم:** `EncodeTypes.Pdf417` يخبر المكتبة أي رموز شريطية يجب استخدامها. يمكن أن يحتوي السلسلة على أي أحرف Unicode؛ هنا نوضح معالجة الأحرف ذات اللكنة لإثبات أن المُولد يدعم UTF‑8 بالكامل.

## الخطوة 2: ضبط حجم الوحدة (X‑dimension)

`XDimension` يحدد عرض وحدة واحدة من الرمز الشريطي بالمليمتر. تعديل هذا القيمة يغيّر حجم الصورة الكلي دون التأثير على كثافة البيانات.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**لماذا تضبط X‑dimension:** قيمة أصغر تنتج صورة ذات دقة أعلى، وهو مفيد للطباعة ذات الكثافة العالية. قيمة أكبر تقلل حجم الملف وتسرّع عملية العرض.

## الخطوة 3: تكوين الأعمدة والصفوف المخصصة

يتيح PDF417 التحكم في عدد أعمدة البيانات والصفوف. هذا يؤثر مباشرةً على شكل الرمز الشريطي ونسبة أبعاده.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**لماذا تقوم بتكوين الأعمدة والصفوف:**  
- **قابلية القراءة:** عدد أقل من الأعمدة ينتج رمزًا شريطيًا أطول، قد يكون أسهل لبعض الماسحات.  
- **قيود المساحة:** عدد أكبر من الأعمدة يخلق رمزًا شريطيًا أعرض ولكن أقصر، مما يناسب الملصقات العريضة.

يمكنك تجربة قيم من 1 إلى 30 عمودًا ومن 3 إلى 90 صفًا. تتحقق المكتبة من صحة التركيبة وتطرح استثناءً إذا لم يستطع التخطيط استيعاب البيانات.

## الخطوة 4: (اختياري) ضبط مستوى تصحيح الأخطاء

يدعم PDF417 مستويات تصحيح الأخطاء من 0 إلى 8. مستوى أعلى يزيد من المتانة على حساب حجم الرمز الشريطي.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## الخطوة 5: تصدير الرمز الشريطي كصورة PNG

بعد ضبط التخطيط، قم بتصوير الرمز الشريطي إلى ملف PNG. يحافظ PNG على جودة غير مضغوطة، مما يجعله مثاليًا للمعالجة اللاحقة أو الطباعة.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**لماذا التصدير كـ PNG:** يدعم PNG الشفافية ولا يضيف عيوب ضغط، مما يضمن بقاء الرمز شريطيًا واضحًا للماسحات ذات الدقة العالية.

### النتيجة المتوقعة

تشغيل البرنامج ينشئ الملف `CustomLayout.png` في الموقع المحدد. فتح الملف يظهر رمز شريطي PDF417 نظيف بأربعة أعمدة وتسعة صفوف، جاهزًا للمسح.

![إنشاء مثال رمز شريطي PDF417](https://example.com/images/pdf417-sample.png "إنشاء مثال رمز شريطي PDF417")

*الصورة أعلاه (نص بديل: *إنشاء مثال رمز شريطي PDF417*) توضح النتيجة النهائية بصيغة PNG.*

## ملف المصدر الكامل

فيما يلي تطبيق كونسول كامل ومستقل يمكنك نسخه ولصقه في مشروع جديد. يتضمن معالجة الأخطاء وتعليقات تشرح كل خطوة من خطوات التكوين.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**نقاط رئيسية في المثال الكامل**

- كتلة `try/catch` تُبلغ عن أخطاء التكوين (مثل عدد أعمدة غير صالح).  
- تظهر جميع الكلمات المفتاحية الأربعة الأساسية بشكل طبيعي: *إنشاء رمز شريطي PDF417*، *أعمدة مخصصة*، *تصدير PNG*، و*توليد رمز شريطي بـ C#*.  
- الشيفرة جاهزة للتنفيذ بعد إضافة حزمة NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## الاختلافات الشائعة والحالات الطرفية

| الحالة                                 | التعديل الموصى به |
|----------------------------------------|-------------------|
| **حمولة بيانات كبيرة** ( > 1 KB )      | احذف تحديد `Columns`/`Rows` ودع Aspose يحسب التخطيط المثالي تلقائيًا. |
| **الحاجة إلى خلفية شفافة**             | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [إنشاء رمز شريطي PDF417 بتخطيط مخصص في C# باستخدام Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [كيفية إنشاء رمز شريطي PDF417 وتصديره كـ PNG في C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [إنشاء رمز شريطي PDF417 في C# باستخدام Aspose.BarCode – دليل خطوة بخطوة](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)