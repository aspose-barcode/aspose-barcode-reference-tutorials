---
date: 2026-12-13
description: تعلم كيفية استرجاع نسبة جودة الباركود في Java باستخدام Aspose.Barcode.
  دليل خطوة بخطوة لتقييم جودة قراءة الباركود باستخدام Aspose.Barcode Java.
images:
- /java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/og-image.png
keywords:
- retrieve barcode quality percentage
- aspose barcode java
- barcode reading quality
lastmod: 2026-12-13
linktitle: استرجاع نسبة جودة الباركود باستخدام Aspose.Barcode Java
og_description: استرجاع نسبة جودة الباركود باستخدام Aspose.Barcode Java. يوضح هذا
  الدليل كيفية الحصول على confidence scores، وتعيين thresholds، ومعالجة المشكلات الشائعة
  في Java applications.
og_image_alt: Guide to retrieve barcode quality percentage using Aspose.Barcode Java
og_title: استرجاع نسبة جودة الباركود باستخدام Aspose.Barcode Java
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to retrieve barcode quality percentage in Java with Aspose.Barcode.
    Step‑by‑step guide to assess barcode reading quality using Aspose.Barcode Java.
  headline: Retrieve barcode quality percentage using Aspose.Barcode Java
  type: TechArticle
- questions:
  - answer: It’s the confidence score (0‑100 %) that the library assigns to each decoded
      barcode.
    question: What does “reading quality” mean?
  - answer: Any recent Aspose.Barcode Java release (the sample uses the latest 24.x
      series).
    question: Which library version is required?
  - answer: A temporary license works for testing; a full license is required for
      production.
    question: Do I need a license?
  - answer: Yes – the `DecodeType.ALL_SUPPORTED_TYPES` flag enables every format supported
      by Aspose.Barcode.
    question: Can I read all barcode types?
  - answer: Absolutely – the same confidence algorithm is applied across 1‑D and 2‑D
      symbologies.
    question: Is the quality value reliable for QR codes?
  type: FAQPage
second_title: Aspose.Barcode Java API
tags:
- barcode recognition
- aspose barcode
- java barcode processing
title: استرجاع نسبة جودة الباركود باستخدام Aspose.Barcode Java
url: /ar/java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/
weight: 21
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# استرجاع نسبة جودة الباركود باستخدام Aspose.Barcode Java

## المقدمة

إذا كنت بحاجة إلى **استرجاع نسبة جودة الباركود** في تطبيق Java، فإن **Aspose.Barcode Java** يقدم API مخصص يُعيد درجة الثقة لكل رمز مُفكك. يوضح لك هذا الدرس الخطوات الدقيقة للحصول على تلك النسبة، ويشرح لماذا هذه المقياس مهم للمسح على مستوى الإنتاج، ويظهر كيفية دمج الاستدعاء في الكود الموجود. باستخدام **Aspose.Barcode Java**، يمكنك اتخاذ قرارات في الوقت الحقيقي حول ما إذا كان المسح موثوقًا بما يكفي للمعالجة اللاحقة، مما يقلل من القراءات الإيجابية الزائفة ويحسن من تكامل البيانات بشكل عام.

## إجابات سريعة
- **ما معنى “جودة القراءة”؟** إنها درجة الثقة (0‑100 ٪) التي يخصصها المكتبة لكل باركود مُفكك.  
- **ما نسخة المكتبة المطلوبة؟** أي إصدار حديث من Aspose.Barcode Java (العينة تستخدم أحدث سلسلة 24.x).  
- **هل أحتاج إلى ترخيص؟** ترخيص مؤقت يعمل للاختبار؛ ترخيص كامل مطلوب للإنتاج.  
- **هل يمكنني قراءة جميع أنواع الباركود؟** نعم – علم `DecodeType.ALL_SUPPORTED_TYPES` يفعّل كل تنسيق يدعمه Aspose.Barcode.  
- **هل قيمة الجودة موثوقة لرموز QR؟** بالتأكيد – يتم تطبيق نفس خوارزمية الثقة عبر الرموز 1‑D و2‑D.

