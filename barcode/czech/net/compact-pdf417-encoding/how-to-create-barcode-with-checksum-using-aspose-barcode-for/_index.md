---
category: general
date: 2026-12-30
description: Naučte se, jak vytvořit čárový kód s kontrolním součtem v C# generováním
  makro PDF417 kódu, který obsahuje metadata na úrovni souboru a kontrolní součet
  CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: cs
lastmod: 2026-12-30
og_description: Vytvořte čárový kód s kontrolním součtem v C# pomocí Aspose.BarCode.
  Tento tutoriál ukazuje, jak nakonfigurovat čárový kód Macro PDF417, nastavit metadata
  a přidat kontrolní součet CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Vytvořte čárový kód s kontrolním součtem v C# – krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Jak vytvořit čárový kód s kontrolním součtem pomocí Aspose.BarCode pro C#
url: /cs/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Jak vytvořit čárový kód s kontrolním součtem pomocí Aspose.BarCode pro C#

Pokud potřebujete **vytvořit čárový kód s kontrolním součtem** v aplikaci .NET, tento průvodce vás provede kompletním procesem. Vygenerujete čárový kód Macro PDF417, přidáte metadata na úrovni souboru a vložíte kontrolní součet CCITT‑16 — vše pomocí Aspose.BarCode pro C#.

Vytvoření čárového kódu, který obsahuje kontrolní součet, zajišťuje integritu dat při skenování kódu downstream systémy. Tento tutoriál pokrývá vše od nastavení projektu až po finální PNG obrázek, takže můžete kód přímo zkopírovat do svého projektu.

## Co se naučíte

* Jak nainstalovat a odkazovat na knihovnu Aspose.BarCode.  
* Jak nakonfigurovat **Macro PDF417 čárový kód** s vlastním textem.  
* Jak nastavit vzhled čárového kódu, například šířku modulu a počet sloupců.  
* Jak přidat metadata na úrovni souboru (ID souboru, ID segmentu, název souboru atd.).  
* Jak vložit **kontrolní součet čárového kódu** pomocí algoritmu CCITT‑16.  
* Jak uložit čárový kód jako PNG obrázek.

## Předpoklady

* .NET 6.0 nebo novější (kód funguje také s .NET Framework 4.6+).  
* Visual Studio 2022 (nebo jakékoli IDE podporující C#).  
* Aktivní licence NuGet pro **Aspose.BarCode** nebo bezplatný evaluační klíč.  
* Základní znalost syntaxe C#.

## Krok 1: Instalace Aspose.BarCode přes NuGet

Otevřete Package Manager Console a spusťte:

```powershell
Install-Package Aspose.BarCode
```

Balíček přidá jmenný prostor `Aspose.BarCode.Generation`, který obsahuje třídu `BarcodeGenerator` používanou v celém tomto tutoriálu.

## Krok 2: Vytvoření generátoru čárového kódu pro Macro PDF417

První blok kódu vytvoří instanci `BarcodeGenerator`, která produkuje **Macro PDF417 čárový kód**. Výčtový typ `EncodeTypes.MacroPdf417` říká knihovně, kterou symbologii použít, a druhý argument poskytuje lidsky čitelný text.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Proč je to důležité:** Inicializace generátoru uvnitř `using` bloku zaručuje, že neřízené prostředky (např. obrazové buffery) jsou uvolněny automaticky.

## Krok 3: Nastavení základního vzhledu čárového kódu

Úprava šířky modulu (`XDimension`) a počtu sloupců určuje celkovou velikost a hustotu čárového kódu. Tato nastavení jsou nezbytná, když čárový kód musí zapadnout do konkrétní velikosti štítku.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Proč je to důležité:** Menší `XDimension` vytváří kompaktnější čárový kód, zatímco více sloupců zvyšuje požadovaný horizontální prostor. Zvolte hodnoty, které odpovídají vašemu tiskovému zařízení.

## Krok 4: Definice metadata na úrovni souboru pro Macro PDF417

Macro PDF417 umožňuje rozdělit velký datový soubor na několik čárových kódů. Pole metadata (FileId, SegmentId atd.) umožňují skeneru zrekonstruovat původní soubor.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Proč je to důležité:** Bez správných metadat nemůže skener určit pořadí segmentovaných symbolů, což vede ke ztrátě dat.

## Krok 5: Přidání kontrolního součtu a dalších macro informací

Kontrolní součet ověřuje integritu kódovaných dat. Pro Macro PDF417 je výchozím algoritmem CCITT‑16, který můžete nastavit explicitně pomocí vlastnosti `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Proč je to důležité:** Kontrolní součet (`MacroPdf417Checksum`) umožňuje skeneru detekovat chyby při přenosu. Ostatní pole (velikost souboru, časové razítko, odesílatel atd.) jsou volitelné, ale často vyžadované v logistických nebo dokumentačních systémech.

## Krok 6: Uložení čárového kódu jako PNG obrázek

Nakonec exportujte vygenerovaný čárový kód do souboru PNG. Formát můžete změnit na JPEG, BMP nebo TIFF výměnou `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Očekávaný výstup


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [Jak vytvořit macro PDF417 čárový kód v C# pomocí Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [Jak vytvořit PDF417 obrázek čárového kódu v C# s možnostmi Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Jak vytvořit PDF417 čárový kód s Aspose – Kompletní krok‑za‑krokem průvodce](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)