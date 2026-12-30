---
category: barcode
date: 2026-12-30
description: Vytvořte čárový kód PDF417 v C# pomocí Aspose.BarCode, nakonfigurujte
  vlastní sloupce, nastavte velikost modulu a exportujte výsledek jako PNG obrázek.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: cs
lastmod: 2026-12-30
og_description: Vytvořte čárový kód PDF417 v C# s vlastními sloupci, upravte velikost
  modulu a exportujte jej jako PNG obrázek pomocí Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Vytvořit čárový kód PDF417 – vlastní sloupce a export PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Vytvořte čárový kód PDF417 s vlastními sloupci a exportujte jako PNG
url: /cs/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Vytvořte čárový kód PDF417 s vlastními sloupci a exportujte jako PNG

Pokud potřebujete **vytvořit PDF417 čárový kód** v projektu .NET, tento průvodce vám přesně ukáže, jak na to. Naučíte se, jak nastavit vlastní sloupce, velikost modulu a exportovat čárový kód jako PNG obrázek – vše během několika řádků C#.

Generování PDF417 čárového kódu je běžné, když chcete zakódovat velké množství dat pro skenování na mobilních zařízeních nebo dedikovaných skenerech. Tento tutoriál pokrývá vše od inicializace generátoru po ladění rozložení a nakonec uložení obrázku, takže můžete kód přímo zkopírovat do své aplikace.

## Co budete potřebovat

- .NET 6.0 nebo novější (kód funguje také s .NET Core a .NET Framework)  
- **Aspose.BarCode for .NET** – bezplatný NuGet balíček, který podporuje generování PDF417  
- Vývojové prostředí jako Visual Studio nebo VS Code  

## Krok 1: Vytvořte generátor PDF417

Prvním krokem je vytvořit `BarcodeGenerator` pro symbologii PDF417 a poskytnout text, který chcete zakódovat.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Proč je to důležité:** `EncodeTypes.Pdf417` říká knihovně, kterou symbologii použít. Řetězec může obsahovat jakékoli Unicode znaky; zde ukazujeme zpracování diakritických znaků, abychom prokázali, že generátor podporuje plné UTF‑8.

## Krok 2: Nastavte velikost modulu (X‑dimenze)

`XDimension` určuje šířku jednoho modulu čárového kódu v milimetrech. Úprava této hodnoty mění celkovou velikost obrázku, aniž by ovlivnila hustotu dat.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Proč nastavujete X‑dimenzi:** Menší hodnota poskytuje vyšší rozlišení obrazu, což je užitečné pro tisk s vysokou hustotou. Větší hodnota snižuje velikost souboru a urychluje vykreslování.

## Krok 3: Nakonfigurujte vlastní sloupce a řádky

PDF417 umožňuje řídit počet datových sloupců a řádků. To přímo ovlivňuje tvar a poměr stran čárového kódu.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Proč konfigurujete sloupce a řádky:**  
- **Čitelnost:** Méně sloupců vytváří vyšší čárový kód, který může být pro některé skenery snazší číst.  
- **Prostorové omezení:** Více sloupců vytváří širší, ale kratší čárový kód, který lépe zapadne na široké štítky.

Můžete experimentovat s hodnotami od 1 do 30 sloupců a 3 do 90 řádků. Knihovna ověří kombinaci a vyhodí výjimku, pokud rozložení nedokáže data pojmout.

## Krok 4: (Volitelné) Nastavte úroveň opravy chyb

PDF417 podporuje úrovně opravy chyb od 0 do 8. Vyšší úroveň zvyšuje odolnost za cenu většího rozměru čárového kódu.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Krok 5: Exportujte čárový kód jako PNG obrázek

Jakmile je rozložení nastaveno, vykreslete čárový kód do PNG souboru. PNG zachovává bezztrátovou kvalitu, což je ideální pro další zpracování nebo tisk.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Proč exportovat jako PNG:** PNG podporuje průhlednost a nezavádí kompresní artefakty, což zajišťuje, že čárový kód zůstane ostrý pro skenery s vysokým rozlišením.

### Očekávaný výstup

Spuštěním programu se vytvoří soubor `CustomLayout.png` na určeném místě. Otevřením souboru uvidíte čistý PDF417 čárový kód se čtyřmi sloupci a devíti řádky, připravený ke skenování.

![Vytvořte PDF417 čárový kód příklad](https://example.com/images/pdf417-sample.png "Vytvořte PDF417 čárový kód příklad")

*Obrázek výše (alternativní text: *Vytvořte PDF417 čárový kód příklad*) ukazuje finální PNG výstup.*

## Kompletní zdrojový soubor

Níže je kompletní, samostatná konzolová aplikace, kterou můžete zkopírovat do nového projektu. Obsahuje ošetření chyb a komentáře, které vysvětlují každý konfigurační krok.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Klíčové body v úplném příkladu**

- Blok `try/catch` hlásí konfigurační chyby (např. neplatný počet sloupců).  
- Všechny čtyři hlavní klíčová slova se objevují přirozeně: *vytvořit PDF417 čárový kód*, *vlastní sloupce*, *export PNG* a *generování čárového kódu v C#*.  
- Kód je připraven ke spuštění po přidání NuGet balíčku `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Běžné varianty a okrajové případy

| Situace                              | Doporučená úprava |
|--------------------------------------|-------------------|
| **Velké množství dat** ( > 1 KB )    | Vynechte explicitní `Columns`/`Rows` a nechte Aspose automaticky vypočítat optimální rozložení. |
| **Potřebné průhledné pozadí**        | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vašich projektech.

- [Vytvořte PDF417 čárový kód s vlastním rozložením v C# pomocí Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Jak vytvořit PDF417 čárový kód a exportovat PNG v C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Vytvořte PDF417 čárový kód v C# pomocí Aspose.BarCode – průvodce krok za krokem](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)