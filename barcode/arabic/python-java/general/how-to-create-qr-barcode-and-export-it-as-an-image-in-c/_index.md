---
category: general
date: 2026-11-30
description: تعلم كيفية إنشاء باركود QR، توليد صورة رمز QR، وتمكين ترميز ECI في C#.
  دليل خطوة بخطوة مع الشيفرة المصدرية الكاملة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: ar
lastmod: 2026-11-30
og_description: إنشاء رمز QR في C# مع هذا الدرس الكامل. تعلم كيفية توليد صورة رمز
  QR، وتمكين ترميز ECI، وتصدير النتيجة.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: إنشاء رمز QR في C# – دليل كامل لإنشاء وتصدير الصور
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: كيفية إنشاء رمز QR وتصديره كصورة في C#
url: /ar/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء رمز QR باركود وتصديره كصورة في C#

إذا كنت بحاجة إلى **create QR barcode** لحملة تسويقية، أو نظام جرد، أو تدفق مصادقة، فإن هذا الدليل يوضح لك بالضبط كيفية القيام بذلك. سنستعرض عملية إنشاء صورة رمز QR، وتمكين ECI لأحرف UTF‑8، وتصدير النتيجة إلى ملف PNG—كل ذلك باستخدام فئة **BarcodeGenerator** من مكتبة Aspose.BarCode.

ستنتهي من الدرس ببرنامج C# جاهز للتنفيذ ينتج صورة QR واضحة يمكنك تضمينها في صفحة ويب، أو طباعتها على ملصق، أو إرسالها عبر البريد الإلكتروني. تغطي الخطوات أيضًا **how to enable ECI**، وهو مطلب شائع عندما يحتوي محتوى QR على نص غير ASCII.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من أن لديك:

* .NET 6.0 أو أحدث (الكود يعمل أيضًا مع .NET Framework 4.7+)
* Visual Studio 2022 أو أي بيئة تطوير C#
* حزمة NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

لا تحتاج إلى أي إعداد إضافي؛ المكتبة تتعامل مع تشفير QR مباشرةً.

## الخطوة 1: إنشاء مولد QR barcode – جوهر **create qr barcode**

العملية الأولى هي إنشاء كائن `BarcodeGenerator` بنوع `EncodeTypes.QR` والنص الذي تريد ترميزه.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*لماذا هذه الخطوة؟*  
`BarcodeGenerator` هو نقطة الدخول لجميع مهام إنشاء الباركود. بتمرير `EncodeTypes.QR`، تخبر المكتبة بإنشاء مصفوفة QR، وتُزود الوسيط الثاني بالحمولة. هذا هو الجزء الأساسي من **create QR barcode**.

## الخطوة 2: ضبط حجم الوحدة – يحسن قابلية القراءة عندما **generate QR code image**

يتكون رمز QR من مربعات صغيرة تُسمى وحدات. تعديل أبعاد البكسل (`XDimension.Pixels`) يتحكم في حجم كل وحدة في الصورة النهائية.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

قيمة `4` بكسل لكل وحدة تنتج صورة بحجم 200 × 200 بكسل لحمولة نصية قصيرة نموذجية، مما يوازن بين حجم الملف وموثوقية المسح. يمكنك زيادة القيمة للطباعة الكبيرة أو تقليلها للعرض المدمج على الشاشة.

## الخطوة 3: تمكين ترميز ECI – الجواب على **how to enable eci**

ECI (Extended Channel Interpretation) يخبر قارئ QR أن البيانات تستخدم مجموعة أحرف محددة، مثل UTF‑8. هذا أمر حاسم عندما تحتوي الحمولة على أحرف مُشَددَة، أو رموز تعبيرية، أو أي رموز غير ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*لماذا تمكين ECI؟*  
بدون ECI، يفترض قارئ QR أن الترميز هو ISO‑8859‑1، مما قد يفسد النص متعدد اللغات. ضبط `QrEncodeMode` إلى `ECIEncoding` واختيار `UTF8` يضمن أن البايتات المشفرة تطابق السلسلة الأصلية.

