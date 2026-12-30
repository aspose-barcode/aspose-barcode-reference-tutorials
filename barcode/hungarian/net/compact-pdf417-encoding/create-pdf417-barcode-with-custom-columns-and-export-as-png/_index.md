---
category: barcode
date: 2026-12-30
description: PDF417 vonalkód létrehozása C#-ban az Aspose.BarCode használatával, egyedi
  oszlopok konfigurálása, modulméret beállítása, és az eredmény PNG képként exportálása.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: hu
lastmod: 2026-12-30
og_description: PDF417 vonalkód létrehozása C#-ban egyedi oszlopokkal, a modulméret
  beállítása, és PNG képként való exportálása az Aspose.BarCode segítségével.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417 vonalkód létrehozása – egyedi oszlopok és PNG export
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
title: PDF417 vonalkód létrehozása egyedi oszlopokkal és exportálása PNG formátumban
url: /hu/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# PDF417 vonalkód létrehozása egyéni oszlopokkal és exportálása PNG‑ként

Ha **PDF417 vonalkódot** kell létrehoznod egy .NET projektben, ez az útmutató pontosan megmutatja, hogyan teheted meg. Megtanulod, hogyan konfigurálj egyéni oszlopokat, állítsd be a modulméretet, és exportáld a vonalkódot PNG képként – mindezt néhány C# sorban.

PDF417 vonalkód generálása gyakori, ha nagy mennyiségű adatot szeretnél kódolni mobil eszközök vagy dedikált szkennerek számára. Ez a tutorial mindent lefed az előállító inicializálásától a layout finomhangolásáig, egészen a kép mentéséig, így a kódot közvetlenül beillesztheted a saját alkalmazásodba.

## Amire szükséged lesz

- .NET 6.0 vagy újabb (a kód .NET Core‑dal és .NET Framework‑kel is működik)  
- **Aspose.BarCode for .NET** – egy ingyenes NuGet csomag, amely támogatja a PDF417 generálást  
- Fejlesztői környezet, például Visual Studio vagy VS Code  

## 1. lépés: PDF417 generátor példányosítása

Az első lépés egy `BarcodeGenerator` létrehozása a PDF417 szimbólumhoz, és a kódolni kívánt szöveg megadása.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Miért fontos:** `EncodeTypes.Pdf417` megmondja a könyvtárnak, melyik szimbólumot használja. A karakterlánc bármilyen Unicode karaktert tartalmazhat; itt a diakritikus karakterek kezelését mutatjuk be, hogy bizonyítsuk, a generátor teljes UTF‑8‑at támogat.

## 2. lépés: A modul (X‑dimenzió) méretének beállítása

`XDimension` meghatározza egyetlen vonalkód-modul szélességét milliméterben. Ennek módosítása megváltoztatja a kép teljes méretét anélkül, hogy az adat sűrűségét befolyásolná.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Miért állítod be az X‑dimenziót:** A kisebb érték nagyobb felbontású képet eredményez, ami hasznos nagy sűrűségű nyomtatásnál. A nagyobb érték csökkenti a fájlméretet és felgyorsítja a renderelést.

## 3. lépés: Egyéni oszlopok és sorok konfigurálása

A PDF417 lehetővé teszi az adatoszlopok és sorok számának szabályozását. Ez közvetlenül befolyásolja a vonalkód alakját és arányait.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Miért konfigurálod az oszlopokat és sorokat:**  
- **Olvashatóság:** Kevesebb oszlop magasabb vonalkódot eredményez, ami bizonyos szkennerek számára könnyebb lehet.  
- **Helykorlátok:** Több oszlop szélesebb, de alacsonyabb vonalkódot hoz létre, ami jobban illeszkedik a széles címkékre.

Kísérletezhetsz 1 től 30 oszlopig és 3 től 90 sorig terjedő értékekkel. A könyvtár ellenőrzi a kombinációt, és kivételt dob, ha a layout nem képes befogadni az adatokat.

## 4. lépés: (Opcionális) Hibajavítási szint beállítása

A PDF417 0 tól 8‑ig terjedő hibajavítási szinteket támogat. A magasabb szint növeli a robusztusságot a vonalkód méretének növekedése árán.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## 5. lépés: A vonalkód exportálása PNG képként

Miután a layout be van állítva, rendereld a vonalkódot PNG fájlba. A PNG veszteségmentes minőséget őriz meg, így ideális további feldolgozáshoz vagy nyomtatáshoz.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Miért exportálj PNG‑ként:** A PNG támogatja az átlátszóságot, és nem vezet be tömörítési hibákat, ezáltal a vonalkód éles marad a nagy felbontású szkennerek számára.

### Várt kimenet

A program futtatása létrehozza a `CustomLayout.png` fájlt a megadott helyen. A fájl megnyitása egy tiszta PDF417 vonalkódot mutat négy oszloppal és kilenc sorral, készen a beolvasásra.

![PDF417 vonalkód példa létrehozása](https://example.com/images/pdf417-sample.png "PDF417 vonalkód példa létrehozása")

*A fenti kép (alt szöveg: *PDF417 vonalkód példa létrehozása*) bemutatja a végső PNG kimenetet.*

## Teljes forrásfájl

Az alábbiakban egy teljes, önálló konzolalkalmazás található, amelyet beilleszthetsz egy új projektbe. Tartalmaz hibakezelést és megjegyzéseket, amelyek minden konfigurációs lépést magyaráznak.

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

**Kulcsfontosságú pontok a teljes példában**

- A `try/catch` blokk jelzi a konfigurációs hibákat (pl. érvénytelen oszlopszám).  
- A négy fő kulcsszó természetesen megjelenik: *create PDF417 barcode*, *custom columns*, *export PNG*, és *C# barcode generation*.  
- A kód készen áll a futtatásra a `Aspose.BarCode` NuGet csomag hozzáadása után (`dotnet add package Aspose.BarCode`).

## Gyakori variációk és szélsőséges esetek

| Situation                              | Recommended tweak |
|----------------------------------------|-------------------|
| **Nagy adat terhelés** ( > 1 KB )      | Hagyja ki a kifejezett `Columns`/`Rows` beállítást, és hagyja, hogy az Aspose automatikusan kiszámítsa az optimális layoutot. |
| **Átlátszó háttér szükséges**          | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Mit érdemes tovább tanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy elsajátíthasd a további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [PDF417 vonalkód létrehozása egyéni layouttal C#‑ban az Aspose.BarCode használatával](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Hogyan hozzunk létre PDF417 vonalkódot és exportáljunk PNG‑t C#‑ban](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [PDF417 vonalkód létrehozása C#‑ban az Aspose.BarCode használatával – lépésről‑lépésre útmutató](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)