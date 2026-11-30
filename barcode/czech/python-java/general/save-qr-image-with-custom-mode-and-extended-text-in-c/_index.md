---
category: general
date: 2026-11-30
description: Uložte QR obrázek v C# nastavením QR režimu, úpravou čárového kódu a
  vytvořením rozšířeného QR kódu s textem v UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: cs
lastmod: 2026-11-30
og_description: Uložte QR obrázek v C# nastavením QR režimu, úpravou čárového kódu
  a přidáním UTF‑8 textu pro vytvoření rozšířeného QR kódu.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Uložit QR obrázek s vlastním režimem v C#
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
title: Uložit QR obrázek s vlastním režimem a rozšířeným textem v C#
url: /cs/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Uložení QR obrázku s vlastním režimem a rozšířeným textem v C#

Pokud potřebujete **uložit QR obrázek** a zároveň mít kontrolu nad režimem kódování, tento návod vám přesně ukáže, jak na to. Naučíte se, jak nastavit QR režim, přizpůsobit vzhled čárového kódu a vytvořit rozšířený QR kód, který kombinuje několik znakových sad – včetně textu v UTF‑8.

Generování QR kódu, který obsahuje různá kódování, je užitečné, když chcete do jednoho symbolu vložit vícejazyčná data. Níže uvedený příklad používá knihovnu Aspose.BarCode pro .NET, ale principy platí pro jakékoli API pro generování QR, které podporuje rozšířený text kódu.

## Uložení QR obrázku – krok za krokem

Následující sekce vás provede každým potřebným krokem. Každý úryvek kódu je kompletní a připravený ke spuštění.

### Požadavky

- .NET 6.0 nebo novější (ukázka cílí na .NET 6)
- NuGet balíček Aspose.BarCode pro .NET (`Install-Package Aspose.BarCode`)
- IDE nebo editor dle vašeho výběru (Visual Studio, VS Code, Rider, atd.)

### Kompletní zdrojový kód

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

**Co program dělá**

1. **Vytvoří builder pro rozšířený QR text** – `QrExtCodetextBuilder` umožňuje spojovat více segmentů ECI (Extended Channel Interpretations).
2. **Přidá ECI** pro Windows‑1251, UTF‑8 a UTF‑16BE, čímž ukazuje **jak přidat UTF8** text vedle jiných kódování.
3. **Připojí prostý text** (`"!!!"`), který nevyžaduje ECI značku.
4. **Instancuje `BarcodeGenerator`** s `EncodeTypes.QR` a kombinovaným textem kódu.
5. **Nastaví QR režim kódování** na `ExtendedCodetext`, čímž odpovídá na **jak nastavit QR režim**.
6. **Přizpůsobí čárový kód** – velikost pixelu a zobrazovaný text ilustrují **jak přizpůsobit QR**.
7. **Uloží QR obrázek** jako PNG soubor, čímž splní hlavní cíl **uložit QR obrázek**.

### Jak nastavit QR režim pro rozšířený text kódu

Specifikace QR definuje několik režimů kódování (Numeric, Alphanumeric, Byte, Kanji). Když potřebujete kombinovat různé znakové sady, musíte povolit režim **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Nastavením této vlastnosti říkáte generátoru, aby respektoval ECI značky, které jste přidali pomocí `QrExtCodetextBuilder`. Bez tohoto režimu by knihovna považovala celý řetězec za jediné bajtové sekvence a ztratila by zamýšlené vícejazyčné rozvržení.

### Jak přizpůsobit vzhled QR

Přizpůsobení QR kódu je víc než jen změna velikosti. Můžete ovládat:

| Vlastnost                              | Efekt |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Šířka jednoho QR modulu (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Text zobrazený pod QR symbolem |
| `BarCodeColor` (volitelné)            | Barva popředí čar |
| `BackgroundColor` (volitelné)         | Barva výplně pozadí |

Příklad z kódu:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Tato nastavení vám poskytují QR kód, který je jak čitelný, tak vizuálně sladěný s vaším UI.

### Vytvoření rozšířeného QR kódu s více kódováními

`QrExtCodetextBuilder` abstrahuje nízkoúrovňovou syntaxi ECI. Každé volání `AddECICodetext` vytvoří segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – užitečné pro cyrilické skripty.
- **UTF‑8** – pokrývá většinu moderních jazyků, proto se často ptáte **jak přidat UTF8**.
- **UTF‑16BE** – vyžadováno pro některé východoasijské znaky.

Když se zavolá `GetExtendedCodetext()`, builder vrátí jeden řetězec, který obsahuje odpovídající ECI značky. Generátor QR pak vloží každý segment přesně tak, jak jste jej definovali.

### Jak přidat UTF‑8 text do QR kódu

Přidání UTF‑8 je jediný řádek:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Protože je generátor QR již v režimu **ExtendedCodetext**, segment UTF‑8 je kódován s použitím správného ECI identifikátoru (26). To zajišťuje, že skenery, které rozumí ECI, dekódují text správně.

### Ověření, že byl obrázek uložen

Po spuštění programu byste měli v pracovním adresáři vidět soubor pojmenovaný `QrEncodeModeExtendedCodetext.png`. Otevřením souboru se zobrazí QR symbol se třemi odlišnými bloky textu zakódovanými uvnitř. Naskenováním kódu moderním QR čtečkou se zobrazí:

```
Aspose
常に先
を行く!!!
```

Pokud soubor chybí, zkontrolujte, zda má aplikace oprávnění zapisovat do cílové složky.

## Časté chyby a tipy od profesionálů

- **Nezapomeňte nastavit `QrEncodeMode`** – bez toho jsou ECI značky ignorovány a QR se stane prostým bajtovým proudem.
- **Velikost pixelu má význam** – hodnota menší než 2 px může způsobit, že symbol bude nečitelný na nízkém rozlišení.
- **UTF‑8 vs UTF‑16** – používejte UTF‑8, pokud nemáte specifický požadavek na UTF‑16, protože UTF‑8 vytváří menší QR symbol.
- **Testování** – vždy testujte vygenerovaný QR kód alespoň ve dvou různých aplikacích skeneru (např. Android Camera, ZXing), abyste potvrdili, že všechny ECI segmenty jsou interpretovány správně.

## Závěr

Nyní víte, jak **uložit QR obrázek** a zároveň řídit QR režim, přizpůsobit vizuální vlastnosti a vytvořit **rozšířený QR kód**, který kombinuje několik znakových kódování – včetně **jak přidat UTF8** textu. Kompletní příklad demonstruje každý krok od sestavení rozšířeného textu kódu až po uložení finálního PNG souboru.

Odtud můžete dále zkoumat:

- Přidání úrovní opravy chyb (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Vkládání log nebo obrázků do QR symbolu
- Generování dalších 2‑D čárových kódů (DataMatrix, Aztec) s podobnými technikami rozšířeného textu

Neváhejte experimentovat s různými ECI, velikostmi modulů a barvami, aby odpovídaly brandingové identitě vaší aplikace. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Jak uložit čárový kód jako obrázek – kompletní průvodce pro C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Vytvořit obrázek čárového kódu a uložit ve formátu PNG v C# s Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Jak vygenerovat QR kód v Pythonu s Aspose.Barcode – kompletní návod](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}