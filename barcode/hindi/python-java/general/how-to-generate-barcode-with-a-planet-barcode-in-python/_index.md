---
category: general
date: 2026-12-22
description: Python में Planet symbology का उपयोग करके बारकोड कैसे बनाएं, सीखें। यह
  चरण‑दर‑चरण गाइड यह भी दिखाता है कि खाली बार के साथ प्लैनेट बारकोड कैसे बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: hi
lastmod: 2026-12-22
og_description: Python में Planet सिंबोलॉजी का उपयोग करके बारकोड कैसे बनाएं। कस्टम
  आयाम और खाली बार के साथ प्लैनेट बारकोड बनाने के लिए इस गाइड का पालन करें।
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Python में Planet बारकोड के साथ बारकोड कैसे बनाएं
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Python में Planet बारकोड के साथ बारकोड कैसे जनरेट करें
url: /hi/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python में Planet बारकोड के साथ बारकोड कैसे जेनरेट करें

यदि आपको Python में **बारकोड कैसे जेनरेट करें** पता करना है, तो यह गाइड आपको पूरी प्रक्रिया से गुज़राता है। हम आपको यह भी दिखाएंगे कि **Planet बारकोड** को कस्टमाइज़ेबल डाइमेंशन और खाली बार्स के साथ कैसे बनाएं, और फिर परिणाम को PNG इमेज के रूप में सहेजें।

बारकोड को प्रोग्रामेटिकली जेनरेट करने से ग्राफिक एडिटर का मैन्युअल कदम हट जाता है और यह सुनिश्चित करता है कि हर स्कैन सुसंगत हो। इस ट्यूटोरियल के अंत तक आप सक्षम होंगे:

* आवश्यक लाइब्रेरी इंस्टॉल करें।
* अपने डेटा के साथ Planet बारकोड जेनरेटर को इनिशियलाइज़ करें।
* अधिक सूक्ष्म विवरण के लिए X‑डाइमेंशन को समायोजित करें।
* खाली (अनफ़िल्ड) बार्स के साथ बारकोड रेंडर करें।
* इमेज को डिस्क पर सहेजें और आउटपुट को वेरिफाई करें।

यह उदाहरण **Aspose.BarCode for Python via .NET** लाइब्रेरी का उपयोग करता है, जो 150 से अधिक बारकोड सिम्बोलॉजीज़ को सपोर्ट करती है, जिसमें दुर्लभ रूप से उपयोग किया जाने वाला Planet फ़ॉर्मेट भी शामिल है।

## आवश्यकताएँ

| Requirement | Reason |
|-------------|--------|
| Python 3.9 या नया | लाइब्रेरी .NET 6+ को टार्गेट करती है, जो `pythonnet` के माध्यम से Python में एक्सपोज़ होती है। |
| `pip` (Python पैकेज मैनेजर) | Aspose.BarCode पैकेज इंस्टॉल करने के लिए। |
| आउटपुट इमेज के लिए लिखने योग्य डायरेक्टरी | स्क्रिप्ट इस स्थान पर PNG फ़ाइल सहेजती है। |

### Aspose.BarCode पैकेज इंस्टॉल करें

```bash
pip install aspose-barcode
```

यदि आपको .NET रनटाइम के गायब होने के बारे में `ImportError` मिलता है, तो Microsoft की साइट से नवीनतम .NET 6 SDK इंस्टॉल करें और सुनिश्चित करें कि `dotnet` आपके PATH में है।

## बारकोड कैसे जेनरेट करें – पूर्ण Python उदाहरण

निम्नलिखित स्क्रिप्ट एक स्व-निहित, चलाने योग्य उदाहरण है जो **Planet बारकोड बनाता है**, खाली बार्स को कॉन्फ़िगर करता है, और इमेज को `PlanetEmptyBars.png` के रूप में लिखता है।

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**हर चरण का महत्व क्यों है**

