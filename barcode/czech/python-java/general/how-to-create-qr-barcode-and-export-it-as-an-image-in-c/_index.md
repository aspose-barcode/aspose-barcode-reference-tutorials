---
category: general
date: 2026-11-30
description: Naučte se, jak vytvořit QR čárový kód, vygenerovat obrázek QR kódu a
  povolit ECI kódování v C#. Podrobný návod krok za krokem s kompletním zdrojovým
  kódem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: cs
lastmod: 2026-11-30
og_description: Vytvořte QR kód v C# pomocí tohoto kompletního tutoriálu. Naučte se,
  jak generovat obrázek QR kódu, povolit ECI kódování a exportovat výsledek.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Vytvořte QR kód v C# – kompletní průvodce generováním a exportem obrázků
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
title: Jak vytvořit QR kód a exportovat jej jako obrázek v C#
url: /cs/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit QR čárový kód a exportovat jej jako obrázek v C#

Pokud potřebujete **create QR barcode** pro marketingovou kampaň, inventární systém nebo autentizační tok, tento průvodce vám přesně ukáže, jak na to. Provedeme vás generováním obrázku QR kódu, povolením ECI pro znaky UTF‑8 a exportem výsledku do souboru PNG — vše pomocí třídy **BarcodeGenerator** z knihovny Aspose.BarCode.

Na konci tutoriálu budete mít připravený spustitelný C# program, který vytvoří ostrý QR obrázek, který můžete vložit na webovou stránku, vytisknout na štítek nebo poslat e‑mailem. Kroky také zahrnují **how to enable ECI**, což je běžná požadavek, když QR data obsahují ne‑ASCII text.

## Požadavky

* .NET 6.0 nebo novější (kód také funguje s .NET Framework 4.7+)
* Visual Studio 2022 nebo jakékoli C# IDE
* NuGet balíček **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Žádná další konfigurace není vyžadována; knihovna zvládne QR kódování přímo z krabice.

## Krok 1: Vytvořit generátor QR čárového kódu – jádro **create qr barcode**

Prvním krokem je vytvořit instanci `BarcodeGenerator` s typem `EncodeTypes.QR` a textem, který chcete zakódovat.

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

*Proč tento krok?*  
`BarcodeGenerator` je vstupním bodem pro všechny úlohy tvorby čárových kódů. Předáním `EncodeTypes.QR` řeknete knihovně, aby vytvořila QR matici, a druhý argument poskytuje payload. Toto je podstatná část **create QR barcode**.

## Krok 2: Nastavit velikost modulu – zlepšuje čitelnost při **generate QR code image**

QR kód se skládá z malých čtverečků nazývaných moduly. Úprava pixelové rozměru (`XDimension.Pixels`) řídí, jak velký bude každý modul ve výsledném obrázku.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Hodnota `4` pixely na modul vytvoří 200 × 200 pixelový obrázek pro typický krátký payload, což vyvažuje velikost souboru a spolehlivost skenování. Hodnotu můžete zvýšit pro větší tisk nebo snížit pro kompaktní zobrazení na obrazovce.

## Krok 3: Povolit ECI kódování – odpověď na **how to enable eci**

ECI (Extended Channel Interpretation) informuje QR skener, že data používají konkrétní znakovou sadu, například UTF‑8. To je zásadní, když váš payload obsahuje diakritiku, emoji nebo jakékoli ne‑ASCII symboly.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Proč povolit ECI?*  
Bez ECI předpokládá QR čtečka ISO‑8859‑1, což může poškodit vícejazyčný text. Nastavením `QrEncodeMode` na `ECIEncoding` a výběrem `UTF8` zajistíte, že zakódované bajty odpovídají původnímu řetězci.

## Krok 4: Uložit obrázek QR kódu – poslední část pro **how to export qr**

Po nastavení generátoru jednoduše zavoláte `Save`. Metoda přijímá cestu k souboru a výčtový typ formátu obrázku.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Formát PNG zachovává ostré hrany, které skenery preferují. Soubor `QrEncodeModeECIEncoding.png` se objeví ve výstupní složce projektu (obvykle `bin\Debug\net6.0`).

## Kompletní příklad – od **create qr barcode** po připravený obrázek

Spojením všech částí dohromady, zde je kompletní, samostatný program:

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

### Očekávaný výstup

Spuštěním programu se vytvoří `UnicodeQr.png`. Otevřením souboru se zobrazí standardní QR matice, která po nascanování chytrým telefonem dekóduje na:

```
Пример текста с Unicode 🚀
```

Protože jsme **enabled ECI**, skener správně zobrazí cyrilické znaky a emoji rakety.

## Jak generovat obrázek QR kódu v různých formátech

Pokud potřebujete JPEG, BMP nebo SVG místo PNG, stačí změnit argument `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Všechny formáty zachovávají stejná nastavení kódování, takže **how to generate QR** zůstává konzistentní napříč typy obrázků.

## Jak exportovat QR pro webové aplikace

Webové API často vracejí obrázek QR jako pole bajtů. Můžete upravit předchozí kód následovně:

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

Tento úryvek odpovídá na **how to export QR** z endpointu na serveru, aniž byste se dotýkali souborového systému.

## Časté úskalí a osvědčené postupy

| Problém | Proč se to děje | Řešení |
|-------|----------------|-----|
| Skenery vracejí poškozený text | ECI není povoleno, když payload obsahuje Unicode | Nastavte `QrEncodeMode = ECIEncoding` a `QrECIEncoding = UTF8` |
| Obrázek je po zvětšení rozmazaný | Nízká hodnota `XDimension.Pixels` | Zvyšte pixelový rozměr (např. `6` nebo `8`) před uložením |
| Cesta k souboru vyvolá `UnauthorizedAccessException` | Pokus o zápis mimo zapisovatelný adresář aplikace | Použijte relativní cestu nebo složku `%TEMP%` |
| Velikost PNG souboru je velká | Vysoká velikost modulu + žádná komprese | Použijte `BarCodeImageFormat.Jpeg` pro ztrátovou kompresi, nebo snižte `XDimension` |

### Tip

Když **create QR barcode** pro tisk na fyzické médium, vygenerujte vektorový formát (`Svg`) a nechte tiskárnu provést rasterizaci. Vektorové obrázky se škálují bez ztráty ostrosti, což zajišťuje, že QR zůstane skenovatelný v jakékoli velikosti.

## Další kroky

* **Generate QR code image** s vlastními barvami (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Přidejte logo do středu QR pomocí `generator.Parameters.Barcode.QR.QrLogo`.
* Prozkoumejte další typy čárových kódů (DataMatrix, PDF417) pomocí stejné třídy `BarcodeGenerator`.

Zvládnutím **create QR barcode**, **generate QR code image**, **how to enable ECI** a **how to export QR** můžete vložit robustní, vícejazyčné QR kódy do jakékoli .NET aplikace.

---

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak generovat obrázek QR kódu v Pythonu s Aspose.Barcode – Kompletní průvodce](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Jak generovat QR kód v Java pomocí knihovny Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Jak vytvořit obrázek PDF417 čárového kódu v C# – kompletní průvodce](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}