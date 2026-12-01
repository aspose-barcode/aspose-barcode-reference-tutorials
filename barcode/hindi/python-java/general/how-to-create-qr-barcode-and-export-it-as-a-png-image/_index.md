---
category: general
date: 2026-11-30
description: C# में QR बारकोड बनाएं और इसे PNG इमेज के रूप में सहेजें। जानें कैसे
  QR जेनरेट करें, माइक्रो QR जेनरेट करें, और Aspose.BarCode के साथ QR इमेज बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: hi
lastmod: 2026-11-30
og_description: C# में QR बारकोड बनाएं और इसे PNG इमेज के रूप में सहेजें। QR जनरेट
  करना, माइक्रो QR जनरेट करना, और QR इमेज बनाना सीखने के लिए इस चरण‑दर‑चरण गाइड का
  पालन करें।
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: QR बारकोड कैसे बनाएं और इसे PNG इमेज के रूप में निर्यात करें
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
title: QR बारकोड कैसे बनाएं और इसे PNG छवि के रूप में निर्यात करें
url: /hi/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR बारकोड कैसे बनाएं और इसे PNG इमेज के रूप में निर्यात करें

यदि आपको .NET एप्लिकेशन में **QR बारकोड** बनाना है, तो यह गाइड आपको बिल्कुल **QR कोड** कैसे जेनरेट करें, **Micro QR** संस्करण कैसे कॉन्फ़िगर करें, और **QR इमेज** फ़ाइलें कैसे बनाएं जो रिपोर्ट, मोबाइल ऐप या प्रिंटेड सामग्री में उपयोग की जा सकती हैं, दिखाता है। यह समाधान नवीनतम Aspose.BarCode for .NET (v23.9) के साथ काम करता है और केवल कुछ ही पंक्तियों के C# कोड की आवश्यकता होती है।

आप इस ट्यूटोरियल को एक तैयार‑से‑उपयोग PNG फ़ाइल के साथ समाप्त करेंगे जिसमें Micro QR (M4) द्वारा “ASPOSE” टेक्स्ट एन्कोड किया गया है। यही तरीका किसी भी स्ट्रिंग, किसी भी QR संस्करण, और किसी भी समर्थित इमेज फ़ॉर्मेट के लिए काम करता है।

## आवश्यकताएँ

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK या बाद का | C# प्रोजेक्ट्स के लिए रनटाइम प्रदान करता है। |
| Visual Studio 2022 (या कोई भी IDE जो .NET को सपोर्ट करता है) | प्रोजेक्ट निर्माण और डिबगिंग को आसान बनाता है। |
| Aspose.BarCode for .NET NuGet package | `BarcodeGenerator` क्लास प्रदान करता है जो उदाहरण में उपयोग हुई है। |
| Write permission to the target folder | `qrGenerator.Save(...)` के सफल होने के लिए आवश्यक है। |

आप निम्नलिखित CLI कमांड के साथ NuGet पैकेज जोड़ सकते हैं:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** यदि आप CI/CD पाइपलाइन में काम कर रहे हैं, तो अनपेक्षित ब्रेकिंग बदलावों से बचने के लिए पैकेज संस्करण को पिन करें।

## चरण 1: QR बारकोड जेनरेटर को इनिशियलाइज़ करें

पहली लाइन एक `BarcodeGenerator` इंस्टेंस बनाती है जो जानता है कि उसे QR कोड (`EncodeTypes.QR`) उत्पन्न करना है और एन्कोडेड पेलोड स्ट्रिंग `"ASPOSE"` है।

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**यह क्यों महत्वपूर्ण है:**  
`EncodeTypes.QR` लाइब्रेरी को QR सिम्बोलॉजी उपयोग करने के लिए बताता है। यदि आप इस आर्ग्यूमेंट को छोड़ देते हैं, तो जेनरेटर डिफ़ॉल्ट (Code128) पर वापस आ जाएगा, और परिणामी इमेज QR कोड के रूप में स्कैन योग्य नहीं होगी।

## चरण 2: मॉड्यूल आकार (पिक्सेल डाइमेंशन) निर्धारित करें

एक QR कोड वर्गाकार मॉड्यूलों से बना होता है। `XDimension` प्रॉपर्टी नियंत्रित करती है कि प्रत्येक मॉड्यूल कितने पिक्सेल लेता है। इसे `4` सेट करने पर 4 × 4 पिक्सेल मॉड्यूल मिलता है, जो स्क्रीन पर पढ़ने की सुविधा और फ़ाइल आकार के बीच संतुलन बनाता है।

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**यह क्यों महत्वपूर्ण है:**  
यदि मॉड्यूल आकार बहुत छोटा हो (जैसे, 1 पिक्सेल), तो कोड कम‑रिज़ॉल्यूशन डिस्प्ले पर पढ़ने योग्य नहीं रह सकता। इसके विपरीत, बहुत बड़ा मॉड्यूल (जैसे, 10 पिक्सेल) इमेज आकार को बढ़ा देता है बिना किसी व्यावहारिक लाभ के।

