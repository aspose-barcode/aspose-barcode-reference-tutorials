---
category: barcode
date: 2026-12-22
description: PDF417 vonalkód generálása C#-ban, és megtanulhatja, hogyan hozzon létre
  PNG képet egyedi elrendezéssel – gyors útmutató a vonalkód generálásához.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: hu
lastmod: 2026-12-22
og_description: PDF417 vonalkód generálása C#-ban, és megtanulhatja, hogyan hozzon
  létre PNG képet egyedi elrendezéssel. Kövesse a teljes példát, hogy egy azonnal
  használható vonalkód fájlt kapjon.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417 vonalkód generálása és vonalkód PNG létrehozása C#‑ban – lépésről‑lépésre
  útmutató
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: PDF417 vonalkód generálása és vonalkód PNG létrehozása C#-ban
url: /hu/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PDF417 vonalkód generálása és barcode PNG létrehozása C#-ban

Ha **PDF417 vonalkódot** kell generálnod egy beszállókártyához, jegyhez vagy készletcímkéhez, ez az útmutató pontosan megmutatja, hogyan teheted ezt C#-ban. Az első néhány sorban egy teljes, futtatható példát látsz, amely PDF417 vonalkódot hoz létre, és PNG képként menti el. Emellett megtanulod, **hogyan hozhatsz létre PDF417‑t** egy egyedi elrendezéssel, hogy a vonalkód pontosan a kívánt méretbe illeszkedjen.

Ez a tutorial mindent lefed, amire szükséged lehet:

* A szükséges NuGet csomag és névterek.  
* Lépés‑ről‑lépésre kód, amely inicializálja a generátort, beállítja az oszlopokat, sorokat és hibajavítást, majd elmenti a PNG fájlt.  
* Tippek nagy adatkarakterláncok kezeléséhez, a képfelbontás módosításához és a vonalkód PDF dokumentumba ágyazásához.

Előzetes tapasztalat a vonalkód könyvtárakból nem szükséges – csak egy alap .NET fejlesztői környezet.

## Előfeltételek

* .NET 6.0 SDK vagy újabb (a kód .NET Core 3.1+‑vel is működik).  
* Visual Studio 2022, VS Code vagy bármely C#‑kompatibilis IDE.  
* A **Aspose.BarCode for .NET** NuGet csomag (vagy bármely könyvtár, amely `BarcodeGenerator`‑t biztosít `EncodeTypes.Pdf417`‑val). Telepítsd a következővel:

```bash
dotnet add package Aspose.BarCode
```

## 1. lépés: PDF417 vonalkód generátor inicializálása

Az első sor egy `BarcodeGenerator` példányt hoz létre, a könyvtárat a PDF417 szimbólumra állítja, és megadja a kódolni kívánt adatot.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Miért fontos** – `EncodeTypes.Pdf417` a 2‑D PDF417 szabványt választja, amely akár 1 800 karaktert is tárolhat. A konstruktor ellenőrzi az adat hosszát, így ha a karakterlánc túl hosszú, már a kezdetekkor kivételt kapunk.

## 2. lépés: Egyedi elrendezés beállítása (oszlopok, sorok, hibajavítás)

A PDF417 lehetővé teszi az oszlopok és sorok számának szabályozását, ami közvetlenül befolyásolja a vonalkód szélességét és magasságát. Ezeknek az értékeknek a módosítása segít, hogy a vonalkód egy előre meghatározott címke méretébe illeszkedjen.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Miért érdemes ezeket a beállításokat módosítani**

* **Columns** (oszlopok) a vízszintes méretet befolyásolják; kevesebb oszlop szűkebb vonalkódot eredményez.  
* **Rows** (sorok) a függőleges méretet befolyásolják; több sor növeli a magasságot, de javítja az olvashatóságot alacsony felbontású szkennereknél.  
* **ErrorLevel** redundáns adatot ad hozzá, ami hasznos, ha a vonalkód sérülhet vagy alacsony minőségű anyagra kerül nyomtatásra.

## 3. lépés: A vonalkód mentése PNG képként