1. **जेनरेटर बनाना** – `BarcodeGenerator` क्लास किसी भी बारकोड प्रकार के लिए एंट्री पॉइंट है। `EncodeTypes.PLANET` पास करके आप लाइब्रेरी को Planet सिम्बोलॉजी उपयोग करने के लिए बताते हैं, जो कुछ देशों की डाक सेवाओं के लिए आदर्श है।
2. **X‑डाइमेंशन सेट करना** – `x_dimension.pixels` प्रॉपर्टी एक सिंगल मॉड्यूल की चौड़ाई नियंत्रित करती है। `4` का मान उच्च‑रिज़ॉल्यूशन बारकोड देता है जो स्कैन योग्य रहता है और अधिक विज़ुअल डिटेल प्रदान करता है।
3. **खाली बार रेंडरिंग** – `filled_bars` को `False` सेट करने से रेंडरर केवल बार्स की outlines ड्रॉ करता है। यह तब उपयोगी होता है जब आपको ब्रांडिंग या डिज़ाइन प्रतिबंधों के लिए “होलो” लुक चाहिए।
4. **PNG के रूप में सहेजना** – `BarCodeImageFormat.PNG` एक लॉसलेस इमेज बनाता है, जो विश्वसनीय स्कैनिंग के लिए आवश्यक तेज़ किनारों को संरक्षित रखता है।

### अपेक्षित आउटपुट

स्क्रिप्ट चलाने से नीचे दिखाए गए समान फ़ाइल बनती है (इमेज केवल उदाहरण के लिए प्लेसहोल्डर है)।

![Python कोड द्वारा जेनरेट किया गया Planet बारकोड PNG के रूप में सहेजा गया](/images/planet-empty-bars.png){: .align-center alt="Python कोड द्वारा जेनरेट किया गया Planet बारकोड PNG के रूप में सहेजा गया"}

`output/PlanetEmptyBars.png` को किसी भी इमेज व्यूअर में खोलें; आपको अनफ़िल्ड बार्स का आयताकार पैटर्न दिखना चाहिए जो न्यूमेरिक स्ट्रिंग `123456` को दर्शाता है। Planet को सपोर्ट करने वाले बारकोड रीडर से इमेज स्कैन करने पर मूल डेटा मिलेगा।

## कस्टम विकल्पों के साथ Planet बारकोड बनाने के चरण

यदि आपको बारकोड को और ट्यून करना है, तो Aspose.BarCode API कई अतिरिक्त पैरामीटर प्रदान करता है। नीचे कुछ सामान्य वैरिएशन हैं जो आप **Planet बारकोड** इमेज बनाते समय देख सकते हैं।

### इमेज साइज और बैकग्राउंड कलर समायोजित करना

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### फोरग्राउंड कलर बदलना

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### अन्य फ़ॉर्मेट्स में एक्सपोर्ट करना

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### नॉन‑न्यूमेरिक डेटा हैंडल करना

Planet बारकोड केवल अधिकतम छह न्यूमेरिक कैरेक्टर्स स्वीकार करता है। `"ABC123"` को एन्कोड करने का प्रयास करने पर `ArgumentException` उठता है। `generate_planet_barcode` कॉल करने से पहले अपने इनपुट को वैलिडेट करें।

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## सामान्य pitfalls और प्रो टिप्स

