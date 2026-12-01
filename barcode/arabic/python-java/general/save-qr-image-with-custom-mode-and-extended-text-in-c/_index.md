---
category: general
date: 2026-11-30
description: حفظ صورة QR في C# عن طريق ضبط وضع QR، تخصيص الباركود، وإنشاء رمز QR موسع
  بنص UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: ar
lastmod: 2026-11-30
og_description: احفظ صورة QR في C# عن طريق ضبط وضع QR، تخصيص الباركود، وإضافة نص UTF‑8
  لإنشاء رمز QR موسع.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: حفظ صورة QR باستخدام وضع مخصص في C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: حفظ صورة QR مع وضع مخصص ونص موسّع في C#
url: /ar/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# حفظ صورة QR مع وضع مخصص ونص ممتد في C#

إذا كنت بحاجة إلى **حفظ صورة QR** مع التحكم في وضع الترميز، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك. ستتعلم كيفية ضبط وضع QR، تخصيص مظهر الباركود، وإنشاء رمز QR ممتد يخلط عدة مجموعات أحرف—بما في ذلك نص UTF‑8.

إنشاء رمز QR يحتوي على ترميزات مختلفة مفيد عندما تريد تضمين بيانات متعددة اللغات في رمز واحد. يستخدم المثال أدناه مكتبة Aspose.BarCode for .NET، لكن المفاهيم تنطبق على أي واجهة برمجة تطبيقات لإنشاء QR تدعم النص الممتد.

## حفظ صورة QR – دليل خطوة بخطوة

الأقسام التالية تقودك خلال كل إجراء مطلوب. كل مقتطف شفرة كامل وجاهز للتنفيذ.

### المتطلبات المسبقة

- .NET 6.0 أو أحدث (العينة تستهدف .NET 6)
- حزمة NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- بيئة تطوير متكاملة أو محرر حسب اختيارك (Visual Studio، VS Code، Rider، إلخ)

### الكود المصدر الكامل

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**ما يفعله البرنامج**

1. **إنشاء مُنشئ لنص QR الممتد** – يسمح لك `QrExtCodetextBuilder` بدمج عدة مقاطع ECI (Extended Channel Interpretations).
2. **إضافة ECIs** لـ Windows‑1251، UTF‑8، و UTF‑16BE، موضحًا بالضبط **كيفية إضافة UTF8** نصًا إلى جانب الترميزات الأخرى.
3. **إلحاق نص عادي** (`"!!!"`) لا يحتاج إلى علامة ECI.
4. **إنشاء كائن `BarcodeGenerator`** باستخدام `EncodeTypes.QR` والنص المدمج.
5. **ضبط وضع ترميز QR** إلى `ExtendedCodetext`، إجابة على **كيفية ضبط وضع QR**.
6. **تخصيص الباركود** – حجم البكسل والنص القابل للقراءة البشرية يوضحان **كيفية تخصيص QR**.
7. **حفظ صورة QR** كملف PNG، محققًا الهدف الأساسي وهو **حفظ صورة QR**.

### كيفية ضبط وضع QR للنص الممتد

تحدد مواصفات QR عدة أوضاع ترميز (Numeric، Alphanumeric، Byte، Kanji). عندما تحتاج إلى دمج مجموعات أحرف، يجب تمكين وضع **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

ضبط هذه الخاصية يخبر المُولد باحترام علامات ECI التي أضفتها باستخدام `QrExtCodetextBuilder`. بدون هذا الوضع، ستعامل المكتبة السلسلة بأكملها كسلسلة بايت واحدة، مما يفقد التخطيط المتعدد اللغات المقصود.

### كيفية تخصيص مظهر QR

تخصيص رمز QR أكثر من مجرد تغيير حجمه. يمكنك التحكم في:

| الخاصية                              | التأثير |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | عرض وحدة QR واحدة (بكسل) |
| `CodeTextParameters.TwoDDisplayText` | النص المعروض أسفل رمز QR |
| `BarCodeColor` (optional)            | لون المقدمة للخطوط |
| `BackgroundColor` (optional)         | لون تعبئة الخلفية |

