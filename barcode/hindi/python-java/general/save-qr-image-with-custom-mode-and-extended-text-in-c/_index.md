---
category: general
date: 2026-11-30
description: C# में QR मोड सेट करके, बारकोड को कस्टमाइज़ करके, और UTF‑8 टेक्स्ट के
  साथ एक विस्तारित QR कोड बनाकर QR इमेज सहेजें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: hi
lastmod: 2026-11-30
og_description: C# में QR मोड सेट करके, बारकोड को कस्टमाइज़ करके, और UTF‑8 टेक्स्ट
  जोड़कर विस्तारित QR कोड बनाते हुए QR इमेज सहेजें।
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: C# में कस्टम मोड के साथ QR छवि सहेजें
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
title: C# में कस्टम मोड और विस्तारित टेक्स्ट के साथ QR इमेज सहेजें
url: /hi/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# कस्टम मोड और विस्तारित टेक्स्ट के साथ C# में QR इमेज सहेजें

यदि आपको **QR इमेज सहेजनी** है और साथ ही एन्कोडिंग मोड को नियंत्रित करना है, तो यह गाइड आपको बिल्कुल वही दिखाएगा जो करने की आवश्यकता है। आप सीखेंगे कि QR मोड कैसे सेट करें, बारकोड की उपस्थिति को कैसे अनुकूलित करें, और एक विस्तारित QR कोड कैसे बनाएं जो कई कैरेक्टर सेट्स को मिलाता है—जिसमें UTF‑8 टेक्स्ट भी शामिल है।

विभिन्न एन्कोडिंग वाले QR कोड बनाना उपयोगी होता है जब आप एक ही प्रतीक में बहुभाषी डेटा एम्बेड करना चाहते हैं। नीचे दिया गया उदाहरण Aspose.BarCode for .NET लाइब्रेरी का उपयोग करता है, लेकिन अवधारणाएँ किसी भी QR‑जनरेशन API पर लागू होती हैं जो विस्तारित कोडटेक्स्ट को सपोर्ट करती है।

## QR इमेज सहेजें – चरण‑दर‑चरण गाइड

निम्नलिखित सेक्शन आपको प्रत्येक आवश्यक कार्रवाई के माध्यम से ले जाएंगे। हर कोड स्निपेट पूर्ण है और चलाने के लिए तैयार है।

### आवश्यकताएँ

- .NET 6.0 या बाद का (सैंपल .NET 6 को टार्गेट करता है)
- Aspose.BarCode for .NET NuGet पैकेज (`Install-Package Aspose.BarCode`)
- आपका पसंदीदा IDE या एडिटर (Visual Studio, VS Code, Rider, आदि)

### पूरा स्रोत कोड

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

**प्रोग्राम क्या करता है**

1. **विस्तारित QR कोड टेक्स्ट के लिए बिल्डर बनाएं** – `QrExtCodetextBuilder` आपको कई ECI (Extended Channel Interpretations) सेगमेंट को जोड़ने की सुविधा देता है।
2. **ECI जोड़ें** Windows‑1251, UTF‑8, और UTF‑16BE के लिए, जिससे यह दिखाया जाए कि **UTF8** टेक्स्ट को अन्य एन्कोडिंग्स के साथ कैसे जोड़ा जाता है।
3. **सादा टेक्स्ट जोड़ें** (`"!!!"`) जिसे ECI मार्कर की आवश्यकता नहीं है।
4. `BarcodeGenerator` को `EncodeTypes.QR` और संयुक्त कोडटेक्स्ट के साथ इंस्टैंशिएट करें।
5. **QR एन्कोडिंग मोड** को `ExtendedCodetext` पर सेट करें, जिससे **QR मोड कैसे सेट करें** का उत्तर मिलता है।
6. **बारकोड को अनुकूलित करें** – पिक्सेल साइज और ह्यूमन‑रीडेबल डिस्प्ले टेक्स्ट के माध्यम से **QR को कैसे कस्टमाइज़ करें** दिखाया गया है।
7. **QR इमेज को PNG फ़ाइल के रूप में सहेजें**, जिससे **QR इमेज सहेजना** का मुख्य लक्ष्य पूरा होता है।

### विस्तारित कोडटेक्स्ट के लिए QR मोड कैसे सेट करें

QR स्पेसिफिकेशन कई एन्कोडिंग मोड्स (Numeric, Alphanumeric, Byte, Kanji) को परिभाषित करता है। जब आपको कैरेक्टर सेट्स को मिलाना हो, तो आपको **ExtendedCodetext** मोड सक्षम करना चाहिए:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

इस प्रॉपर्टी को सेट करने से जेनरेटर को `QrExtCodetextBuilder` के साथ जोड़े गए ECI मार्कर्स को मान्यता देने का निर्देश मिलता है। इस मोड के बिना, लाइब्रेरी पूरी स्ट्रिंग को एक ही बाइट सीक्वेंस मान लेगी, जिससे इच्छित बहुभाषी लेआउट खो जाएगा।

### QR की उपस्थिति को कैसे कस्टमाइज़ करें

QR कोड को कस्टमाइज़ करना सिर्फ साइज बदलने से अधिक है। आप नियंत्रित कर सकते हैं:

