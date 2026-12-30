---
category: general
date: 2026-12-30
description: Dekódujte makro PDF417 čárový kód pomocí příkladu čtečky čárových kódů
  v C#, který ukazuje, jak z obrázku extrahovat všechna pole makro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: cs
lastmod: 2026-12-30
og_description: Dekódujte makro PDF417 čárový kód pomocí příkladu čtečky čárových
  kódů v C#. Postupujte podle krok‑za‑krokem průvodce a načtěte všechna metadata makro
  PDF417 z obrázku.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Dekódujte makro PDF417 čárový kód pomocí C# – kompletní příklad čtečky
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Dekódujte makro PDF417 čárový kód pomocí příkladu čtečky čárových kódů v C#.
url: /cs/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Dekódování makro PDF417 čárového kódu s příkladem čtečky čárových kódů v C#

Pokud potřebujete **dekódovat makro PDF417 čárový kód** v .NET aplikaci, tento tutoriál vám ukáže kompletní, připravený příklad čtečky čárových kódů v C#. Uvidíte, jak nakonfigurovat čtečku, iterovat přes detekované symboly a získat každou rozšířenou vlastnost Macro PDF417, jako je ID souboru, ID segmentu, kontrolní součet a časové razítko.

Čtení makro‑PDF417 dat je běžné při skenování přepravních štítků, palubních vstupenek nebo jakéhokoli dokumentu, který rozděluje velký obsah do více symbolů. Tento průvodce pokrývá celý pracovní postup, takže můžete řešení integrovat do systému pokladny, mobilní skenovací aplikace nebo back‑office dávkového zpracování.

![Dekódování procesu makro PDF417 čárového kódu v C#](placeholder.png "Dekódování procesu makro PDF417 čárového kódu v C#")

## Požadavky

* .NET 6.0 SDK nebo novější (kód také funguje s .NET Framework 4.7+)
* IDE pro C# (Visual Studio, Rider nebo VS Code s rozšířením C#)
* NuGet balíček **GroupDocs.Barcode**, který poskytuje `BarCodeReader`, `DecodeType` a skupinu vlastností `Extended.Pdf417`
* Soubor obrázku, který obsahuje makro PDF417 čárový kód (příklad používá `ExtPDF417Meta.png`)

> **Tip:** Pokud nemáte ukázkový obrázek, vygenerujte jej pomocí bezplatného online generátoru Macro PDF417 a uložte jako PNG.

## Krok 1: Instalace knihovny pro čárové kódy

Otevřete terminál ve složce projektu a spusťte:

```bash
dotnet add package GroupDocs.Barcode
```

Balíček přidá třídu `BarCodeReader`, výčtový typ `DecodeType` a objekt `BarCodeResult`, který zpřístupňuje makro pole `Extended.Pdf417`.

## Krok 2: Vytvoření nového konzolového projektu

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Tím se vytvoří soubor `Program.cs`, do kterého umístíte demonstrační kód.

## Krok 3: Přidání cesty k obrázku a inicializace čtečky

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Proč to funguje

* **`DecodeType.MacroPdf417`** říká knihovně, aby hledala makro variantu, která obsahuje další metadata nad rámec běžného PDF417 obsahu.  
* **`result.Extended.Pdf417`** zpřístupňuje dodatečná pole definovaná standardem ISO/IEC 15438 pro makro symboly. Přímý přístup eliminuje potřebu ručního parsování.

## Krok 4: Sestavení a spuštění příkladu

```bash
dotnet run
```

Měli byste vidět výstup podobný následujícímu (hodnoty závisí na zdrojovém obrázku):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

Konzole vypíše jak lidsky čitelný obsah (`CodeText`), tak každou **rozšířenou vlastnost Macro PDF417**. Nyní můžete tyto hodnoty uložit do databáze, ověřit kontrolní součet nebo znovu sestavit rozdělené soubory.

## Příklad čtečky čárových kódů v C#: zpracování více symbolů

V reálných scénářích může jediný obrázek obsahovat několik makro PDF417 symbolů (například vícestránkový dokument). Stejný cyklus `foreach` již zpracovává každý symbol, ale můžete je chtít seskupit podle `MacroPdf417FileId`, abyste zrekonstruovali původní data.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Vysvětlení**

* Slovník používá ID segmentu jako klíč, což zaručuje správné pořadí.  
* `OrderBy` zajišťuje, že segmenty jsou spojeny v pořadí definovaném specifikací čárového kódu.  
* Tento vzor je doporučený způsob, jak znovu sestavit velkou zprávu rozdělenou do více makro PDF417 symbolů.

## Časté úskalí a jak se jim vyhnout

| Problém | Proč k tomu dochází | Řešení |
|-------|----------------|-----|
| **Žádné výsledky** | Obrázek je příliš rozmazaný nebo je `DecodeType` nastaven na `Pdf417` místo `MacroPdf417`. | Ujistěte se, že předáváte `DecodeType.MacroPdf417` a poskytnete obrázek s vysokým rozlišením (≥300 dpi). |
| **Rozšířené vlastnosti jsou null** | Verze knihovny je starší než makro‑specifické rozšíření. | Aktualizujte na nejnovější balíček GroupDocs.Barcode. |
| **Nesprávné pořadí segmentů** | Spoléhání se na pořadí `ReadBarCodes()` místo ID segmentu. | Použijte ID segmentu (`MacroPdf417SegmentId`) pro řazení, jak je ukázáno výše. |
| **Neshoda kontrolního součtu** | Poškozený čárový kód nebo nesprávná úroveň korekce chyb. | Ověřte `MacroPdf417Checksum` proti vypočtenému kontrolnímu součtu; pokud selže, požádejte o znovu naskenovaný obrázek. |

## Rozšíření příkladu

Můžete kombinovat makro čtečku s dalšími typy dekódování v jednom volání:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

To je užitečné, když štítek kombinuje QR kód pro rychlý přístup k URL a blok Macro PDF417 pro hromadná data. Také to ukazuje, jak můžete **číst čárový kód v C#** napříč více symbologií, aniž byste vytvářeli samostatné čtečky.

## Závěr

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [c# tutoriál čtečky čárových kódů – čtení Macro PDF417 čárových kódů krok za krokem pomocí GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generování čárového kódu v C# s Macro PDF417 – kompletní příklad](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Jak číst makro PDF417 čárový kód v C# s Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)