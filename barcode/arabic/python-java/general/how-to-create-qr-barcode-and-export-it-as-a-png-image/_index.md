---
category: general
date: 2026-11-30
description: إنشاء رمز QR في C# وحفظه كصورة PNG. تعلم كيفية توليد QR، وتوليد Micro
  QR، وإنشاء صورة QR باستخدام Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: ar
lastmod: 2026-11-30
og_description: إنشاء رمز QR في C# وحفظه كصورة PNG. اتبع هذا الدليل خطوة بخطوة لتتعلم
  كيفية توليد QR، وتوليد QR صغير، وإنشاء صورة QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: كيفية إنشاء رمز QR وتصديره كصورة PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: كيفية إنشاء رمز QR وتصديره كصورة PNG
url: /ar/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء رمز QR باركود وتصديره كصورة PNG

إذا كنت بحاجة إلى **create QR barcode** في تطبيق .NET، يوضح لك هذا الدليل بالضبط **how to generate QR** الرموز، وكيفية تكوين نسخة **Micro QR**، وكيفية **create QR image** التي يمكن استخدامها في التقارير، التطبيقات المحمولة، أو المواد المطبوعة. يعمل الحل مع أحدث نسخة من Aspose.BarCode for .NET (v23.9) ويتطلب فقط بضع أسطر من كود C#.

ستنتهي من هذا البرنامج التعليمي بملف PNG جاهز للاستخدام يحتوي على Micro QR (M4) يشفّر النص “ASPOSE”. نفس النهج يعمل مع أي سلسلة، أي نسخة QR، وأي تنسيق صورة مدعوم.

## المتطلبات المسبقة

| المتطلب | السبب |
|-------------|--------|
| .NET 6.0 SDK أو أحدث | يوفر بيئة التشغيل لمشروعات C#. |
| Visual Studio 2022 (أو أي IDE يدعم .NET) | يجعل إنشاء المشروع وتصحيح الأخطاء أسهل. |
| Aspose.BarCode for .NET حزمة NuGet | تزودك بفئة `BarcodeGenerator` المستخدمة في المثال. |
| صلاحية كتابة إلى المجلد المستهدف | مطلوبة لكي ينجح `qrGenerator.Save(...)`. |

يمكنك إضافة حزمة NuGet باستخدام أمر سطر الأوامر التالي:

```bash
dotnet add package Aspose.BarCode
```

> **نصيحة احترافية:** إذا كنت تعمل في خط أنابيب CI/CD، قم بتثبيت نسخة الحزمة لتجنب التغييرات المفاجئة التي قد تسبب كسرًا.

## الخطوة 1: تهيئة مولد QR barcode

