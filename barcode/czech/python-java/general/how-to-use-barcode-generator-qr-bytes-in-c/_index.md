---
category: general
date: 2026-11-30
description: Návod na generátor QR čárových kódů s bajty ukazuje, jak kódovat surová
  bajtová data a přizpůsobit velikost QR kódu pomocí Aspose.BarCode v C#. Naučte se
  krok za krokem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: cs
lastmod: 2026-11-30
og_description: Návod na generátor QR čárových kódů vysvětluje kódování surových bajtů
  a přizpůsobení velikosti QR kódu pomocí Aspose.BarCode. Sledujte kompletní příklad
  v C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Generátor čárových kódů QR bajtů v C# – kompletní průvodce
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Jak použít QR bajty generátoru čárových kódů v C#
url: /cs/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak použít barcode generator QR bytes v C#

Pokud potřebujete pracovat s surovými bajtovými daty v QR čárovém kódu, přístup **barcode generator QR bytes** vám umožní zakódovat přesně to, co zadáte. Tento tutoriál vás provede vytvořením QR kódu z pole bajtů a **přizpůsobením velikosti QR kódu** v C#.

Naučíte se, jak připravit bajtové zatížení, nakonfigurovat generátor, upravit rozměry modulů a uložit výsledek jako obrázek. Průvodce předpokládá, že máte nainstalovanou knihovnu Aspose.BarCode pro .NET a základní znalost syntaxe C#.

## Co budete potřebovat

- .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.6+)
- Aspose.BarCode pro .NET (NuGet balíček `Aspose.BarCode`)
- Jakékoli IDE, které podporuje C# (Visual Studio, Rider, VS Code, atd.)

Mít tyto předpoklady zajišťuje, že příklad se zkompiluje bez dalších konfigurací.

## Jak použít barcode generator QR bytes v C#

Níže je kompletní, spustitelný program, který demonstruje workflow **barcode generator QR bytes** a ukazuje, jak **přizpůsobit velikost QR kódu**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Vysvětlení jednotlivých kroků

1. **Definovat surové bajty** – Pole `rawBytes` obsahuje přesné hodnoty bajtů, které chcete, aby QR kód reprezentoval. Použití režimu *bytes* zajišťuje, že žádná konverze znakové sady neovlivní data.
2. **Převést na řetězec** – Aspose.BarCode očekává vstup typu `string`. Smyčka `StringBuilder` přetypovává každý bajt na `char` a vytváří řetězec, aniž by měnila podkladové hodnoty.
3. **Instancovat `BarcodeGenerator`** – Konstruktor přijímá `EncodeTypes.QR`, aby označil QR čárový kód, a řetězec `dataToEncode`.
4. **Přizpůsobit velikost QR kódu** – `XDimension.Pixels` určuje, kolik pixelů zabírá každý QR modul. Zvýšením této hodnoty se QR kód zvětší a bude snáze čitelný na displejích s nízkým rozlišením. Výchozí hodnota je 2 pixely; nastavení na 4 pixely zdvojnásobí celkovou velikost.
5. **Nastavit režim kódování na Bytes** – `QrEncodeMode.Bytes` říká generátoru, aby vstup považoval za surové bajty místo pokusu o jeho interpretaci jako text nebo číselná data.
6. **Přidat popisek** – `TwoDDisplayText` umístí pod QR symbol čitelný popisek, což může být užitečné při ladění nebo v uživatelském rozhraní.
7. **Uložit jako PNG** – Metoda `Save` zapíše QR kód do souboru. Formát můžete změnit na `Jpeg`, `Bmp` nebo `Svg` použitím jiné hodnoty `BarCodeImageFormat`.

#### Očekávaný výstup

Spuštěním programu se vytvoří soubor s názvem **QrEncodeModeBytes.png** ve výstupním adresáři projektu. Obrázek obsahuje QR kód, který po nascanování vrátí původní sekvenci bajtů. Popisek „Bytes mode“ se zobrazí pod symbolem.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="příklad barcode generator QR bytes"}

## Přizpůsobení velikosti QR kódu pomocí XDimension

Velikost QR kódu je určena dvěma faktory:

| Faktor                         | Jak upravit                                 |
|--------------------------------|-----------------------------------------------|
| **Velikost pixelu modulu**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Celkové rozměry obrázku**  | Use `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optional) |

Zvýšením `Pixels` z výchozí hodnoty **2** na **4** (jak je ukázáno v příkladu) se zdvojnásobí šířka i výška QR matice. Pokud potřebujete QR kód, který se vejde do konkrétní tiskové oblasti, experimentujte s hodnotami mezi **2** a **10**. Větší hodnoty zlepšují čitelnost na obrazovkách, ale zvětšují velikost souboru.

**Tip:** Když plánujete vložit QR kód do PDF nebo jej vytisknout na štítek, nastavte `Pixels` na hodnotu odpovídající cílovému DPI. Pro tisk s 300 DPI obvykle velikost pixelu **6** nebo **8** poskytuje ostré výsledky.

## Řešení okrajových případů a častých otázek

- **Co když je pole bajtů prázdné?**  
  Generátor vytvoří QR kód, který zakóduje prázdný řetězec. Skenery nevrátí žádná data, což je platný výsledek. Možná budete chtít před vytvořením čárového kódu vstup ověřit.
- **Mohu kombinovat bajty s textem?**  
  QR kódy podporují smíšené režimy, ale když nastavíte `QrEncodeMode.Bytes`, knihovna považuje celý payload za surové bajty. Pro kombinaci ponechte režim na `Auto` a nechte knihovnu rozhodnout.
- **Jak změnit úroveň opravy chyb?**  
  Použijte `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (nebo `Medium`, `Quartile`, `Low`). Vyšší úrovně opravy zvyšují odolnost vůči poškození, ale snižují kapacitu dat.
- **Je formát PNG povinný?**  
  Ne. Nahraďte `BarCodeImageFormat.Png` za `Jpeg`, `Bmp` nebo `Svg` podle vašich následných požadavků.

## Kompletní výpis zdrojového kódu

Pro pohodlí zde je celý program v jednom bloku. Zkopírujte jej do nového konzolového projektu, přidejte NuGet balíček Aspose.BarCode a spusťte.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Závěr

Nyní máte kompletní řešení **barcode generator QR bytes**, které kóduje surová bajtová data a umožňuje **přizpůsobit velikost QR kódu** pomocí vlastnosti `XDimension.Pixels`. Úpravou velikosti pixelu a případně úrovně opravy chyb můžete generovat QR kódy, které splňují vizuální a

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s krok‑za‑krokem vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak kódovat Aztec bajty pomocí Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Jak použít generování čárových kódů Aspose k přizpůsobení velikosti čárového kódu v C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Tutorial generátoru čárových kódů: vytvořit a přizpůsobit čárové kódy](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}