## الخطوة 4: حفظ صورة QR code – القطعة النهائية إلى **how to export qr**

بعد تكوين المولد، ما عليك سوى استدعاء `Save`. الطريقة تقبل مسار ملف وتعداد تنسيق الصورة.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

تنسيق PNG يحافظ على الحواف الحادة، وهو ما يفضله الماسحات. سيظهر الملف `QrEncodeModeECIEncoding.png` في مجلد إخراج المشروع (عادةً `bin\Debug\net6.0`).

## مثال كامل – من **create qr barcode** إلى صورة جاهزة للاستخدام

بجمع جميع الأجزاء معًا، إليك البرنامج الكامل المستقل:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### النتيجة المتوقعة

تشغيل البرنامج ينشئ `UnicodeQr.png`. فتح الملف يظهر مصفوفة QR قياسية، وعند مسحها باستخدام هاتف ذكي، يتم فك الترميز إلى:

```
Пример текста с Unicode 🚀
```

لأننا **enabled ECI**، يعرض القارئ الأحرف السيرية ورمز الصاروخ بشكل صحيح.

## كيفية إنشاء صورة QR code بصيغ مختلفة

إذا كنت تحتاج إلى JPEG أو BMP أو SVG بدلاً من PNG، ما عليك سوى تغيير معامل `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

جميع الصيغ تحافظ على نفس إعدادات الترميز، لذا يبقى **how to generate QR** ثابتًا عبر أنواع الصور.

## كيفية تصدير QR لتطبيقات الويب

غالبًا ما تُعيد واجهات برمجة التطبيقات (Web APIs) صورة QR كمصفوفة بايت. يمكنك تعديل الكود السابق كما يلي:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

هذا المقتطف يجيب على **how to export QR** من نقطة نهاية خادم دون الحاجة إلى التعامل مع نظام الملفات.

## المشكلات الشائعة وأفضل الممارسات

| المشكلة | سبب حدوثها | الحل |
|-------|----------------|-----|
| المقروئات تُعيد نصًا مشوّشًا | لم يتم تمكين ECI عندما يحتوي الحمولة على Unicode | عيّن `QrEncodeMode = ECIEncoding` و `QrECIEncoding = UTF8` |
| الصورة تظهر ضبابية بعد التكبير | قيمة `XDimension.Pixels` منخفضة | زيادة أبعاد البكسل (مثلاً `6` أو `8`) قبل الحفظ |
| مسار الملف يثير استثناء `UnauthorizedAccessException` | محاولة الكتابة خارج دليل التطبيق القابل للكتابة | استخدم مسارًا نسبيًا أو مجلد `%TEMP%` |
| حجم ملف PNG كبير | حجم وحدة كبير + لا ضغط | استخدم `BarCodeImageFormat.Jpeg` للضغط الفاقد، أو قلل `XDimension` |

### نصيحة احترافية

عند **create QR barcode** للطباعة على وسائط مادية، أنشئ تنسيقًا متجهيًا (`Svg`) ودع الطابعة تتولى عملية التحويل إلى نقطية. الصور المتجهة تتوسع دون فقدان الحدة، مما يضمن بقاء QR قابلًا للمسح بأي حجم.

## الخطوات التالية

* **Generate QR code image** مع ألوان مخصصة (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* أضف شعارًا في مركز QR باستخدام `generator.Parameters.Barcode.QR.QrLogo`.
* استكشف أنواع باركود أخرى (DataMatrix, PDF417) باستخدام نفس فئة `BarcodeGenerator`.

بإتقان **create QR barcode**، **generate QR code image**، **how to enable ECI**، و**how to export QR**، يمكنك دمج رموز QR قوية ومتعددة اللغات في أي تطبيق .NET.

---


## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [كيفية إنشاء صورة رمز QR في بايثون باستخدام Aspose.Barcode – دليل كامل](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [كيفية إنشاء رمز QR في جافا باستخدام مكتبة Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [كيفية إنشاء صورة باركود PDF417 في C# – دليل كامل](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}