## चरण 3: आवश्यक Micro QR संस्करण चुनें

Micro QR कोड चार संस्करणों (M1‑M4) में आते हैं। संस्करण M4 अधिकतम 35 संख्यात्मक या 21 अल्फ़ान्यूमेरिक कैरेक्टर्स स्टोर कर सकता है, जिससे यह छोटे पहचानकर्ताओं के लिए आदर्श है। निम्नलिखित लाइन जेनरेटर को **Micro QR संस्करण M4** उपयोग करने के लिए मजबूर करती है।

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**यह क्यों महत्वपूर्ण है:**  
यदि आप स्पष्ट रूप से संस्करण सेट नहीं करते हैं, तो लाइब्रेरी डेटा के अनुसार सबसे छोटा संस्करण चुन लेती है। निर्धारक लेआउट के लिए—विशेषकर जब आपको अन्य ग्राफ़िक्स के साथ संरेखण के लिए ज्ञात मॉड्यूल काउंट चाहिए—`VersionM4` निर्दिष्ट करने से हर बार समान आयाम सुनिश्चित होते हैं।

## चरण 4: बारकोड को PNG इमेज के रूप में सहेजें

अंतिम चरण जेनरेट किए गए QR कोड को डिस्क पर लिखता है। PNG लॉस‑लेस है, जो विश्वसनीय स्कैनिंग के लिए आवश्यक साफ़ किनारों को बनाए रखता है।

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important:** `YOUR_DIRECTORY` को उस मशीन पर मौजूद एक पूर्ण या सापेक्ष पाथ से बदलें जहाँ कोड चल रहा है। यदि फ़ोल्डर मौजूद नहीं है तो `Save` मेथड `DirectoryNotFoundException` फेंकेगा।

### अपेक्षित आउटपुट

प्रोग्राम चलने के बाद, आप लक्ष्य फ़ोल्डर में **QRVersionM4.png** नाम की फ़ाइल पाएँगे। इसे किसी भी इमेज व्यूअर में खोलने पर एक साफ़ Micro QR (M4) दिखेगा जिसमें शब्द “ASPOSE” एन्कोड है। स्मार्टफ़ोन QR रीडर से इमेज स्कैन करने पर वही टेक्स्ट प्राप्त होगा।

![Aspose.BarCode द्वारा जेनरेट किया गया QR कोड जिसमें टेक्स्ट “ASPOSE” दिख रहा है। इमेज PNG फ़ाइल के रूप में सहेजी गई है.](/images/qr-version-m4.png){: .center width="250"}

*इमेज alt टेक्स्ट (SEO और एक्सेसिबिलिटी के लिए):* **Aspose.BarCode द्वारा जेनरेट किया गया QR बारकोड जो दिखाता है कि QR बारकोड कैसे बनाएं और इसे PNG इमेज के रूप में सहेजें**।

## पूर्ण, चलाने योग्य उदाहरण

नीचे एक स्व-निहित कंसोल एप्लिकेशन है जो चारों चरणों को एक साथ जोड़ता है। कोड को नई `Program.cs` फ़ाइल में कॉपी करें, NuGet पैकेज रिस्टोर करें, और इसे चलाएँ।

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

**पूर्ण उदाहरण की व्याख्या**

* `using` स्टेटमेंट्स Aspose.BarCode नेमस्पेस को इम्पोर्ट करते हैं।
* सभी कॉन्फ़िगरेशन `Parameters` प्रॉपर्टी के माध्यम से किया जाता है, जो बारकोड‑विशिष्ट सेटिंग्स को समूहित करती है।
* `Save` मेथड दो आर्ग्यूमेंट लेता है: फ़ाइल नाम (पाथ सहित) और वांछित इमेज फ़ॉर्मेट (`BarCodeImageFormat.Png`)।

प्रोग्राम चलाने पर यह प्रिंट करता है:

```
QR barcode saved to QRVersionM4.png
```

और निष्पादन योग्य फ़ाइल के समान फ़ोल्डर में इमेज फ़ाइल बनाता है।

## सामान्य विविधताओं को संभालना