A PNG veszteségmentes, ezért ideális nyomtatáshoz és képernyőmegjelenítéshez. A `Save` metódus a generált képet a lemezre írja.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Mit fogsz látni** – Egy `CustomPdf417.png` nevű fájl jelenik meg a projekt mappádban. Megnyitva egy tiszta PDF417 vonalkódot látsz, amely a megadott URL‑t kódolja.

## Teljes, futtatható példa

Hozz létre egy új konzolos projektet (`dotnet new console`), cseréld le a generált `Program.cs`‑t az alábbi kóddal, és futtasd. A program a PNG fájlt ugyanabban a mappában hozza létre, ahol az exe található.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Várható konzolkimenet**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Nyisd meg a PNG fájlt bármely képmegjelenítővel, hogy ellenőrizd a vonalkód helyes generálását.

## Nagy adatkarakterláncok kezelése

A PDF417 akár 1 800 karaktert is kódolhat, de az alapértelmezett oszlop/sor beállítások nem biztos, hogy elegendőek nagyon hosszú szövegekhez. Ha `ArgumentException`‑t kapsz a sorok hiányáról, hagyd, hogy a könyvtár számolja ki az optimális méretet:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Az `AutoSize` `true`‑ra állítása lehetővé teszi, hogy az Aspose automatikusan kiválassza a megfelelő oszlop/sor kombinációt, így nincs szükség kézi finomhangolásra.

## A vonalkód PDF‑be ágyazása (opcionális)

Ha a vonalkódot PDF‑jelentésbe kell beillesztened, mentheted egy `MemoryStream`‑be, majd hozzáadhatod egy Aspose.PDF dokumentumhoz anélkül, hogy köztes fájlt írnál:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Ez a megközelítés mindent memóriában tart, ami gyorsabb a webszolgáltatások számára, amelyek PDF‑eket generálnak „on‑the‑fly”.

## Gyakori hibák és elkerülésük

| Probléma                              | Ok                                     | Megoldás |
|---------------------------------------|----------------------------------------|----------|
| A vonalkód elmosódott nyomtatáskor    | PNG alacsony DPI‑vel mentve            | `generator.Parameters.ImageResolution = 300;` beállítása a `Save` előtt. |
| A szkenner nem olvassa a vonalkódot   | Nem elegendő hibajavítás                | Növeld az `ErrorLevel`‑t (0‑8). |
| File‑not‑found kivétel                 | Érvénytelen kimeneti útvonal             | Használd a `Path.Combine(Directory.GetCurrentDirectory(), ...)`‑t vagy adj meg abszolút útvonalat. |
| Adat levágva                           | Az adat meghaladja az 1 800 karaktert    | Oszd fel az adatot több vonalkódra, vagy válts nagyobb kapacitású szimbólumra (pl. QR). |

## Pro tipp: Emberi olvasható szöveg hozzáadása

Ha szeretnéd, hogy a kódolt érték a vonalkód alatt jelenjen meg, engedélyezd a feliratot:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

A szöveg automatikusan megjelenik a kép mentésekor.

## Összegzés

Most már tudod, hogyan **generálj PDF417 vonalkódot** C#‑ban, és hogyan **hozz létre barcode PNG** fájlokat egyedi elrendezéssel. A teljes példa lefedi az inicializálást, az elrendezés beállítását, a hibajavítás finomhangolását, a képfelbontást és a fájl mentését. Opcionális szekciók


## Mit érdemes legközelebb megtanulni?


Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás komplett, működő kódrészleteket tartalmaz lépés‑ről‑lépésre magyarázatokkal, hogy elsajátíthasd a további API‑funkciókat, és alternatív megvalósítási módokat fedezhess fel saját projektjeidben.

- [Hogyan generáljunk PDF417 vonalkódot Aspose‑szal – Teljes útmutató](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [PDF417 vonalkód létrehozása egyedi elrendezéssel C#‑ban az Aspose.BarCode használatával](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Hogyan generáljunk PDF417 vonalkódot C#‑ban – kompakt példa](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}