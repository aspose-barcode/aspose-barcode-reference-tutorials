---
category: general
date: 2026-12-30
description: Dekódolja a makró PDF417 vonalkódot C# vonalkódolvasó példával, amely
  megmutatja, hogyan lehet kinyerni az összes Makró PDF417 mezőt egy képről.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: hu
lastmod: 2026-12-30
og_description: Dekódolja a macro PDF417 vonalkódot egy C# vonalkódolvasó példával.
  Kövesse a lépésről‑lépésre útmutatót, hogy az összes Macro PDF417 metaadatot kiolvassa
  egy képből.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Macro PDF417 vonalkód dekódolása C#-val – teljes olvasó példa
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
title: Macro PDF417 vonalkód dekódolása C# vonalkódolvasó példával
url: /hu/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Macro PDF417 vonalkód dekódolása C# vonalkódolvasó példával

Ha **macro PDF417 vonalkódot** kell dekódolnia egy .NET alkalmazásban, ez a bemutató egy teljes, azonnal futtatható C# vonalkódolvasó példát mutat be. Megmutatja, hogyan konfigurálja az olvasót, hogyan iterál a felismert szimbólumokon, és hogyan nyeri ki minden kiterjesztett Macro PDF417 tulajdonságot, például a fájlazonosítót, szegmensazonosítót, ellenőrzőösszeget és időbélyeget.

A macro‑PDF417 adatok olvasása gyakori szállítási címkék, beszállókártyák vagy bármely olyan dokumentum beolvasásakor, amely nagy mennyiségű adatot több szimbólumra oszt. Ez az útmutató a teljes munkafolyamatot lefedi, így beépítheti a megoldást egy értékesítési pont rendszerbe, egy mobil beolvasó alkalmazásba vagy egy háttériroda kötegelt feldolgozóba.

![Decode macro PDF417 barcode process in C#](placeholder.png "Decode macro PDF417 barcode process in C#")

## Előkövetelmények

Mielőtt elkezdené, győződjön meg róla, hogy rendelkezik:

* .NET 6.0 SDK vagy újabb (a kód .NET Framework 4.7+‑vel is működik)
* C# IDE (Visual Studio, Rider vagy VS Code a C# kiegészítővel)
* A **GroupDocs.Barcode** NuGet csomag, amely biztosítja a `BarCodeReader`, `DecodeType` és az `Extended.Pdf417` tulajdonságcsoportot
* Egy képfájl, amely Macro PDF417 vonalkódot tartalmaz (a példa a `ExtPDF417Meta.png` fájlt használja)

> **Pro tip:** Ha nincs mintaképe, generáljon egyet egy ingyenes online Macro PDF417 generátorral, és mentse PNG‑ként.

## 1. lépés: A vonalkódkönyvtár telepítése

Nyisson egy terminált a projekt mappájában, és futtassa:

```bash
dotnet add package GroupDocs.Barcode
```

A csomag hozzáadja a `BarCodeReader` osztályt, a `DecodeType` felsorolást és a `BarCodeResult` objektumot, amely elérhetővé teszi az `Extended.Pdf417` macro mezőket.

## 2. lépés: Új konzolprojekt létrehozása

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Ez létrehozza a `Program.cs` fájlt, ahová a bemutató kódot helyezi.

## 3. lépés: Képút megadása és az olvasó inicializálása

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

### Miért működik ez

* **`DecodeType.MacroPdf417`** azt mondja a könyvtárnak, hogy a macro változatot keresse, amely a szokásos PDF417 payloadon túl extra metaadatokat tartalmaz.  
* **`result.Extended.Pdf417`** elérhetővé teszi az ISO/IEC 15438 szabvány által definiált további mezőket a macro szimbólumokhoz. Ezek közvetlen elérése kiküszöböli a manuális feldolgozást.

## 4. lépés: A példa felépítése és futtatása

```bash
dotnet run
```

Az alábbihoz hasonló kimenetet kell látnia (az értékek a forrásképtől függenek):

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

A konzol kiírja a ember által olvasható payload‑et (`CodeText`) és minden **Macro PDF417 kiterjesztett tulajdonságot**. Most már tárolhatja ezeket az értékeket egy adatbázisban, ellenőrizheti az ellenőrzőösszeget, vagy újraösszeállíthatja a szétválasztott fájlokat.

## C# vonalkódolvasó példa: több szimbólum kezelése

Valós környezetben egyetlen kép több Macro PDF417 szimbólumot is tartalmazhat (például egy többoldalas dokumentum). Az ugyanaz a `foreach` ciklus már feldolgozza az egyes szimbólumokat, de előfordulhat, hogy a `MacroPdf417FileId` alapján szeretné csoportosítani őket az eredeti adat visszaállításához.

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

**Explanation**

* A szótár a szegmensazonosítót használja kulcsként, ezáltal garantálva a helyes sorrendet.  
* Az `OrderBy` biztosítja, hogy a szegmensek a vonalkód specifikációja által meghatározott sorrendben legyenek összefűzve.  
* Ez a minta a javasolt módja egy nagy üzenet újjáépítésének, amely több Macro PDF417 szimbólumra van osztva.

## Gyakori hibák és elkerülésük módja

| Probléma | Miért fordul elő | Megoldás |
|----------|------------------|----------|
| **Nincs eredmény** | A kép túl homályos, vagy a `DecodeType` `Pdf417`‑ra van állítva a `MacroPdf417` helyett. | Győződjön meg róla, hogy `DecodeType.MacroPdf417`‑et ad meg, és használjon nagy felbontású képet (≥300 dpi). |
| **A kiterjesztett tulajdonságok null értékűek** | A könyvtár verziója a macro‑specifikus kiterjesztések előtt készült. | Frissítse a legújabb GroupDocs.Barcode csomagra. |
| **Helytelen szegmens sorrend** | A `ReadBarCodes()` sorrendjére támaszkodik a szegmensazonosító helyett. | Használja a szegmensazonosítót (`MacroPdf417SegmentId`) a rendezéshez, ahogy fent látható. |
| **Ellenőrzőösszeg eltérés** | Sérült vonalkód vagy nem megfelelő hibajavítási szint. | Ellenőrizze a `MacroPdf417Checksum`‑et egy kiszámított ellenőrzőösszeggel; ha nem egyezik, kérjen újra beolvasott képet. |

## A példa kibővítése

Kombinálhatja a macro olvasót más dekódolási típusokkal egyetlen hívásban:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Ez akkor hasznos, ha egy címke QR‑kódot is tartalmaz a gyors URL‑hozzáféréshez, és egy Macro PDF417 blokkot a tömeges adatokhoz. Emellett bemutatja, hogyan **olvashat vonalkódot C#‑ban** több szimbólumtípuson keresztül anélkül, hogy külön olvasókat hozna létre.

## Conclusion

## What Should You Learn Next?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsen elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeiben.

- [c# vonalkódolvasó útmutató – Macro PDF417 vonalkódok lépésről lépésre olvasása a GroupDocs.Barcode használatával](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Vonalkód generálása C#-ban Macro PDF417‑vel – teljes példa](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Hogyan olvassunk macro PDF417 vonalkódot C#-ban az Aspose.BarCode segítségével](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)