السطر الأول ينشئ كائن `BarcodeGenerator` يعرف أنه يجب أن ينتج رمز QR (`EncodeTypes.QR`) وأن الحمولة المشفّرة هي السلسلة `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**لماذا هذا مهم:**  
`EncodeTypes.QR` يخبر المكتبة باستخدام رموز QR. إذا حذفت هذا الوسيط، سيعود المولد إلى الإعداد الافتراضي (Code128)، ولن يكون بالإمكان مسح الصورة كرمز QR.

## الخطوة 2: تحديد حجم الوحدة (بعد البكسل)

يتكوّن رمز QR من وحدات مربعة. تتحكم خاصية `XDimension` في عدد البكسلات التي تشغلها كل وحدة. ضبطها على `4` ينتج وحدة بحجم 4 × 4 بكسل، وهو ما يوازن بين قابلية القراءة على الشاشة وحجم الملف.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**لماذا هذا مهم:**  
إذا كان حجم الوحدة صغيرًا جدًا (مثلاً بكسل واحد)، قد يصبح الرمز غير قابل للقراءة على الشاشات منخفضة الدقة. وعلى العكس، إذا كانت الوحدة كبيرة جدًا (مثلاً 10 بكسلات) فإن حجم الصورة يزداد دون فائدة عملية.

## الخطوة 3: اختيار نسخة Micro QR التي تحتاجها

تأتي رموز Micro QR بأربع نسخ (M1‑M4). النسخة M4 يمكنها تخزين ما يصل إلى 35 حرفًا رقميًا أو 21 حرفًا أبجديًا، مما يجعلها مثالية للمعرفات القصيرة. السطر التالي يجبر المولد على استخدام **Micro QR version M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**لماذا هذا مهم:**  
بدون تحديد النسخة صراحةً، تختار المكتبة أصغر نسخة تناسب البيانات. لتصاميم محددة—خاصة عندما تحتاج إلى عدد وحدات معروف لتنسيقها مع رسومات أخرى—تحديد `VersionM4` يضمن نفس الأبعاد في كل مرة.

## الخطوة 4: حفظ الباركود كصورة PNG

الخطوة الأخيرة تكتب رمز QR المولّد إلى القرص. PNG هو تنسيق غير مضغوط، مما يحافظ على حواف واضحة مطلوبة للمسح الموثوق.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **مهم:** استبدل `YOUR_DIRECTORY` بمسار مطلق أو نسبي موجود على الجهاز الذي يشغّل الكود. طريقة `Save` ستطرح استثناء `DirectoryNotFoundException` إذا لم يكن المجلد موجودًا.

### النتيجة المتوقعة

بعد تشغيل البرنامج، ستجد ملفًا باسم **QRVersionM4.png** في المجلد المستهدف. فتحه في أي عارض صور يظهر Micro QR (M4) نظيف يشفّر كلمة “ASPOSE”. مسح الصورة باستخدام قارئ QR على الهاتف الذكي يُعيد نفس النص.

![رمز QR تم إنشاؤه بواسطة Aspose.BarCode يعرض النص “ASPOSE”. الصورة محفوظة كملف PNG.](/images/qr-version-m4.png){: .center width="250"}

*نص بديل للصورة (لتحسين محركات البحث وإمكانية الوصول):* **QR barcode generated with Aspose.BarCode showing how to create QR barcode and save it as a PNG image**.

## مثال كامل قابل للتنفيذ

فيما يلي تطبيق وحدة تحكم مستقل يجمع جميع الخطوات الأربع معًا. انسخ الكود إلى ملف `Program.cs` جديد، استعد حزم NuGet، ثم شغّله.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**شرح المثال الكامل**

* جمل `using` تستورد مساحة الأسماء Aspose.BarCode.
* يتم تنفيذ جميع الإعدادات عبر خاصية `Parameters` التي تجمع إعدادات الباركود المحددة.
* طريقة `Save` تستقبل وسيطين: اسم الملف (مع المسار) وتنسيق الصورة المطلوب (`BarCodeImageFormat.Png`).

تشغيل البرنامج يطبع:

```
QR barcode saved to QRVersionM4.png
```

وينشئ ملف الصورة في نفس المجلد الذي يوجد فيه الملف التنفيذي.

## التعامل مع التغييرات الشائعة

| الحالة | ما الذي يجب تغييره | السبب |
|-----------|----------------|--------|
| **Different payload** | استبدل `"ASPOSE"` بأي سلسلة UTF‑8 (مثال: `"https://example.com"`). | يمكن لرموز QR تشفير عناوين URL، معلومات الاتصال، أو أي نص قصير. |
| **Larger QR version** | اضبط `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (أو أي نسخة غير Micro). | مطلوب عندما تتجاوز البيانات سعة Micro QR. |
| **Higher resolution** | زد `XDimension.Pixels` إلى `6` أو `8`. | مفيد للطباعة على أسطح كبيرة حيث يجب أن تكون كل وحدة واضحة. |
| **Different image format** | استخدم `BarCodeImageFormat.Jpeg` أو `BarCodeImageFormat.Bmp`. | JPEG يقلل حجم الملف للاستخدام على الويب، بينما قد يكون BMP مطلوبًا في الأنظمة القديمة. |
| **Transparent background** | اضبط `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | يسمح بوضع رمز QR فوق عناصر UI ملونة دون صندوق أبيض. |

### اعتبارات الحالات الحدية

* **Directory permissions:** إذا كان التطبيق يعمل تحت حساب خدمة مقيد، تأكد من أن المجلد المستهدف يمنح صلاحية كتابة.
* **Unicode characters:** Aspose.BarCode يدعم UTF‑8، لكن بعض القارئات القديمة قد لا تتعامل مع بعض الخطوط. اختبر مع جهاز القارئ المستهدف.
* **Version‑auto selection:** عندما تحذف إعداد `QrVersion`، تختار المكتبة أصغر نسخة تناسب البيانات. هذا مريح للبيانات الديناميكية لكنه يجعل حجم الصورة النهائي غير متوقع.

## أفضل الممارسات لشفرة الإنتاج

1. **Validate input length** قبل تمريره إلى المولد. إذا تجاوز النص سعة النسخة المختارة، ستطرح المكتبة استثناء.
2. **Wrap the generation in a `try/catch` block** لتظهر أخطاء ذات معنى (مثل نفاد الذاكرة، مسار غير صالح).
3. **Cache the generator** إذا كنت بحاجة لإنشاء العديد من رموز QR بنفس الإعدادات؛ فقط سلسلة الحمولة تحتاج إلى التغيير.
4. **Dispose of the generator** عند الانتهاء (فهو يطبق `IDisposable`) لتحرير الموارد الأصلية:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## الخلاصة

أنت الآن تعرف كيف **create QR barcode**، تتحكم في حجمه، تختار نسخة **Micro QR**، وتُنشئ ملفات **create QR image** في C#. باتباع الخطوات الأربع—التهيئة، تحديد حجم الوحدة، اختيار النسخة، والحفظ—يمكنك دمج رموز QR في أي مكان يحتاجه تطبيقك، من مرفقات البريد الإلكتروني إلى الطبقات فوق الشاشة.

بعد ذلك، استكشف مواضيع ذات صلة مثل **how to generate QR** بأ مستويات تصحيح خطأ مختلفة، دمج الشعارات داخل رموز QR، أو إنشاء مجموعة من صور QR من قائمة CSV. كل من هذه يبني على الأساسيات التي غطيناها ويمكن تنفيذه باستخدام نفس API الخاص بـ Aspose.BarCode.

لا تتردد في تجربة وحدات أكبر، تنسيقات بديلة، أو مصادر بيانات ديناميكية. إذا واجهت أي أسئلة، فإن وثائق Aspose.BarCode ومنتديات المجتمع توفر أمثلة مفصلة ونصائح لحل المشكلات. Happy coding!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة كود كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك الخاصة.

- [How to create barcode image with Aspose.Barcode – step‑by‑step guide](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to create micro pdf417 barcode and generate PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}