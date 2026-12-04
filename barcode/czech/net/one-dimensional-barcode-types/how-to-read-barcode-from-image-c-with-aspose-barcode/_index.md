---
category: general
date: 2026-12-03
description: Čtěte čárový kód z obrázku v C# pomocí Aspose.BarCode. Postupujte podle
  tohoto krok‑za‑krokem průvodce pro dekódování Macro PDF417 čárových kódů v .NET.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: cs
lastmod: 2026-12-03
og_description: Čtěte čárový kód z obrázku v C# pomocí Aspose.BarCode. Tento průvodce
  vás provede dekódováním makro PDF417 čárových kódů, kompletním kódem a osvědčenými
  postupy.
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: Čtení čárového kódu z obrázku v C# – kompletní tutoriál Aspose.BarCode
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: Jak načíst čárový kód z obrázku v C# pomocí Aspose.BarCode
url: /cs/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak číst čárový kód z obrázku v C# pomocí Aspose.BarCode

Pokud potřebujete **číst čárový kód z obrázku v C#**, tento tutoriál vám ukáže připravené řešení. Naučíte se, jak načíst soubor PNG, zavolat `BarCodeReader` z Aspose.BarCode a získat metadata Macro PDF417, na která se spoléhá mnoho dopravních a inventárních systémů.

Čtení čárových kódů z obrázků je běžný úkol v logistice, maloobchodu i správě dokumentů. Na konci tohoto průvodce budete mít konzolovou aplikaci, která vypíše typ kódu, dekódovaný text a Macro File ID pro každý nalezený symbol Macro PDF417 v obrázku.

## Co tento tutoriál pokrývá

* Přesný NuGet balíček potřebný pro dekódování čárových kódů.  
* Jak nakonfigurovat `BarCodeReader` pro detekci **Macro PDF417**.  
* Krok‑za‑krokem kód s inline komentáři, které vysvětlují *proč* každá řádka existuje.  
* Tipy pro zpracování více čárových kódů v jednom obrázku a pro řešení běžných problémů.  

**Požadavky**

* .NET 6.0 SDK nebo novější nainstalované.  
* Základní znalost C# konzolových projektů.  
* Přístup k souboru obrázku, který obsahuje čárový kód (např. `ExtPDF417Meta.png`).  

Pokud již máte tyto položky, můžete okamžitě začít programovat.

## Krok 1: Instalace balíčku Aspose.BarCode

Otevřete terminál ve složce projektu a spusťte:

```bash
dotnet add package Aspose.BarCode
```

Balíček poskytuje třídu `BarCodeReader` a výčtový typ `DecodeType`, které jsou později v tutoriálu použity. Instalace jednou zpřístupní knihovnu pro celé řešení.

## Krok 2: Vytvoření nové konzolové aplikace

Vytvořte čistý konzolový projekt, aby příklad zůstal izolovaný:

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

Tento příkaz vygeneruje `Program.cs` a soubor projektu, který ve výchozím nastavení cílí na .NET 6.0.

## Krok 3: Přidání kódu pro čtení čárového kódu

Nahraďte obsah souboru `Program.cs` následujícím kompletním příkladem. Každý region je anotován, aby byl jeho účel jasný.

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### Proč je každá část důležitá

* **`DecodeType.MacroPdf417`** – Bez tohoto příznaku by čtečka považovala čárový kód za běžný PDF417 a ignorovala makro‑pole.  
* **`result.Extended.Pdf417`** – Objekt `Extended` vystavuje rozšíření specifická pro formát; pro Macro PDF417 poskytuje identifikátor souboru, který spojuje více segmentů.  
* **`using` blok** – Zajišťuje, že nativní zdroje (souborové handly, obrazové buffery) jsou uvolněny okamžitě, což zabraňuje únikům paměti v dlouho běžících službách.

## Krok 4: Sestavení a spuštění aplikace

Zkompilujte projekt:

```bash
dotnet build
```

Spusťte jej:

```bash
dotnet run
```

Za předpokladu, že obrázek obsahuje platný symbol Macro PDF417, uvidíte výstup podobný tomuto:

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

Pokud nebyl žádný čárový kód detekován, ověřte, že cesta k obrázku je správná a že čárový kód je dostatečně zřetelný pro optické rozpoznání. Zvýšení kontrastu obrázku nebo převod na odstíny šedi často zlepšuje úspěšnost detekce.

## Krok 5: Zpracování více čárových kódů v jednom obrázku (volitelné)

Některé přepravní štítky obsahují několik symbolů Macro PDF417 vedle sebe. Stejný `foreach` smyčka již zpracovává každý výsledek, ale můžete je chtít shromáždit do seznamu pro pozdější agregaci:

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

Tento vzor vám umožní považovat obrázek za kontejner souvisejících dat, což je běžný scénář ve skenovacích systémech dávkového zpracování.

## Profesionální tipy a časté úskalí

* **Kvalita obrázku má vliv** – Aspose.BarCode funguje nejlépe při minimálně 300 dpi. Použijte editor obrázků k navýšení rozlišení nízkokvalitních skenů před předáním čtečce.  
* **Zadejte správný `DecodeType`** – Pokud přejdete na standardní PDF417, nahraďte `DecodeType.MacroPdf417` za `DecodeType.Pdf417`. Knihovna pak bude ignorovat makro‑pole.  
* **Bezpečnost vláken** – Instance `BarCodeReader` nejsou thread‑safe. Vytvořte samostatnou čtečku pro každé vlákno při paralelním dekódování obrázků.  
* **Vynucení licence** – Režim volného hodnocení přidává malou vodoznak na dekódovaný výsledek. Použijte platnou licenci Aspose k jeho odstranění v produkci.  

## Závěr

Nyní víte, jak **číst čárový kód z obrázku v C#** pomocí Aspose.BarCode, jak nakonfigurovat čtečku pro Macro PDF417 a jak získat jak lidsky čitelný text, tak makro metadata. Kompletní, spustitelný kód demonstruje osvědčené postupy, jako je uvolňování zdrojů, podrobný logging a volitelné zpracování více čárových kódů.

Dále prozkoumejte související témata jako **C# dekódování čárových kódů** pro QR kódy, DataMatrix nebo Code128 změnou výčtu `DecodeType`. Tento kód můžete také integrovat do ASP.NET Core API a poskytovat on‑the‑fly skenování čárových kódů pro mobilní aplikace nebo webové portály. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vlastních projektech.

- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [How to decode PDF417 barcodes in C# and read barcode image C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Generate PDF417 barcode image with Aspose.BarCode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}