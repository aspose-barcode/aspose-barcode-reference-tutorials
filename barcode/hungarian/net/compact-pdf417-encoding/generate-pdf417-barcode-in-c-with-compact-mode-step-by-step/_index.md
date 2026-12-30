---
category: barcode
date: 2026-12-30
description: Generálj PDF417 vonalkódot C#-ban gyorsan. Tanuld meg, hogyan engedélyezheted
  a kompakt módot, állíthatod be az oszlopszámot, és mentheted az eredményt PNG képként.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: hu
lastmod: 2026-12-30
og_description: PDF417 vonalkód generálása C#-ban az Aspose.BarCode használatával.
  Ez az útmutató bemutatja, hogyan lehet engedélyezni a kompakt módot, beállítani
  az oszlopok számát, és PNG képet előállítani.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: PDF417 vonalkód generálása C#-ban – kompakt módú útmutató
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: PDF417 vonalkód generálása C#‑ban kompakt móddal – lépésről‑lépésre útmutató
url: /hu/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# PDF417 vonalkód generálása C#-ban kompakt móddal – lépésről‑lépésre útmutató

Ha **PDF417 vonalkódot kell generálni C#-ban**, ez az útmutató végigvezet egy teljes, azonnal futtatható megoldáson. Megmutatja, hogyan hozza létre az Aspose.BarCode könyvtár a kompakt PDF417 szimbólumot, hogyan szabja testre a modulméretet, és hogyan menti az eredményt PNG fájlként.

PDF417 vonalkód generálása gyakori, ha nagy mennyiségű adatot kell kódolni jegyekhez, beszállókártyákhoz vagy készletcímkékhez. A tutorial végére egy önálló konzolprogrammal fog rendelkezni, amely néhány sor kóddal állít elő egy kompakt PDF417 vonalkód képet.

## Amit ez a tutorial lefed

* A **Aspose.BarCode** NuGet csomag telepítése.  
* Az X‑dimenzió (modulméret) és az oszlopszám beállítása.  
* A szimbólum csonkításával a kompakt mód engedélyezése.  
* A vonalkód PNG képként mentése és a kimenet ellenőrzése.  

**Előfeltételek**: .NET 6+ SDK, C#‑kompatibilis IDE (Visual Studio, VS Code, Rider), valamint internetkapcsolat a NuGet csomag telepítéséhez. Korábbi vonalkód tapasztalat nem szükséges.

## 1. lépés: Az Aspose.BarCode könyvtár telepítése

Nyisson egy terminált a projekt mappájában, és futtassa:

```bash
dotnet add package Aspose.BarCode
```

Az `Aspose.BarCode` csomag biztosítja a példában használt `BarcodeGenerator`, `EncodeTypes` és a `BarCodeImageFormat` enumot.

## 2. lépés: Konzolalkalmazás vázának létrehozása

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Miért fontos minden sor

* **A generátor inicializálása** – `EncodeTypes.Pdf417` választja a PDF417 szimbólumot. A minta szöveg a Unicode támogatást mutatja; a PDF417 bármely 8‑bit karakterkészletet képes kódolni.  
* **X‑dimenzió** – Szabályozza minden modul (a legkisebb fekete vagy fehér négyzet) fizikai méretét. A `2` pixel érték éles képet eredményez, amely a legtöbb képernyőhöz megfelelő.  
* **Oszlopok** – A vonalkód szélességét állítja be. Kevesebb oszlop szűkebb szimbólumot eredményez, de növeli a sorok számát.  
* **Kompakt mód** – A `Truncate = true` beállítás eltávolítja a felesleges kitöltő sorokat, szorosabb szimbólumot hozva létre.  
* **Mentés** – A `Save` metódus a képet a lemezre írja. A `BarCodeImageFormat.Png` veszteségmentes tömörítést biztosít, ami ideális további feldolgozáshoz vagy nyomtatáshoz.