| Situation | What to change | Reason |
|-----------|----------------|--------|
| **विभिन्न पेलोड** | `"ASPOSE"` को किसी भी UTF‑8 स्ट्रिंग (जैसे, `"https://example.com"`) से बदलें। | QR कोड URLs, संपर्क जानकारी, या किसी भी छोटे टेक्स्ट को एन्कोड कर सकते हैं। |
| **बड़ा QR संस्करण** | `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` सेट करें (या कोई भी नॉन‑Micro संस्करण)। | जब डेटा Micro QR की क्षमता से अधिक हो तो आवश्यक। |
| **उच्च रिज़ॉल्यूशन** | `XDimension.Pixels` को `6` या `8` तक बढ़ाएँ। | बड़ी सतहों पर प्रिंट करने के लिए उपयोगी जहाँ प्रत्येक मॉड्यूल स्पष्ट दिखना चाहिए। |
| **विभिन्न इमेज फ़ॉर्मेट** | `BarCodeImageFormat.Jpeg` या `BarCodeImageFormat.Bmp` उपयोग करें। | JPEG वेब उपयोग के लिए फ़ाइल आकार घटाता है, BMP लेगेसी सिस्टम्स में आवश्यक हो सकता है। |
| **पारदर्शी बैकग्राउंड** | `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;` सेट करें। | QR कोड को रंगीन UI एलिमेंट्स के ऊपर बिना सफ़ेद बॉक्स के रखने की अनुमति देता है। |

### किनारे‑के‑सकेस विचार

* **डायरेक्टरी अनुमतियाँ:** यदि एप्लिकेशन प्रतिबंधित सर्विस अकाउंट के तहत चल रहा है, तो लक्ष्य फ़ोल्डर को लिखने की अनुमति दें।
* **Unicode कैरेक्टर्स:** Aspose.BarCode UTF‑8 को सपोर्ट करता है, लेकिन कुछ पुराने स्कैनर कुछ स्क्रिप्ट्स को संभाल नहीं सकते। इच्छित स्कैनर हार्डवेयर के साथ परीक्षण करें।
* **वर्ज़न‑ऑटो चयन:** जब आप `QrVersion` सेटिंग को छोड़ देते हैं, तो लाइब्रेरी सबसे छोटा उपयुक्त संस्करण चुनती है। यह डायनामिक डेटा के लिए सुविधाजनक है लेकिन अंतिम इमेज आकार को अप्रत्याशित बनाता है।

## प्रोडक्शन कोड के लिए सर्वोत्तम प्रैक्टिसेज

1. जनरेटर को असाइन करने से पहले इनपुट लंबाई को वैलिडेट करें। यदि स्ट्रिंग चुने गए संस्करण की क्षमता से अधिक है, तो लाइब्रेरी एक्सेप्शन फेंकेगी।
2. जनरेशन को `try/catch` ब्लॉक में रैप करें ताकि अर्थपूर्ण त्रुटियां (जैसे, मेमोरी समाप्त, अमान्य पाथ) दिख सकें।
3. यदि आपको समान सेटिंग्स के साथ कई QR कोड बनाने हैं तो जनरेटर को कैश करें; केवल पेलोड स्ट्रिंग बदलनी होगी।
4. काम समाप्त होने पर जनरेटर को डिस्पोज़ करें (यह `IDisposable` को इम्प्लीमेंट करता है) ताकि नेटिव रिसोर्सेज़ मुक्त हो सकें:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## निष्कर्ष

अब आप जानते हैं कि **QR बारकोड** कैसे बनाएं, उसका आकार कैसे नियंत्रित करें, **Micro QR** संस्करण कैसे चुनें, और C# में **QR इमेज** फ़ाइलें कैसे बनाएं। चार चरणों—इनिशियलाइज़ेशन, मॉड्यूल साइजिंग, संस्करण चयन, और सहेजना—का पालन करके आप QR कोड को कहीं भी एम्बेड कर सकते हैं जहाँ आपके एप्लिकेशन को जरूरत हो, चाहे ईमेल अटैचमेंट हो या ऑन‑स्क्रीन ओवरले।

अगला, संबंधित विषयों का अन्वेषण करें जैसे कि विभिन्न एरर‑करेक्शन लेवल वाले **QR कोड** कैसे जेनरेट करें, QR सिंबल में लोगो एम्बेड करना, या CSV सूची से बैच‑वाइज़ QR इमेज जेनरेट करना। इनमें से प्रत्येक यहाँ कवर किए गए मूल सिद्धांतों पर आधारित है और समान Aspose.BarCode API के साथ लागू किया जा सकता है।

बड़े मॉड्यूल, वैकल्पिक फ़ॉर्मेट, या डायनामिक डेटा स्रोतों के साथ प्रयोग करने में संकोच न करें। यदि आपके पास प्रश्न हों, तो Aspose.BarCode दस्तावेज़ीकरण और कम्युनिटी फ़ोरम विस्तृत उदाहरण और ट्रबलशूटिंग टिप्स प्रदान करते हैं। कोडिंग का आनंद लें!

## अब आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोचेज़ को एक्सप्लोर करने में मदद करती हैं।

- [Aspose.Barcode के साथ बारकोड इमेज कैसे बनाएं – चरण‑दर‑चरण गाइड](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [C# में Aspose.BarCode के साथ बारकोड इमेज बनाएं और PNG फ़ॉर्मेट में सहेजें](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [C# में माइक्रो PDF417 बारकोड कैसे बनाएं और PNG जेनरेट करें](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}