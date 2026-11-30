---
category: general
date: 2026-11-30
description: QR-kép mentése C#-ban QR mód beállításával, a vonalkód testreszabásával
  és egy kiterjesztett QR-kód létrehozásával UTF‑8 szöveggel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: hu
lastmod: 2026-11-30
og_description: QR-kép mentése C#-ban a QR mód beállításával, a vonalkód testreszabásával
  és UTF‑8 szöveg hozzáadásával egy kibővített QR-kód létrehozásához.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: QR kép mentése egyéni móddal C#‑ban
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
title: QR-kép mentése egyéni móddal és kiterjesztett szöveggel C#-ban
url: /hu/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR kép mentése egyéni móddal és kiterjesztett szöveggel C#-ban

Ha **QR képet szeretne menteni** miközben a kódolási módot is szabályozza, ez az útmutató pontosan megmutatja, hogyan teheti meg. Megtanulja, hogyan állítsa be a QR módot, testreszabja a vonalkód megjelenését, és hogyan hozza létre a kiterjesztett QR kódot, amely több karakterkészletet kever – beleértve az UTF‑8 szöveget is.

Különböző kódolásokat tartalmazó QR kód generálása akkor hasznos, ha egyetlen szimbólumban szeretne többnyelvű adatot elhelyezni. Az alábbi példa az Aspose.BarCode for .NET könyvtárat használja, de a koncepciók bármely, kiterjesztett szöveget támogató QR‑generáló API-ra alkalmazhatók.

## QR kép mentése – lépésről‑lépésre útmutató

Az alábbi szakaszok végigvezetik a szükséges műveleteken. Minden kódrészlet teljes és azonnal futtatható.

### Előfeltételek

- .NET 6.0 vagy újabb (a minta .NET 6-ra céloz)
- Aspose.BarCode for .NET NuGet csomag (`Install-Package Aspose.BarCode`)
- A kedvenc IDE vagy szerkesztője (Visual Studio, VS Code, Rider, stb.)

### Teljes forráskód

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

**A program működése**

1. **Kiterjesztett QR kódszöveg építő létrehozása** – a `QrExtCodetextBuilder` lehetővé teszi több ECI (Extended Channel Interpretation) szegmens összefűzését.
2. **ECI‑k hozzáadása** a Windows‑1251, UTF‑8 és UTF‑16BE kódolásokhoz, bemutatva, **hogyan adjon hozzá UTF8** szöveget más kódolások mellé.
3. **Egyszerű szöveg hozzáfűzése** (`"!!!"`), amelyhez nem szükséges ECI jelölő.
4. **`BarcodeGenerator` példányosítása** a `EncodeTypes.QR` típussal és az összefűzött kódszöveggel.
5. **A QR kódolási mód beállítása** `ExtendedCodetext`‑re, megválaszolva a **hogyan állítsuk be a QR módot** kérdést.
6. **A vonalkód testreszabása** – pixelméret és emberi olvasásra szánt megjelenő szöveg illusztrálja, **hogyan testreszabjuk a QR‑t**.
7. **A QR kép mentése** PNG fájlként, ezzel teljesítve a **QR kép mentése** fő célját.

### Hogyan állítsuk be a QR módot kiterjesztett kódszöveghez

A QR specifikáció több kódolási módot definiál (Numeric, Alphanumeric, Byte, Kanji). Ha karakterkészleteket kell keverni, engedélyezni kell a **ExtendedCodetext** módot:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Ennek a tulajdonságnak a beállítása azt mondja a generátornak, hogy vegye figyelembe az `QrExtCodetextBuilder`‑rel hozzáadott ECI jelölőket. Mód nélkül a könyvtár a teljes karakterláncot egyetlen bájtsorozatként kezeli, és elveszíti a kívánt többnyelvű elrendezést.

### Hogyan testreszabjuk a QR megjelenését

A QR kód testreszabása több, mint a méret módosítása. Szabályozhatja:

| Tulajdonság                              | Hatás |
|------------------------------------------|-------|
| `XDimension.Pixels`                      | Egy QR modul (pixel) szélessége |
| `CodeTextParameters.TwoDDisplayText`    | A QR szimbólum alatti szöveg |
| `BarCodeColor` (opcionális)             | A vonalak előtérszíne |
| `BackgroundColor` (opcionális)          | Háttérszín |