## További PDF417 beállítások, amelyek hasznosak lehetnek

| Beállítás | Leírás | Tipikus érték |
|-----------|--------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maximum sorok; a `0` lehetővé teszi, hogy a könyvtár automatikusan számolja ki. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Hibajavítási szint (0‑8). A magasabb értékek növelik a redundanciát. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | A hibajavító kódszavak száma. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Fehér margó a vonalkód körül (pixel). | `10` |

Kísérletezzen ezekkel az értékekkel, hogy megfeleljenek a konkrét szkenner követelményeknek vagy a vizuális korlátozásoknak.

## Hogyan működik a kompakt mód – mélyebb betekintés

A kompakt mód a szimbólum **csonkításával** működik az utolsó adat sor után. A könyvtár meghatározza a minimális sorok számát, amely a terhelés tárolásához szükséges, és eldobja az üres kitöltő sorokat. Ez csökkenti a teljes magasságot, ami különösen hasznos a mobil jegyértékesítésnél, ahol a képernyő hely korlátozott.

> **Pro tipp:** Amikor engedélyezi a `Truncate` beállítást, mindig tesztelje a vonalkódot a cél szkennerrel. Egyes régi szkennerek a teljes méretű szimbólust várják, és elutasíthatják a csonkított változatokat. A modern szkennerek azonban problémamentesen kezelik a kompakt PDF417-et.

## Oszlopszám dinamikus kiszámítása

Ha olyan vonalkódra van szüksége, amely egy adott szélességbe illeszkedik, számítsa ki az oszlopszámot a kívánt modulméret alapján:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

A futás közbeni oszlopszám módosítása lehetővé teszi, hogy olyan vonalkódokat generáljon, amelyek különböző címkeméretekhez vagy UI komponensekhez alkalmazkodnak.

## Várt kimenet

A program futtatása létrehoz egy **CompactPdf417.png** nevű fájlt a projekt mappájában. A kép hasonló az alábbi ábrához:

![Kompakt PDF417 vonalkód PNG képként megjelenítve](https://example.com/placeholder.png){: .center-image alt="Kompakt PDF417 vonalkód PNG képként megjelenítve"}

A vonalkód a `"Åspóse.Barcóde©"` Unicode karakterláncot tartalmazza, és kompakt módban van megjelenítve, így kevesebb sort foglal el, mint egy szabványos PDF417 szimbólum.

## Gyakori hibák és elkerülésük módja

1. **Unicode karakterek nem jelennek meg** – Győződjön meg arról, hogy a forrás karakterlánc UTF‑8 kódolású. A `BarcodeGenerator` konstruktor ezt automatikusan kezeli, de ha fájlból olvas, nyissa meg `Encoding.UTF8`‑vel.  
2. **X‑dimenzió túl kicsi** – Az `1` pixel alatti értékek elmosódott kimenetet eredményezhetnek nagy felbontású nyomtatókon. Maradjon `1` px vagy nagyobb értéknél.  
3. **Szkenner inkompatibilitás a kompakt móddal** – Tesztelje a tényleges hardverrel. Ha egy szkenner hibát jelez, állítsa `Truncate = false` értékre tartalékmegoldásként.  
4. **Fájl‑útvonal problémák** – Használjon abszolút útvonalat vagy `Path.Combine(Environment.CurrentDirectory, "output.png")`‑t a jogosultsági hibák elkerülése érdekében.

## Teljes forráskód összefoglaló



## Mit érdemes még megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [PDF417 vonalkódok generálása Aspose.BarCode segítségével .NET‑hez – Kompakt PDF417 kódolás](/barcode/english/net/compact-pdf417-encoding/)
- [PDF417 vonalkód generálása PNG‑ként C#‑ban – lépésről‑lépésre útmutató](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Hogyan generáljunk micro PDF417 vonalkódot C#‑ban – lépésről‑lépésre útmutató](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)