| Pitfall | How to avoid it |
|---------|-----------------|
| **.NET रनटाइम गायब** | नवीनतम .NET 6 SDK इंस्टॉल करें और सत्यापित करें कि `dotnet --info` बिना त्रुटि के चल रहा है। |
| **गलत डेटा लंबाई** | Planet बारकोड अधिकतम छह अंकों को स्वीकार करता है; आवश्यकतानुसार स्ट्रिंग को ट्रंकेट या पैड करें। |
| **फ़ाइल परमिशन एरर** | सुनिश्चित करें कि जिस डायरेक्टरी में आप लिख रहे हैं वह मौजूद है और आपके पास लिखने की अनुमति है। जैसा दिखाया गया है, `os.makedirs(..., exist_ok=True)` का उपयोग करें। |
| **अनपेक्षित इमेज साइज** | डिफ़ॉल्ट इमेज साइज प्रिंटिंग के लिए बहुत छोटा हो सकता है; स्पष्ट रूप से `image.width` और `image.height` सेट करें। |
| **`filled_bars` फ़्लैग में भ्रम** | `True` सॉलिड बार्स रेंडर करता है; `False` outlines रेंडर करता है। आपको जो विज़ुअल स्टाइल चाहिए, उसके लिए फ़्लैग को दोबारा जांचें। |

**प्रो टिप:** बैच में कई बारकोड जेनरेट करते समय, एक ही `BarcodeGenerator` इंस्टेंस को पुन: उपयोग करें और केवल `code_text` प्रॉपर्टी को अपडेट करें। इससे ऑब्जेक्ट‑क्रिएशन ओवरहेड कम होता है और प्रोसेसिंग तेज़ होती है।

## बारकोड काम कर रहा है यह वेरिफ़ाई करें

PNG सहेजने के बाद, आप कोई भी फ्री बारकोड स्कैनर ऐप (जैसे, ZXing Companion) का उपयोग करके डेटा की पुष्टि कर सकते हैं:

1. अपने मोबाइल डिवाइस पर स्कैनर ऐप खोलें।
2. कैमरा को अपने मॉनिटर पर दिख रहे `PlanetEmptyBars.png` की ओर इशारा करें।
3. ऐप को `123456` (या आपने जो भी डेटा एन्कोड किया है) दिखाना चाहिए।

यदि स्कैनर त्रुटि रिपोर्ट करता है, तो जांचें कि:

* इमेज कॉम्प्रेस्ड नहीं है (लॉसलेस क्वालिटी के लिए PNG उपयोग करें)।
* X‑डाइमेंशन बहुत कम सेट नहीं है (2 पिक्सेल से कम मान पढ़ने योग्य नहीं हो सकते)।
* बारकोड डेटा Planet के केवल न्यूमेरिक नियम का पालन करता है।

## निष्कर्ष

इस ट्यूटोरियल में आपने Python में **बारकोड कैसे जेनरेट करें** सीखा और विशेष रूप से **Planet बारकोड** को खाली बार्स, कस्टम मॉड्यूल साइज, और PNG आउटपुट के साथ कैसे बनाएं। पूर्ण, चलाने योग्य उदाहरण प्रत्येक आवश्यक चरण को दर्शाता है—Aspose.BarCode पैकेज इंस्टॉल करने से लेकर अंतिम इमेज की वेरिफ़िकेशन तक।

अब आप इस बुनियाद को विस्तारित कर सकते हैं:

* `EncodeTypes.PLANET` को बदलकर अन्य सिम्बोलॉजीज़ (QR, Code128, DataMatrix) जेनरेट करें।
* बारकोड जेनरेशन को वेब सर्विस या बैच‑प्रोसेसिंग पाइपलाइन में इंटीग्रेट करें।
* अपने ब्रांडिंग गाइडलाइन के अनुसार रंग, साइज, और इमेज फ़ॉर्मेट को कस्टमाइज़ करें।

कोडिंग का आनंद लें, और आपकी स्कैनिंग हमेशा परफेक्ट रहे!

## अगला आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन निकट-संबंधित विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण-दर-चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन एप्रोचेज़ को एक्सप्लोर करने में मदद करेंगे।

- [Python के साथ Planet बारकोड PNG कैसे बनाएं](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Python में Planet फ़ॉर्मेट का उपयोग करके टेक्स्ट के साथ बारकोड कैसे बनाएं](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [भरे और खाली बार्स के साथ Planet बारकोड कैसे बनाएं](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}