Példa a kódból:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Ezek a beállítások olyan QR kódot eredményeznek, amely egyszerre olvasható és vizuálisan illeszkedik a felhasználói felülethez.

### Kiterjesztett QR kód létrehozása több kódolással

A `QrExtCodetextBuilder` elrejti az alacsony szintű ECI szintaxist. Minden `AddECICodetext` hívás egy szegmenst hoz létre:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – hasznos cirill írásmódokhoz.
- **UTF‑8** – a legtöbb modern nyelvet lefedi, ezért gyakran kérdezik, **hogyan adjon hozzá UTF8**.
- **UTF‑16BE** – bizonyos kelet‑ázsiai karakterekhez szükséges.

Amikor a `GetExtendedCodetext()` metódust meghívják, az építő egyetlen karakterláncot ad vissza, amely a megfelelő ECI jelölőket tartalmazza. A QR generátor ezután minden szegmenst pontosan úgy ágyaz be, ahogy definiálta.

### Hogyan adjunk UTF‑8 szöveget egy QR kódhoz

Az UTF‑8 hozzáadása egyetlen sorban történik:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Mivel a QR generátor már **ExtendedCodetext** módban van, az UTF‑8 szegmens a megfelelő ECI azonosítóval (26) lesz kódolva. Ez biztosítja, hogy az ECI‑t értő szkennerek helyesen dekódolják a szöveget.

### Ellenőrzés, hogy a kép mentésre került-e

A program futtatása után a végrehajtási könyvtárban meg kell jelennie a `QrEncodeModeExtendedCodetext.png` nevű fájlnak. A fájl megnyitása egy QR szimbólumot mutat, amely három különálló szövegrészt tartalmaz. A kód modern QR olvasóval történő beolvasása a következőt jeleníti meg:

```
Aspose
常に先
を行く!!!
```

Ha a fájl hiányzik, ellenőrizze, hogy az alkalmazásnak van‑e írási joga a célmappához.

## Gyakori buktatók és profi tippek

- **Ne felejtse el beállítani a `QrEncodeMode`‑t** – enélkül az ECI jelölők figyelmen kívül maradnak, és a QR egyszerű bájtfolyammá válik.
- **A pixelméret számít** – 2 px alatti érték a szimbólumot olvashatatlanná teheti alacsony felbontású kijelzőkön.
- **UTF‑8 vs UTF‑16** – válassza az UTF‑8‑at, hacsak nincs speciális igénye az UTF‑16‑ra, mivel az UTF‑8 kisebb QR szimbólumot eredményez.
- **Tesztelés** – mindig tesztelje a generált QR kódot legalább két különböző szkenner alkalmazással (pl. Android Kamera, ZXing), hogy megbizonyosodjon az ECI szegmensek helyes értelmezéséről.

## Összegzés

Most már tudja, hogyan **mentse el a QR képet** miközben szabályozza a QR módot, testreszabja a vizuális tulajdonságokat, és **kiterjesztett QR kódot** hoz létre, amely több karakterkódolást kever – beleértve a **hogyan adjon hozzá UTF8** szöveget is. A teljes példakód minden lépést bemutat, a kiterjesztett kódszöveg építésétől a végső PNG fájl mentéséig.

Innen tovább felfedezhet:

- Hibajavítási szintek hozzáadása (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Logók vagy képek beágyazása a QR szimbólumba
- Más 2‑D vonalkódok (DataMatrix, Aztec) generálása hasonló kiterjesztett‑szöveg technikákkal

Kísérletezzen különböző ECI‑kkel, modulméretekkel és színekkel, hogy a saját alkalmazása márkájához illeszkedjen. Boldog kódolást!

## Mihez érdemes még tanulni?

Az alábbi oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan mentse el a vonalkódot képként – teljes C# útmutató](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Vonalkód kép létrehozása és PNG formátumban mentése C#-ban az Aspose.BarCode használatával](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Hogyan generáljon QR kód képet Pythonban az Aspose.Barcode segítségével – Teljes útmutató](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}