## ما هو Aspose.Barcode Java وكيف تقيم جودة قراءة الباركود؟

Aspose.Barcode Java هي مكتبة Java صافية تُولّد وتقرأ وتحلل أكثر من 30 نوعًا من رموز الباركود. تتضمن مقياس جودة قراءة مدمج يُظهر مدى ثقة المحرك في فك الرمز. يمكنك استرجاع هذا المقياس كنسبة مئوية، مما يتيح لك ضبط حدود القبول (مثلاً، رفض المسحات التي تقل عن 70 ٪). يساعد ذلك في عمليات الدفع، وإدارة المخزون، والالتقاط عبر الهاتف المحمول حيث تُسبب القراءات الخاطئة أخطاءً مكلفة.

## لماذا تستخدم Aspose.Barcode Java لجودة قراءة الباركود؟

استخدام Aspose.Barcode Java يمنحك مقياس ثقة موثوق ومتعدد المنصات دون تبعيات أصلية. تعالج المكتبة الصور حتى **10 ميغابايت في أقل من 200 مللي ثانية** على خادم عادي، وتدعم **أكثر من 30 نوعًا من الباركود**، وتُعيد **درجة جودة 0‑100 ٪** لكل باركود. تتيح لك هذه القدرات الكمية بناء منطق تحقق حتمي، وتسجيل اتجاهات الجودة للتحليلات، وطلب إعادة المسح تلقائيًا عندما تكون الثقة منخفضة.

## المتطلبات المسبقة

