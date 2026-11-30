---
category: general
date: 2026-11-30
description: QR vonalkód létrehozása C#-ban és mentése PNG képként. Tanulja meg, hogyan
  generáljon QR-kódot, mikro QR-t, és hogyan hozhat létre QR képet az Aspose.BarCode
  segítségével.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: hu
lastmod: 2026-11-30
og_description: QR-kód létrehozása C#‑ban és PNG képként mentése. Kövesd ezt a lépésről‑lépésre
  útmutatót, hogy megtanuld, hogyan generálj QR‑kódot, mikro QR‑t, és QR‑képet.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Hogyan készítsünk QR-kódot, és exportáljuk PNG képként
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Hogyan készítsünk QR‑kódot, és exportáljuk PNG képként
url: /hu/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan hozzunk létre QR vonalkódot, és exportáljuk PNG képként

Ha .NET alkalmazásban **QR vonalkódot** kell **létrehoznod**, ez az útmutató pontosan megmutatja, **hogyan generálj QR** kódokat, hogyan konfigurálj egy **Micro QR** verziót, és hogyan **hozz létre QR képfájlokat**, amelyeket jelentésekben, mobilalkalmazásokban vagy nyomtatott anyagokban lehet használni. A megoldás a legújabb Aspose.BarCode for .NET (v23.9) verzióval működik, és csak néhány C# sorra van szükség.

A tutorial végére egy azonnal használható PNG fájlt kapsz, amely egy Micro QR (M4) kódot tartalmaz a “ASPOSE” szöveggel. Ugyanez a megközelítés bármely karakterláncra, bármely QR verzióra és bármely támogatott képfájlformátumra alkalmazható.

## Előfeltételek

| Helyzet | Ok |
|-------------|--------|
| .NET 6.0 SDK vagy újabb | Biztosítja a futtatókörnyezetet a C# projektekhez. |
| Visual Studio 2022 (vagy bármely IDE, amely támogatja a .NET-et) | Megkönnyíti a projekt létrehozását és a hibakeresést. |
| Aspose.BarCode for .NET NuGet csomag | Biztosítja a példában használt `BarcodeGenerator` osztályt. |
| Írási jogosultság a célmappához | Szükséges a `qrGenerator.Save(...)` sikeres végrehajtásához. |

A NuGet csomagot a következő CLI parancs segítségével adhatod hozzá:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Ha CI/CD csővezetékben dolgozol, rögzítsd a csomag verzióját, hogy elkerüld a váratlan törő változásokat.

## 1. lépés: A QR vonalkód generátor inicializálása

Az első sor létrehoz egy `BarcodeGenerator` példányt, amely tudja, hogy QR kódot (`EncodeTypes.QR`) kell előállítania, és hogy a kódolt adat a `"ASPOSE"` karakterlánc.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Miért fontos:**  
`EncodeTypes.QR` azt mondja a könyvtárnak, hogy a QR szimbólumot használja. Ha ezt az argumentumot kihagynád, a generátor az alapértelmezett (Code128) szimbólumra térne vissza, és a kapott kép nem lenne beolvasható QR kódként.

## 2. lépés: A modulméret (pixel méret) meghatározása

Egy QR kód négyzetes modulokból áll. Az `XDimension` tulajdonság szabályozza, hány pixel foglal el egy modul. `4`-re állítva 4 × 4 pixel méretű modult kapunk, ami egyensúlyt teremt a képernyőn való olvashatóság és a fájlméret között.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Miért fontos:**  
Ha a modulméret túl kicsi (pl. 1 pixel), a kód olvashatatlanná válhat alacsony felbontású kijelzőkön. Ezzel szemben egy nagyon nagy modul (pl. 10 pixel) feleslegesen megnöveli a képméretet anélkül, hogy gyakorlati előnyt nyújtana.

## 3. lépés: Válaszd ki a szükséges Micro QR verziót

A Micro QR kódok négy verzióban (M1‑M4) érhetők el. Az M4 verzió legfeljebb 35 numerikus vagy 21 alfanumerikus karaktert tud tárolni, így ideális rövid azonosítókhoz. A következő sor kényszeríti a generátort, hogy **Micro QR M4 verziót** használjon.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Miért fontos:**  
Ha a verziót nem állítod be kifejezetten, a könyvtár a legkisebb, az adatot befogadó verziót választja. Determinisztikus elrendezésekhez – különösen ha egy ismert modul számra van szükség más grafikákkal való igazításhoz – a `VersionM4` megadása minden alkalommal garantálja ugyanazokat a méreteket.

## 4. lépés: A vonalkód mentése PNG képként

Az utolsó lépés a generált QR kód lemezre írása. A PNG veszteségmentes, így megőrzi a tiszta éleket, amelyek a megbízható beolvasáshoz szükségesek.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Fontos:** Cseréld le a `YOUR_DIRECTORY`-t egy olyan abszolút vagy relatív útvonalra, amely létezik azon a gépen, ahol a kód fut. A `Save` metódus `DirectoryNotFoundException` kivételt dob, ha a mappa nem létezik.

### Várt kimenet

A program futtatása után a célmappában egy **QRVersionM4.png** nevű fájlt találsz. Bármely képnézőben megnyitva egy tiszta Micro QR (M4) kódot látsz, amely a “ASPOSE” szót kódolja. A képet okostelefonos QR olvasóval beolvasva ugyanaz a szöveg jelenik meg.

