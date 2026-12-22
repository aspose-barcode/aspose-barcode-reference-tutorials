---
category: general
date: 2026-12-22
description: Hogyan generáljunk vonalkód képet az Aspose.BarCode for .NET használatával.
  Tanulja meg, hogyan hozzon létre PDF417 vonalkódot MacroPdf417 mezőkkel, és mentse
  PNG formátumban.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: hu
lastmod: 2026-12-22
og_description: Hogyan generáljunk vonalkód képet, és hozzunk létre MacroPdf417 PNG-t
  az Aspose.BarCode for .NET segítségével. Kövesse ezt a teljes, lépésről‑lépésre
  útmutatót.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Hogyan generáljunk vonalkód képet az Aspose.BarCode segítségével – C# útmutató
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
title: Hogyan generáljunk vonalkód képet az Aspose.BarCode segítségével C#-ban
url: /hu/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan generáljunk vonalkód képet az Aspose.BarCode használatával C#-ban

Ha **hogyan generáljunk vonalkód képet** kell egy dokumentum‑automatizálási munkafolyamathoz, ez az útmutató pontos lépéseket mutat. Emellett megtanulja, **hogyan hozzunk létre pdf417 vonalkód** adatot, amely megfelel a MacroPdf417 specifikációnak, mindezt egyetlen, önálló C# programmal.

Vonalkód kép generálása gyakori követelmény, amikor szállítási címkéket, készletkezelő rendszereket vagy biztonságos dokumentumokat készít. A tutorial végére egy futtatható konzolalkalmazást kap, amely PNG fájlt állít elő, benne egy teljesen konfigurált MacroPdf417 szimbólummal.

## Előfeltételek

* .NET 6.0 SDK vagy újabb telepítve  
* Visual Studio 2022 (vagy bármely .NET-et támogató IDE)  
* Aktív licenc a **Aspose.BarCode for .NET**-hez (egy ingyenes próba verzió fejlesztéshez is működik)

Adja hozzá az Aspose.BarCode NuGet csomagot a projektjéhez:

```bash
dotnet add package Aspose.BarCode
```

A csomag biztosítja a `BarcodeGenerator` osztályt, amelyet a tutorial során használunk.

## A MacroPdf417 áttekintése

A MacroPdf417 a szabványos PDF417 2‑D vonalkód kiterjesztése. Lehetővé teszi, hogy egy nagy adatcsomagot több vonalkód szimbólumra bontson, majd később újra összeállítsa őket. A beállított makró mezők—fájlazonosító, szegmensazonosító, összes szegmens száma stb.—lehetővé teszik a szkenner számára, hogy felismerje a szimbólumok közötti kapcsolatot.

Az Aspose.BarCode ezeket a mezőket a `Parameters.Barcode.Pdf417` tulajdonságcsoporton keresztül teszi elérhetővé, így csak értékeket kell hozzárendelni; a könyvtár kezeli a kódolást és az ellenőrzőösszeg számítását.

## 1. lépés: Hogyan generáljunk vonalkód képet – a generátor létrehozása

Az első lépés egy `BarcodeGenerator` példány létrehozása a **MacroPdf417** szimbólumhoz, és a kódolni kívánt szöveg megadása. A szöveg tartalmazhat Unicode karaktereket, amelyeket a könyvtár alapból támogat.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Miért fontos:** A generátor helyes `EncodeTypes` paraméterrel való példányosítása azt mondja a motornak, hogy az adatot MacroPdf417 szimbólumként kezelje. A Unicode karakterlánc azt mutatja, hogy a könyvtár képes a nem‑ASCII karakterek kezelésére további lépések nélkül.

## 2. lépés: Hogyan generáljunk vonalkód képet – az alap megjelenés meghatározása

Egy olvasható vonalkód megfelelő modulmérettel és oszlopszámmal rendelkezik. Az `XDimension` tulajdonság szabályozza egyetlen modul (a legkisebb vonal vagy szóköz) szélességét. A `Columns` módosítása befolyásolja az általános alakot és az adatkapacitást.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tipp:** A 2 pont `XDimension` jól működik a képernyőn megjelenő PNG-khez. Növelje az értéket nagy felbontású nyomtatási kimenethez.

## 3. lépés: Hogyan hozzunk létre pdf417 vonalkódot – MacroPdf417 specifikus mezők beállítása

A MacroPdf417 több segédmezőt igényel. Ezek a mezők egy szabályos PDF417 esetén opcionálisak, de kötelezőek egy makró‑engedélyezett szimbólumnál, ha adatot több vonalkódra szeretne bontani.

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

> **Miért fontos minden mező:**  
> * `MacroPdf417FileID` egyedileg azonosítja az egész adatkészletet az összes szegmens között.  
> * `MacroPdf417SegmentID` megmondja a dekódernek, hogy a sorozat melyik részét képviseli ez a szimbólum.  
> * `MacroPdf417SegmentsCount` jelzi a szkennernek, mikor gyűjtötte össze a teljes készletet.  
> * `MacroPdf417Checksum` hibadetektálási képességet ad, ami különösen nagy fájloknál hasznos.

Ha kihagyja ezeket a mezőket, a generált vonalkód továbbra is érvényes PDF417 lesz, de a kompatibilis olvasók nem fogják makró szimbólumként felismerni.

## 4. lépés: Hogyan generáljunk vonalkód képet – PNG fájl mentése

Végül írja a vonalkódot egy képfájlba. Az Aspose.BarCode támogatja a PNG, JPEG, BMP, GIF és TIFF formátumokat. A PNG veszteségmentes és ideális a további feldolgozáshoz.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Az eredményül kapott fájl, **MacroPdf417.png**, egy tiszta, nagy kontrasztú MacroPdf417 szimbólumot tartalmaz, amely készen áll a nyomtatásra vagy PDF-ekbe ágyazásra.

## Teljes, futtatható példa

Másolja az alábbi kódot egy új konzolprojektbe (`dotnet new console`), és futtassa. A program a projekt kimeneti mappájában hozza létre a PNG-t.



## Mit érdemes következőként megtanulni?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket saját projektjeiben.

- [Hogyan generáljunk PDF417 vonalkód képet az Aspose.BarCode használatával .NET-ben](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Hogyan generáljunk vonalkód képet MacroPdf417 használatával C#-ban](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Hogyan hozzunk létre micro pdf417 vonalkódot és generáljunk PNG-t C#-ban](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}