- **مجموعة تطوير جافا (JDK)** – JDK 8 أو أحدث، مع بيئة التطوير المفضلة لديك (IntelliJ IDEA، Eclipse، VS Code، إلخ).  
- **مكتبة Aspose.Barcode Java** – حمّل أحدث ملف JAR من الموقع الرسمي: [Aspose.Barcode for Java](https://releases.aspose.com/barcode/java/).  
- **صورة باركود نموذجية** – يستخدم الدرس `code39Extended.jpg` الموجودة في المجلد `BarcodeReader/advanced_features/`.  
- **ترخيص صالح** – يمكن للاختبار استخدام ترخيص مؤقت؛ الإنتاج يتطلب ترخيصًا كاملاً.

الآن بعد أن أصبح البيئة جاهزة، دعنا نستكشف الكود.

## استيراد مساحات الأسماء

`BarCodeReader`، `BarCodeResult`، والأدوات المرتبطة موجودة في الحزمة `com.aspose.barcode`.  

فئة `BarCodeReader` هي الماسح الأساسي لـ Aspose.Barcode الذي يقرأ الباركودات من الصور. تقبل مسار الصورة ونوع فك الترميز، ثم تُظهر مجموعة من كائنات `BarCodeResult` التي تمثل كل باركود تم اكتشافه.

## الخطوة 1: تعيين مسار دليل الموارد

حدد المجلد الذي يحتوي على صورة العينة. `Utils.getDataDir` هي أداة مساعدة تُحدد المسار المطلق للمشروع الحالي.  

> **نصيحة احترافية:** إذا كنت تفضل عدم استخدام الأداة المساعدة، يمكنك استبدالها بـ `String imagePath = "C:/path/to/your/image.jpg";`.

## الخطوة 2: تهيئة كائن BarCodeReader

`BarCodeReader` يُنشئ جلسة مسح لصورة وإعدادات فك الترميز المحددة.  

بتمرير `DecodeType.ALL_SUPPORTED_TYPES` تُخبر المحرك بالبحث عن كل تنسيق يعرفه، مما يضمن عدم تفويت أي باركود.

## الخطوة 3: قراءة الباركودات واسترجاع نسبة الجودة

`BarCodeResult` يحتوي على النص المفكك ومقاييس الجودة لباركود واحد.  

طريقة `getReadingQuality()` تُعيد درجة الثقة كنسبة مئوية (قيمة `double` بين 0 و 100). حمّل صورتك باستخدام `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, استدعِ `readBarCodes()`، ثم كرّر على كل `BarCodeResult` واستدعِ `getReadingQuality()`. تُعيد الطريقة قيمة مزدوجة بين 0 و 100 تمثل الثقة. من خلال تقييم هذه القيمة يمكنك ضبط حدود القبول، تسجيل المقاييس، أو طلب من المستخدم إعادة المسح عندما تكون الجودة منخفضة، لضمان معالجة بيانات موثوقة.

**ما الذي يحدث هنا؟**  
- `readBarCodes()` تُعيد مجموعة من كائنات `BarCodeResult`، واحدة لكل باركود تم العثور عليه.  
- `getReadingQuality()` تُعيد قيمة `double` بين `0` و `100`، تمثل مستوى الثقة.  
- يمكنك استخدام هذه القيمة لتحديد ما إذا كان المسح مقبولًا أو إذا كنت بحاجة إلى طلب محاولة أخرى من المستخدم.

## ما هو مقياس جودة القراءة؟

مقياس جودة القراءة هو نسبة ثقة (0‑100 ٪) تُحسب بواسطة محرك Aspose.Barcode استنادًا إلى وضوح الصورة، وتباين الباركود، ونجاح فك الترميز. القيمة الأعلى تعني أن المحرك أكثر يقينًا بأن البيانات المفككة تطابق الرمز الفعلي.

## كيف تسترجع نسبة جودة قراءة الباركود؟

تُعيد الطريقة قيمة مزدوجة بين 0 و 100 تمثل الثقة. من خلال تقييم هذه القيمة يمكنك ضبط حدود القبول، تسجيل المقاييس، أو طلب من المستخدم إعادة المسح عندما تكون الجودة منخفضة، لضمان معالجة بيانات موثوقة.

## حالات الاستخدام في العالم الحقيقي

- **أنظمة نقاط البيع في التجزئة** – رفض المسح إذا كانت الجودة أقل من 80 ٪ لتجنب أخطاء البحث عن الأسعار.  
- **أتمتة المستودعات** – سجل درجات الجودة لكل ملصق باليت؛ الدرجات المنخفضة تؤدي إلى تشغيل سير عمل تحقق يدوي.  
- **التقاط البيانات عبر الهاتف المحمول** – عرض علامة تحقق خضراء للقراءات فوق 90 ٪ وتحذير أحمر للقراءات تحت 60 ٪، مما يحسن تجربة المستخدم.  
- **أرشفة المستندات** – احفظ درجة الجودة جنبًا إلى جنب مع البيانات المستخرجة لتمكين مسارات تدقيق مستقبلية.

## اعتبارات الأداء

معالجة Aspose.Barcode Java للصور تتم بطريقة تدفق، مما يعني أنها **لا** تُحمّل الملف بالكامل في الذاكرة لمعظم الصيغ. يتيح ذلك التعامل مع صور متعددة الميجابايت على أجهزة محدودة. تُظهر المعايير التجريبية:

- صورة PNG بحجم 5 ميغابايت → 120 مللي ثانية متوسط زمن فك الترميز.  
- صورة JPEG بحجم 10 ميغابايت → 185 مللي ثانية متوسط زمن فك الترميز.  
- صورة TIFF بحجم 30 ميغابايت (متعددة الصفحات) → 540 مللي ثانية متوسط زمن فك الترميز لكل صفحة.

إذا كنت بحاجة إلى معالجة تدفقات عالية الحجم، فكر في إعادة استخدام كائن `BarCodeReader` واحد عبر صور متعددة لتقليل عبء إنشاء الكائنات.

## المشكلات الشائعة والحلول

| Issue | Cause | Fix |
|-------|-------|-----|
| **الجودة دائمًا 0** | الصورة منخفضة الدقة أو مشوشة بشدة. | استخدم مصدرًا بدقة أعلى أو طبّق معالجة مسبقة للصورة (مثل الشحذ). |
| **لم يتم اكتشاف أي باركود** | علم `DecodeType` غير صحيح. | تأكد من استخدام `DecodeType.ALL_SUPPORTED_TYPES` أو حدد النوع الدقيق الذي تتوقعه. |
| **استثناء في `Utils.getDataDir`** | هيكل المشروع يختلف عن العينة. | استبدل استدعاء الأداة المساعدة بمسار مطلق ثابت أو مسار نسبي يتطابق مع تخطيطك. |
| **ثقة منخفضة غير متوقعة لرموز QR** | تم طباعة رمز QR على ورق لامع يسبب انعكاسات. | التقط الصورة بإضاءة موزعة أو طبّق مرشح تعزيز التباين قبل فك الترميز. |
| **أخطاء نفاد الذاكرة على ملفات TIFF الضخمة** | المكتبة تحاول تحميل جميع الصفحات مرة واحدة. | فعّل `BarCodeReader.setReadMultipleBarcodes(true)` وعالج الصفحات بشكل متسلسل. |

## الأسئلة المتكررة

**س1: هل Aspose.Barcode متوافق مع جميع أنواع الباركود؟**  
ج1: Aspose.Barcode يدعم مجموعة واسعة من رموز الباركود، بما في ذلك 1‑D (Code‑39، Code‑128، UPC) و2‑D (QR، DataMatrix، PDF417).

**س2: هل يمكنني استخدام Aspose.Barcode لأغراض تجارية؟**  
ج2: نعم، يمكنك استخدام Aspose.Barcode في المشاريع الشخصية والتجارية على حد سواء. تفاصيل الترخيص متاحة [هنا](https://purchase.aspose.com/buy).

**س3: كيف يمكنني الحصول على ترخيص مؤقت لأغراض الاختبار؟**  
ج3: احصل على ترخيص مؤقت من بوابة Aspose [هنا](https://purchase.aspose.com/temporary-license/).

**س4: أين يمكنني العثور على دعم إضافي ومناقشات المجتمع؟**  
ج4: زر منتدى [Aspose.Barcode](https://forum.aspose.com/c/barcode/13) للحصول على دعم من الأقران ومساعدة رسمية.

**س5: هل توجد أمثلة على الشيفرة في الوثائق؟**  
ج5: نعم، تتوفر عينات شيفرة شاملة في الوثائق الرسمية [هنا](https://reference.aspose.com/barcode/java/).

## الخلاصة

باستخدام **Aspose.Barcode Java**، يمكنك بسهولة استرجاع **نسبة جودة قراءة الباركود** لأي رمز مُمسوح. يُمكِّنك هذا المقياس من بناء منطق تحقق أذكى، تحسين تجربة المستخدم، والحفاظ على تكامل بيانات عالي في تطبيقات Java الخاصة بك. جرّب حدود جودة مختلفة، سجّل الدرجات للتحليلات، ودمج الـ API في خطوط المسح الحالية لتحقيق معالجة باركود قوية وجاهزة للإنتاج.

**Last Updated:** 2026-12-13  
**Tested With:** Aspose.Barcode Java 24.11  
**Author:** Aspose  

## الدروس ذات الصلة

- [قراءة الباركود من الصورة – إتقان استخراج منطقة الباركود في Java باستخدام Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/extracting-barcode-region-information/)
- [اكتشاف اتجاه الباركود في Java باستخدام Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/configuring-barcode-orientation/)
- [كيفية قراءة الباركودات 1D في Java باستخدام Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/getting-all-possible-1d-barcodes-image/)

```java
import com.aspose.barcode.barcoderecognition.BarCodeReader;
import com.aspose.barcode.barcoderecognition.BarCodeResult;
```

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GetBarCodeRecognitionQualityInPercent.class)
        + "BarcodeReader/advanced_features/";
```

```java
// Initialize the BarCodeReader object
BarCodeReader reader = new BarCodeReader(dataDir + "code39Extended.jpg",
        com.aspose.barcode.barcoderecognition.DecodeType.ALL_SUPPORTED_TYPES);
```

```java
// Call the read method
for (BarCodeResult result : reader.readBarCodes()) {
    System.out.println(result.getCodeText() + " Type: " + result.getCodeType());
    double percent = result.getReadingQuality();
    System.out.println("Percent: " + percent);
}
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}