![Az Aspose.BarCode által generált QR kód, amely a “ASPOSE” szöveget mutatja. A kép PNG fájlként van mentve.](/images/qr-version-m4.png){: .center width="250"}

*Kép alt szöveg (SEO és hozzáférhetőség céljából):* **Az Aspose.BarCode által generált QR vonalkód, amely bemutatja, hogyan hozhatsz létre QR vonalkódot és mentheted PNG képként**.

## Teljes, futtatható példa

Az alábbi önálló konzolalkalmazás egyesíti a négy lépést. Másold a kódot egy új `Program.cs` fájlba, állítsd vissza a NuGet csomagokat, és futtasd.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**A teljes példa magyarázata**

* A `using` utasítások importálják az Aspose.BarCode névteret.
* Minden konfiguráció a `Parameters` tulajdonságon keresztül történik, amely a vonalkód‑specifikus beállításokat csoportosítja.
* A `Save` metódus két argumentumot kap: a fájlnevet (úttal együtt) és a kívánt képfájlformátumot (`BarCodeImageFormat.Png`).

A program futtatása a következőt írja ki:

```
QR barcode saved to QRVersionM4.png
```

és a képfájlt az exe fájl ugyanabban a mappájában hozza létre.

## Gyakori változatok kezelése

| Helyzet | Mit kell módosítani | Ok |
|-----------|----------------|--------|
| **Eltérő adat** | Cseréld le a `"ASPOSE"`-t bármely UTF‑8 karakterláncra (pl. `"https://example.com"`). | A QR kódok URL-eket, névjegy-információkat vagy bármely rövid szöveget kódolhatnak. |
| **Nagyobb QR verzió** | Állítsd be `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (vagy bármely nem Micro verziót). | Szükséges, ha az adat meghaladja a Micro QR kapacitását. |
| **Magasabb felbontás** | Növeld a `XDimension.Pixels` értékét `6` vagy `8`-ra. | Hasznos nagy felületekre történő nyomtatáskor, ahol minden modulnak jól láthatónak kell lennie. |
| **Eltérő képfájlformátum** | Használd a `BarCodeImageFormat.Jpeg` vagy `BarCodeImageFormat.Bmp` értéket. | A JPEG csökkenti a fájlméretet webes használathoz, a BMP szükséges lehet régi rendszerekhez. |
| **Átlátszó háttér** | Állítsd be `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Lehetővé teszi, hogy a QR kód színes UI elemek fölé kerüljön fehér doboz nélkül. |

### Szélsőséges esetek figyelembevétele

* **Könyvtár jogosultságok:** Ha az alkalmazás korlátozott szolgáltatási fiók alatt fut, győződj meg róla, hogy a célmappa írási jogosultságot biztosít.
* **Unicode karakterek:** Az Aspose.BarCode támogatja az UTF‑8-at, de néhány régebbi olvasó nem kezeli megfelelően bizonyos írásrendszereket. Teszteld a célzott olvasó hardverrel.
* **Verzió automatikus kiválasztása:** Ha kihagyod a `QrVersion` beállítást, a könyvtár a legkisebb megfelelő verziót választja. Ez dinamikus adatoknál kényelmes, de a végső képméret előre nem látható.

## Legjobb gyakorlatok a produkciós kódhoz

1. **Érvényesítsd a bemeneti hosszúságot** a generátorhoz való hozzárendelés előtt. Ha a karakterlánc meghaladja a választott verzió kapacitását, a könyvtár kivételt dob.
2. **Tedd a generálást egy `try/catch` blokkba**, hogy érthető hibákat (pl. memóriahiány, érvénytelen útvonal) kapj.
3. **Cache-eld a generátort**, ha sok QR kódot kell előállítanod ugyanazzal a beállítással; csak a payload karakterláncot kell módosítani.
4. **A generátor használata után szabadítsd fel** (implementálja az `IDisposable`-t), hogy felszabadítsd a natív erőforrásokat:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Következtetés

Most már tudod, hogyan **hozz létre QR vonalkódot**, szabályozd a méretét, válaszd ki a **Micro QR** verziót, és **hozz létre QR képfájlokat** C#-ban. A négy lépés – inicializálás, modulméret beállítása, verzió kiválasztása és mentés – követésével QR kódokat ágyazhatsz be bárhová, ahol az alkalmazásodnak szüksége van rá, legyen szó e‑mail mellékletekről vagy képernyőre vetített rétegekről.

Ezután fedezd fel a kapcsolódó témákat, például **hogyan generálj QR** kódokat különböző hibajavítási szintekkel, logók beágyazásával a QR szimbólumokba, vagy QR képek tömeges generálását CSV listából. Mindegyik a itt bemutatott alapokra épül, és ugyanazzal az Aspose.BarCode API-val valósítható meg.

Nyugodtan kísérletezz nagyobb modulokkal, alternatív formátumokkal vagy dinamikus adatforrásokkal. Ha kérdéseid merülnek fel, az Aspose.BarCode dokumentáció és a közösségi fórumok részletes példákat és hibaelhárítási tippeket kínálnak. Boldog kódolást!

## Mit érdemes következőként megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Hogyan hozzunk létre vonalkód képet az Aspose.Barcode segítségével – lépésről‑lépésre útmutató](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Vonalkód kép létrehozása és PNG formátumban mentése C#-ban az Aspose.BarCode segítségével](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Hogyan hozzunk létre micro pdf417 vonalkódot és generáljunk PNG-t C#-ban](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}