مثال من الكود:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

هذه الإعدادات تمنحك رمز QR قابل للمسح ومتناسق جماليًا مع واجهة المستخدم الخاصة بك.

### إنشاء رمز QR ممتد مع ترميزات متعددة

`QrExtCodetextBuilder` يج abstracts الصيغة منخفضة المستوى لـ ECI. كل استدعاء لـ `AddECICodetext` ينشئ مقطعًا:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – مفيد للخطوط السيريالية.
- **UTF‑8** – يغطي معظم اللغات الحديثة، وهذا هو السبب في أنك غالبًا ما تسأل **كيفية إضافة UTF8**.
- **UTF‑16BE** – مطلوب لبعض الأحرف الآسيوية الشرقية.

عند استدعاء `GetExtendedCodetext()`، يُعيد المُنشئ سلسلة واحدة تحتوي على علامات ECI المناسبة. ثم يدمج مُولد QR كل مقطع بالضبط كما حددته.

### كيفية إضافة نص UTF‑8 إلى رمز QR

إضافة UTF‑8 سطر واحد فقط:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

نظرًا لأن مُولد QR بالفعل في وضع **ExtendedCodetext**، يتم ترميز مقطع UTF‑8 باستخدام معرف ECI الصحيح (26). هذا يضمن أن القارئات التي تدعم ECIs ستفك تشفير النص بشكل صحيح.

### التحقق من حفظ الصورة

بعد تشغيل البرنامج، يجب أن ترى ملفًا باسم `QrEncodeModeExtendedCodetext.png` في دليل التنفيذ. فتح الملف يُظهر رمز QR مع ثلاث كتل نصية متميزة مشفرة داخله. مسح الرمز باستخدام قارئ QR حديث يعرض:

```
Aspose
常に先
を行く!!!
```

إذا كان الملف مفقودًا، تحقق مرة أخرى من أن التطبيق يمتلك صلاحية الكتابة إلى المجلد المستهدف.

## الأخطاء الشائعة والنصائح الاحترافية

- **لا تنس ضبط `QrEncodeMode`** – بدون ذلك، تُهمل علامات ECI ويصبح QR تدفق بايت عادي.
- **حجم البكسل مهم** – قيمة أقل من 2 px قد تجعل الرمز غير قابل للقراءة على شاشات منخفضة الدقة.
- **UTF‑8 مقابل UTF‑16** – اختر UTF‑8 ما لم يكن لديك متطلب محدد لـ UTF‑16، لأن UTF‑8 ينتج رمز QR أصغر.
- **الاختبار** – اختبر دائمًا رمز QR المُولد باستخدام تطبيقين قارئ مختلفين على الأقل (مثل Android Camera، ZXing) للتأكد من تفسير جميع مقاطع ECI بشكل صحيح.

## الخلاصة

أنت الآن تعرف كيف **تحفظ صورة QR** مع التحكم في وضع QR، تخصيص الخصائص البصرية، وإنشاء **رمز QR ممتد** يخلط عدة ترميزات أحرف—بما في ذلك **كيفية إضافة UTF8** نصًا. المثال الكامل يوضح كل خطوة من بناء النص الممتد إلى حفظ ملف PNG النهائي.

من هنا يمكنك استكشاف:

- إضافة مستويات تصحيح الأخطاء (`generator.Parameters.Barcode.QR.ErrorLevel`)
- إدراج شعارات أو صور داخل رمز QR
- إنشاء باركودات 2‑D أخرى (DataMatrix، Aztec) باستخدام تقنيات نص ممتد مماثلة

لا تتردد في تجربة ECIs مختلفة، أحجام الوحدات، والألوان لتتناسب مع هوية تطبيقك. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية حفظ الباركود كصورة – دليل C# كامل](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [إنشاء صورة باركود وحفظها بصيغة PNG في C# باستخدام Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [كيفية إنشاء صورة رمز QR في Python باستخدام Aspose.Barcode – دليل كامل](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}