| Property                              | प्रभाव |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | एकल QR मॉड्यूल (पिक्सेल) की चौड़ाई |
| `CodeTextParameters.TwoDDisplayText` | QR प्रतीक के नीचे दिखाया गया टेक्स्ट |
| `BarCodeColor` (optional)            | बार्स का अग्रभूमि रंग |
| `BackgroundColor` (optional)         | पृष्ठभूमि भरने का रंग |

कोड से उदाहरण:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

इन सेटिंग्स से आपको एक ऐसा QR कोड मिलता है जो स्कैन करने योग्य है और आपके UI के साथ सौंदर्यात्मक रूप से मेल खाता है।

### कई एन्कोडिंग्स के साथ विस्तारित QR कोड बनाएं

`QrExtCodetextBuilder` लो‑लेवल ECI सिंटैक्स को एब्स्ट्रैक्ट करता है। `AddECICodetext` की प्रत्येक कॉल एक सेगमेंट बनाती है:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – Cyrillic लिपियों के लिए उपयोगी।
- **UTF‑8** – अधिकांश आधुनिक भाषाओं को कवर करता है, इसलिए आप अक्सर **how to add UTF8** पूछते हैं।
- **UTF‑16BE** – कुछ पूर्वी एशियाई अक्षरों के लिए आवश्यक।

जब `GetExtendedCodetext()` को कॉल किया जाता है, तो बिल्डर एक ही स्ट्रिंग लौटाता है जिसमें उपयुक्त ECI मार्कर्स होते हैं। QR जेनरेटर तब प्रत्येक सेगमेंट को ठीक उसी तरह एम्बेड करता है जैसा आपने परिभाषित किया है।

### QR कोड में UTF‑8 टेक्स्ट कैसे जोड़ें

UTF‑8 जोड़ना एक ही लाइन में किया जाता है:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

क्योंकि QR जेनरेटर पहले से ही **ExtendedCodetext** मोड में है, UTF‑8 सेगमेंट सही ECI पहचानकर्ता (26) के साथ एन्कोड होता है। इससे वह स्कैनर जो ECIs को समझते हैं, टेक्स्ट को सही ढंग से डिकोड कर पाएंगे।

### इमेज सहेजी गई है, यह कैसे जांचें

प्रोग्राम चलाने के बाद आपको `QrEncodeModeExtendedCodetext.png` नाम की फ़ाइल कार्य निर्देशिका में दिखनी चाहिए। फ़ाइल खोलने पर एक QR प्रतीक दिखाई देगा जिसमें तीन अलग-अलग टेक्स्ट ब्लॉक्स एन्कोडेड हैं। आधुनिक QR रीडर से कोड स्कैन करने पर प्रदर्शित होगा:

```
Aspose
常に先
を行く!!!
```

यदि फ़ाइल नहीं मिल रही है, तो सुनिश्चित करें कि एप्लिकेशन को लक्ष्य फ़ोल्डर में लिखने की अनुमति है।

## सामान्य गलतियाँ और प्रो टिप्स

- **`QrEncodeMode` सेट करना न भूलें** – इसके बिना ECI मार्कर्स अनदेखे रहेंगे और QR एक साधारण बाइट स्ट्रीम बन जाएगा।
- **पिक्सेल साइज महत्वपूर्ण है** – 2 px से कम मान कम‑रिज़ॉल्यूशन डिस्प्ले पर प्रतीक को अपठनीय बना सकता है।
- **UTF‑8 बनाम UTF‑16** – जब तक आपके पास विशेष UTF‑16 की आवश्यकता न हो, UTF‑8 चुनें, क्योंकि UTF‑8 छोटा QR प्रतीक उत्पन्न करता है।
- **टेस्टिंग** – हमेशा उत्पन्न QR कोड को कम से कम दो अलग-अलग स्कैनर ऐप्स (जैसे Android Camera, ZXing) से टेस्ट करें ताकि सभी ECI सेगमेंट सही ढंग से व्याख्यायित हों।

## निष्कर्ष

अब आप जानते हैं कि **QR इमेज सहेजनी** है जबकि QR मोड को नियंत्रित करना, दृश्य गुणों को कस्टमाइज़ करना, और एक **विस्तारित QR कोड** बनाना जो कई कैरेक्टर एन्कोडिंग्स को मिलाता है—जिसमें **how to add UTF8** टेक्स्ट भी शामिल है। पूरा उदाहरण विस्तारित कोडटेक्स्ट बनाने से लेकर अंतिम PNG फ़ाइल को सहेजने तक हर कदम दर्शाता है।

अब आप आगे खोज सकते हैं:

- एरर‑करेक्शन लेवल जोड़ना (`generator.Parameters.Barcode.QR.ErrorLevel`)
- QR प्रतीक के अंदर लोगो या इमेज एम्बेड करना
- समान विस्तारित‑टेक्स्ट तकनीकों के साथ अन्य 2‑D बारकोड (DataMatrix, Aztec) जनरेट करना

विभिन्न ECIs, मॉड्यूल साइज, और रंगों के साथ प्रयोग करें ताकि आपका एप्लिकेशन ब्रांडिंग से मेल खाए। कोडिंग का आनंद लें!

## अगला क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोच को एक्सप्लोर कर सकें।

- [बारकोड को इमेज के रूप में सहेजें – पूर्ण C# गाइड](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [बारकोड इमेज बनाएं और C# में PNG फॉर्मेट में सहेजें Aspose.BarCode के साथ](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Python में Aspose.Barcode के साथ QR कोड इमेज जनरेट करें – पूर्ण गाइड](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}