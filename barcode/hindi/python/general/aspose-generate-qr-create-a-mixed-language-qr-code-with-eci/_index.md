---
category: general
date: 2026-12-03
description: Aspose Python में ECI समर्थन के साथ QR कोड जेनरेट करता है – सीखें कि
  कैसे ECI जोड़ें और मिश्रित भाषा वाले टेक्स्ट वाली स्ट्रिंग से QR बारकोड बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: hi
lastmod: 2026-12-03
og_description: Aspose Python में ECI के साथ QR कोड बनाता है। यह गाइड दिखाता है कि
  कैसे ECI जोड़ें, स्ट्रिंग से QR बारकोड बनाएं, और मिश्रित भाषा डेटा को संभालें।
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose QR जनरेट करें – Python में ECI के साथ मिश्रित‑भाषा QR
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose जनरेट QR: Python में ECI के साथ मिश्रित‑भाषा QR कोड बनाएं'
url: /hi/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: ECI के साथ Python में मिश्रित‑भाषा QR कोड बनाएं

यदि आपको **aspose generate qr** छवियों की आवश्यकता है जो एक से अधिक भाषा शामिल करती हैं, तो यह गाइड आपको दिखाएगा कि इसे Python की कुछ ही पंक्तियों में कैसे किया जाए। आप सीखेंगे कि ECI (Extended Channel Identifier) सेगमेंट कैसे जोड़ें, साधारण और एन्कोडेड टेक्स्ट को कैसे मिलाएँ, और अंत में स्ट्रिंग से QR बारकोड कैसे उत्पन्न करें जो अंग्रेज़ी और रूसी दोनों अक्षर दिखाए।

मिश्रित भाषा डेटा के साथ QR कोड बनाना अंतरराष्ट्रीय शिपिंग लेबल, बहुभाषी मार्केटिंग सामग्री, या किसी भी एप्लिकेशन के लिए सामान्य आवश्यकता है जिसे एक ही प्रतीक में Unicode टेक्स्ट एम्बेड करना हो। इस ट्यूटोरियल के अंत तक आपके पास एक पूरी तरह कार्यशील स्क्रिप्ट होगी जो ECI समर्थन के साथ QR कोड बनाती है, और आप समझेंगे कि प्रत्येक चरण क्यों महत्वपूर्ण है।

## आवश्यकताएँ

- Python 3.8 या उससे नया स्थापित हो।
- एक सक्रिय **Aspose.BarCode for Python via .NET** लाइसेंस (शिक्षा के लिए मुफ्त इवैल्यूएशन काम करता है)।
- `pip install aspose.barcode` को अपने वर्चुअल एनवायरनमेंट में चलाया गया हो।
- QR कोड मानकों की बुनियादी जानकारी (वैकल्पिक लेकिन उपयोगी)।

> **प्रो टिप:** अपने Aspose संस्करण को अद्यतित रखें; नवीनतम रिलीज़ (दिसंबर 2026 तक) में ECI हैंडलिंग के लिए बग फिक्स शामिल हैं।

## चरण 1: आवश्यक Aspose नेमस्पेस आयात करें

