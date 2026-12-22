---
category: general
date: 2026-12-22
description: Jak generovat obrázek čárového kódu pomocí Aspose.BarCode pro .NET. Naučte
  se vytvořit PDF417 čárový kód s poli MacroPdf417 a uložit jej jako PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: cs
lastmod: 2026-12-22
og_description: Jak vygenerovat obrázek čárového kódu a vytvořit PNG MacroPdf417 pomocí
  Aspose.BarCode pro .NET. Sledujte tento kompletní, krok‑za‑krokem tutoriál.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Jak vygenerovat obrázek čárového kódu pomocí Aspose.BarCode – průvodce pro
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Jak vygenerovat obrázek čárového kódu pomocí Aspose.BarCode v C#
url: /cs/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vygenerovat obrázek čárového kódu pomocí Aspose.BarCode v C#

Pokud potřebujete **jak vygenerovat obrázek čárového kódu** pro workflow automatizace dokumentů, tento průvodce vám ukáže přesné kroky. Také se naučíte **jak vytvořit data čárového kódu pdf417**, která splňují specifikaci MacroPdf417, vše v jediném, samostatném programu v C#.

Generování obrázku čárového kódu je běžnou potřebou při tvorbě přepravních štítků, inventárních systémů nebo zabezpečených dokumentů. Na konci tohoto tutoriálu budete mít spustitelnou konzolovou aplikaci, která vytvoří soubor PNG obsahující plně nakonfigurovaný symbol MacroPdf417.

## Požadavky

Před zahájením se ujistěte, že máte:

* .NET 6.0 SDK nebo novější nainstalované  
* Visual Studio 2022 (nebo jakékoli IDE podporující .NET)  
* Aktivní licenci pro **Aspose.BarCode for .NET** (pro vývoj stačí i bezplatná zkušební verze)

Přidejte NuGet balíček Aspose.BarCode do svého projektu:

```bash
dotnet add package Aspose.BarCode
```

Balíček poskytuje třídu `BarcodeGenerator`, která je používána v celém tomto tutoriálu.

## Přehled MacroPdf417

MacroPdf417 je rozšířením standardního 2‑D čárového kódu PDF417. Umožňuje rozdělit velký objem dat do více symbolů čárových kódů a později je opět složit dohromady. Makro‑pole, která nastavíte — ID souboru, ID segmentu, celkový počet segmentů atd. — umožňují skeneru rozpoznat vztah mezi symboly.

Aspose.BarCode vystavuje tato pole prostřednictvím skupiny vlastností `Parameters.Barcode.Pdf417`, takže stačí přiřadit hodnoty; knihovna se postará o kódování a výpočet kontrolního součtu.

## Krok 1: Jak vygenerovat obrázek čárového kódu – vytvoření generátoru

Prvním krokem je vytvořit instanci `BarcodeGenerator` pro symbologii **MacroPdf417** a zadat text, který chcete zakódovat. Text může obsahovat Unicode znaky, které knihovna podporuje přímo.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Proč je to důležité:** Instancování generátoru s správným `EncodeTypes` říká enginu, aby data zpracoval jako symbol MacroPdf417. Unicode řetězec ukazuje, že knihovna dokáže zpracovat ne‑ASCII znaky bez dalších kroků.

## Krok 2: Jak vygenerovat obrázek čárového kódu – definování základního vzhledu

Čitelný čárový kód potřebuje vhodnou velikost modulu a počet sloupců. Vlastnost `XDimension` určuje šířku jednoho modulu (nejmenšího pruhu nebo mezery). Úprava `Columns` ovlivňuje celkový tvar a kapacitu dat.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Tip:** `XDimension` o hodnotě 2 body funguje dobře pro PNG zobrazované na obrazovce. Zvýšte hodnotu pro výstup s vysokým rozlišením určený k tisku.

## Krok 3: Jak vytvořit pdf417 čárový kód – nastavení specifických polí MacroPdf417

MacroPdf417 vyžaduje několik pomocných polí. Tato pole jsou volitelná v běžném PDF417, ale povinná pro makro‑povolený symbol, pokud chcete data rozdělit do více čárových kódů.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Proč je každé pole důležité:**  
> * `MacroPdf417FileID` jednoznačně identifikuje celý datový soubor napříč všemi segmenty.  
> * `MacroPdf417SegmentID` říká dekodéru, kterou část sekvence tento symbol představuje.  
> * `MacroPdf417SegmentsCount` informuje skener, kdy má shromážděnou kompletní sadu.  
> * `MacroPdf417Checksum` přidává schopnost detekce chyb, což je zvláště užitečné u velkých souborů.

Pokud některé z těchto polí vynecháte, vygenerovaný čárový kód bude i nadále platným PDF417, ale nebudou ho čtečky kompatibilní s makry rozpoznávat jako makro‑symbol.

## Krok 4: Jak vygenerovat obrázek čárového kódu – uložení PNG souboru

Nakonec zapište čárový kód do souboru s obrázkem. Aspose.BarCode podporuje PNG, JPEG, BMP, GIF a TIFF. PNG je bezztrátový a ideální pro další zpracování.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Výsledný soubor, **MacroPdf417.png**, obsahuje čistý, vysokokontrastní symbol MacroPdf417 připravený k tisku nebo vložení do PDF.

## Kompletní, spustitelný příklad

Zkopírujte níže uvedený kód do nového konzolového projektu (`dotnet new console`) a spusťte jej. Program vytvoří PNG v výstupním adresáři projektu.



## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vlastních projektech.

- [Jak vygenerovat obrázek PDF417 čárového kódu pomocí Aspose.BarCode v .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Jak vygenerovat obrázek čárového kódu s MacroPdf417 v C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Jak vytvořit micro pdf417 čárový kód a vygenerovat PNG v C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}