जब आप **aspose generate qr** करते हैं, तो सबसे पहला काम बारकोड जनरेशन क्लासेज़ को आयात करना होता है। केवल आवश्यक चीज़ें आयात करने से स्क्रिप्ट हल्की रहती है।

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` वह `BarcodeGenerator` क्लास प्रदान करता है जो वास्तव में प्रतीक को रेंडर करता है।
- `ExtCodetextBuilder` आपको **qr code with eci** सेगमेंट बनाने देता है, जो मिश्रित भाषा डेटा के लिए आवश्यक है।

## चरण 2: विस्तारित कोडटेक्स्ट बनाएं

एक **qr barcode from string** साधारण टेक्स्ट, ECI‑एन्कोडेड टेक्स्ट, या दोनों का संयोजन रख सकता है। `ExtCodetextBuilder` QR स्पेसिफिकेशन द्वारा आवश्यक लो‑लेवल सिंटैक्स को एब्स्ट्रैक्ट करता है।

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### क्यों उपयोग करें `add_eci_codetext`?

**how to add eci** चरण बहुत महत्वपूर्ण है क्योंकि QR कोड डिफ़ॉल्ट रूप से ISO‑8859‑1 एन्कोडिंग का उपयोग करते हैं। ECI 26 निर्दिष्ट करके आप डिकोडर को बताते हैं कि अगले बाइट्स UTF‑8 हैं, जिससे “Привет” जैसे अक्षर सही ढंग से व्याख्यायित होते हैं। इस चरण को छोड़ने पर अधिकांश स्कैनरों पर गड़बड़ आउटपुट मिलेगा।

## चरण 3: संयुक्त विस्तारित कोडटेक्स्ट प्राप्त करें

जब बिल्डर के पास साधारण और ECI दोनों सेगमेंट होते हैं, तो आप एक ही स्ट्रिंग निकालते हैं जिसे जेनरेटर उपयोग कर सके।

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

प्रिंट किया गया मान इस प्रकार दिखेगा:

```
Extended codetext: HELLO[ECI26] – Привет
```

कोष्ठक वाला भाग ECI सेगमेंट का आंतरिक प्रतिनिधित्व है; आपको इसे मैन्युअल रूप से फिर कभी बदलने की आवश्यकता नहीं है।

## चरण 4: Aspose का उपयोग करके QR बारकोड उत्पन्न करें

अब जब आपके पास **qr barcode from string** है, इसे `BarcodeGenerator` को पास करें। आप एन्कोड प्रकार (`QR`) भी निर्दिष्ट करते हैं और वैकल्पिक रूप से इमेज डाइमेंशन या एरर करेक्शन लेवल सेट कर सकते हैं।

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### कोड क्या करता है

- `EncodeTypes.QR` Aspose को QR सिम्बोलॉजी उपयोग करने के लिए बताता है।
- `error_correction = H` रिडंडेंसी को अधिकतम करता है, जो तब उपयोगी होता है जब QR में बहुभाषी डेटा हो।
- `save` मेथड एक PNG फ़ाइल लिखता है जिसे आप किसी भी इमेज व्यूअर में खोल सकते हैं।

## चरण 5: परिणाम सत्यापित करें

`qr_extended.png` को स्मार्टफ़ोन स्कैनर या किसी ऑनलाइन QR डिकोडर (जैसे ZXing का ऑनलाइन डेमो) से खोलें जो ECI को सपोर्ट करता हो। आपको यह दिखना चाहिए:

```
HELLO – Привет
```

अंग्रेज़ी शब्द **HELLO** और रूसी अभिवादन **Привет** दोनों सही ढंग से प्रदर्शित होते हैं, जिससे पुष्टि होती है कि **qr code with eci** सफलतापूर्वक जेनरेट हुआ है।

## सामान्य समस्याएँ और उन्हें कैसे टालें

| समस्या | कारण | समाधान |
|-------|-------|-----|
| गड़बड़ रूसी टेक्स्ट | गायब या गलत ECI मान | UTF‑8 के लिए `add_eci_codetext(26, ...)` उपयोग करें |
| स्कैनर को कोड पढ़ नहीं रहा | कम एरर करेक्शन लेवल | `error_correction` को `Q` या `H` सेट करें |
| फ़ाइल सेव नहीं हुई | डायरेक्टरी मौजूद नहीं है | सेव करने से पहले लक्ष्य फ़ोल्डर बनाएं (`os.makedirs("output", exist_ok=True)`) |
| Aspose आयात त्रुटि | पैकेज संस्करण गलत | `pip install --upgrade aspose.barcode` से अपग्रेड करें |

## उदाहरण का विस्तार

आप `add_eci_codetext` को बार‑बार कॉल करके अधिक भाषा सेगमेंट जोड़ सकते हैं:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

प्रत्येक कॉल एक नया ECI सेगमेंट जोड़ता है, जिससे आप एक वास्तविक **mixed language qr** बना सकते हैं जिसमें अंग्रेज़ी, रूसी, जापानी और चीनी सभी एक ही प्रतीक में हों।

## त्वरित कॉपी‑पेस्ट के लिए पूर्ण स्क्रिप्ट

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

स्क्रिप्ट को `python generate_qr.py` के साथ चलाएँ। आउटपुट इमेज `output` फ़ोल्डर में स्थित होगी।

## निष्कर्ष

अब आप जानते हैं कि **aspose generate qr** कोड कैसे बनाते हैं जो साधारण और ECI‑एन्कोडेड सेगमेंट को मिलाते हैं, जिससे एक **qr barcode from string** बनता है जिसमें मिश्रित भाषा सामग्री होती है। `ExtCodetextBuilder` और `add_eci_codetext` मेथड का उपयोग करके आप किसी भी Unicode टेक्स्ट के लिए विश्वसनीय **qr code with eci** बना सकते हैं।

अगला, Aspose की अन्य सुविधाओं जैसे कस्टम रंग, लोगो एम्बेडिंग, या CSV डेटा से QR कोड का बैच जनरेशन एक्सप्लोर करें। ये विषय यहाँ कवर किए गए कॉन्सेप्ट को स्वाभाविक रूप से विस्तारित करते हैं और आपको प्रोडक्शन एनवायरनमेंट के लिए मजबूत, बहुभाषी बारकोड समाधान बनाने में मदद करेंगे।

---

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स निकट-संबंधित विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोचेज़ का अन्वेषण करने में मदद करेंगे।

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}