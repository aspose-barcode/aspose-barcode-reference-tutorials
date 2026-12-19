---
date: 2026-12-19
description: Ismerje meg, hogyan hozhat létre QR code Java‑ban, és generálhat több
  barcode‑t egyetlen képen az Aspose.BarCode for Java segítségével. Tartalmaz setup,
  code, és troubleshooting.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Több barcode generálása egyetlen képen
og_description: Hozzon létre QR code Java‑t, és kombináljon több barcode típust egyetlen
  képen az Aspose.BarCode for Java segítségével. Ez a lépésről‑lépésre útmutató kódrészleteket,
  configuration tippeket és troubleshooting tanácsokat mutat a megbízható barcode
  generáláshoz.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: QR code létrehozása Java – több barcode generálása a képen
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: QR code létrehozása Java – több barcode generálása egy képen
url: /hu/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR kód létrehozása Java-ban – több vonalkód generálása egy képen

## Bevezetés

Ebben az útmutatóban megtanulja, **hogyan hozhat létre QR kódot Java-ban** és egyesíthet több különböző vonalkód típust egyetlen vásznon a **Aspose.BarCode for Java** használatával. Akár egy kompakt QR címkét, egy termék vonalkódot, vagy a 2‑D és lineáris szimbólumok keverékét igényli, ez az útmutató minden lépésen végigvezeti – a projekt beállításától a végső kombinált kép mentéséig –, így azonnal elkezdheti a vonalkód generálás integrálását Java alkalmazásaiba. A megközelítés Java 8 és újabb verziókon működik, és ugyanaz a kód újra felhasználható asztali, szerver vagy Android környezetben.

## Gyors válaszok
- **Melyik könyvtárat használjam?** Az Aspose.BarCode for Java a legteljesebb szimbólumkészletet biztosítja.  
- **Generálhatok különböző vonalkód típusokat együtt?** Igen, egyetlen vásznon keverhet CODE_39, QR, AZTEC és további típusokat.  
- **Szükségem van licencre a fejlesztéshez?** Egy ingyenes próba működik a teszteléshez; a gyártási környezethez kereskedelmi licenc szükséges.  
- **Melyik Java verzió támogatott?** A Java 8 és újabb verziók teljesen kompatibilisek.  
- **A kimeneti formátum konfigurálható?** A kombinált képet exportálhatja PNG, JPEG, BMP vagy TIFF formátumban.

## Mi a QR kód létrehozása Java-ban?

`create QR code java` a folyamat, amely egy szöveges karakterláncot két‑dimenziós mátrixszá alakít, amelyet okostelefonok vagy vonalkódolvasók képesek olvasni. Java-ban ez a mátrix képfájlként jelenik meg, amely megjeleníthető, nyomtatható vagy beágyazható más dokumentumokba. Az Aspose.BarCode for Java kezeli a kódolást, a hibajavítási szintet és a pixel renderelést, így nem kell alacsony szintű képműveletekkel foglalkoznia.

## Miért használja az Aspose.BarCode Java-t vonalkódok generálásához Java-ban?

Az Aspose.BarCode több mint 50 szimbólumot támogat – köztük QR, Data Matrix, Code 128, AZTEC és a hagyományos lineáris kódok – így egy sokoldalú Java vonalkód könyvtár. Antialiasinggel renderel képeket akár 1200 dpi felbontásig, és raster fájlokat generál akár 2000 × 2000 pixel méretben. A tisztán Java API bármely JVM-en fut, legyen az helyi szerver vagy felhőkonténer.

További előnyök a nagy felbontású kimenet, a kiterjedt testreszabási lehetőségek, valamint egy egyszerű API, amely minden főbb platformon működik.

## Előfeltételek

- Alapos Java alapismeretek.  
- JDK 8 vagy újabb telepítve és beállítva a `PATH` környezeti változóban.  
- Az Aspose.BarCode for Java JAR (letölthető a hivatalos Aspose.BarCode for Java letöltési oldalról).  
- IDE, például IntelliJ IDEA vagy Eclipse a minta szerkesztéséhez és futtatásához.  
- (Opcionális) Próba licencfájl, ha korlátozások nélkül szeretné kipróbálni a teljes funkciókészletet.

## Namespace-ek importálása

Az importálási utasítások az Aspose.BarCode osztályokat a látható tartományba hozzák, lehetővé téve, hogy teljesen kvalifikált nevek nélkül hivatkozzon rájuk.

- `BarcodeGenerator` a központi osztály, amely adatkarakterláncokból vonalkód képeket hoz létre.  
- `EncodeTypes` egy felsorolt típus, amely meghatározza, melyik vonalkód szimbólumot kell generálni.  
- `BarCodeImageFormat` definiálja a generált vonalkód kimeneti képformátumát.

## 1. lépés: a erőforrás könyvtár beállítása

A **resource directory** az a mappa a fájlrendszerén, ahová az összes generált vonalkód kép kerül. Egyszeri definiálása rendezetten tartja a projektet, és egyszerűvé teszi a régi fájlok törlését.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## 2. lépés: vonalkódok gyűjteményének létrehozása

A `HashMap<String, EncodeTypes>` tárolja minden vonalkód adatkarakterláncát a kívánt szimbólummal együtt. A `HashMap` egy Java gyűjtemény, amely kulcsokat értékekhez rendel. Ez a gyűjtemény hajtja a később következő generálási ciklust.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## 3. lépés: vonalkód képek generálása

A generálási ciklus végigiterál a `HashMap`-en, minden bejegyzéshez létrehoz egy `BarcodeGenerator`-t, és meghívja a `generateBarCodeImage()` metódust, hogy egy `BufferedImage` objektumot kapjon.

`BarcodeGenerator` az Aspose.BarCode for Java központi osztálya, amely adatkarakterláncokból vonalkód képeket hoz létre.

`BufferedImage` egy Java osztály, amely a memóriában lévő képet képviseli, és később egy másik vászonra rajzolható. Minden képet egy `ArrayList<BufferedImage>`-hez adunk hozzá a későbbi összerendezéshez. Az `ArrayList` egy dinamikusan méretezhető lista implementáció Java-ban.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## 4. lépés: kombinált kép létrehozása

Először az algoritmus kiszámítja az összes vonalkód kép **maximális szélességét** és a **teljes magasságot**, amely a képek függőleges egymásra helyezéséhez szükséges, opcionális távolsággal. Ezután létrehoz egy `BufferedImage`-et a meghatározott mérettel, és a `Graphics2D` objektum segítségével minden vonalkódot a vászonra rajzol.

A `Graphics2D` egy Java osztály, amely 2D renderelési képességeket biztosít alakzatok és képek rajzolásához. Egyetlen `Graphics2D` példány újrahasználatával minimalizálja az objektumok lefoglalását és javítja a teljesítményt, amikor tucatnyi vonalkódot dolgoz fel.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## 5. lépés: az eredmény mentése

Végül a kombinált képet a `ImageIO.write` segítségével írja a lemezre, a megadott formátumban (PNG, JPEG, BMP vagy TIFF). A `ImageIO.write` egy `BufferedImage`-et ír a kiválasztott formátumú fájlba. A fájl útvonala a korábban definiált resource directory-hez relatív, így könnyen megtalálható a kimenet a fejlesztői környezetből.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Gyakori felhasználási esetek több vonalkód generálásához

- **Csomagolási címkék** – egyetlen címkén kombinálja a termék, a tétel és a szállítási kódokat a nyomtatási költségek csökkentése érdekében.  
- **Rendezvényjegyek** – QR, Data Matrix és Code 128 azonosítókat ágyaz be a helyszín különböző beolvasó állomásaihoz.  
- **Készletkezelés** – SKU, RFID címke adat és sorozatszám megjelenítése együtt a gyors ellenőrzés és nyomon követés érdekében.  
- **Kiskereskedelmi árcímkék** – UPC vonalkód megjelenítése egy QR kóddal együtt, amely online termékadatokra mutat, mind egy nyomtatható lapon.

## Hibaelhárítás és tippek

- **Képméret problémák** – állítsa be az `offset` változót a vonalkódok közötti távolság növeléséhez vagy csökkentéséhez.  
- **Nem támogatott szimbólum** – ellenőrizze, hogy az Aspose.BarCode verziója támogatja-e a kívánt vonalkód típust; az újabb kiadások további 2‑D kódokat adnak hozzá.  
- **Teljesítmény** – egyetlen `Graphics2D` objektum újrahasználata sok kép generálásakor a ciklusban minimalizálja az objektumok lefoglalását.  
- **Memóriahasználat** – nagyon nagy kötegek esetén fontolja meg, hogy minden vonalkódot egy ideiglenes fájlba ír, és streaming API-kat használ a kompozícióhoz, hogy ne tartsa egyszerre az összes `BufferedImage` objektumot a memóriában.

## Gyakran ismételt kérdések

**K: Testreszabhatom az egyes vonalkódok megjelenését a generált képen?**  
Igen. Használja a `BarcodeGenerator` tulajdonságait, például a `setBarColor`, `setBackgroundColor` és `setXDimension` beállításokat, hogy minden vonalkódot önállóan formázza a vászonra helyezése előtt.

**K: Az Aspose.BarCode kompatibilis különböző vonalkód szimbólumokkal?**  
Teljesen. A könyvtár több mint 50 szimbólumot támogat, köztük a CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 és AZTEC, ahogy ebben az útmutatóban is látható.

**K: Hogyan integráljam az Aspose.BarCode-ot a Java projektembe?**  
Töltse le a JAR-t az Aspose.BarCode for Java könyvtár letöltési oldaláról, adja hozzá a projekt classpath-jához, és importálja a szükséges namespace-eket, ahogyan a „Namespace-ek importálása” részben látható.

**K: Használhatom az Aspose.BarCode-ot kereskedelmi alkalmazásokhoz?**  
Igen. Vásároljon licencet az Aspose.BarCode licenc vásárlási oldaláról, hogy eltávolítsa a próba korlátozásait és teljes termelési támogatást kapjon.

**K: Elérhetők próba lehetőségek az Aspose.BarCode számára?**  
Természetesen. Egy ingyenes próba licenc elérhető az Aspose.BarCode ingyenes próba letöltési oldaláról, amely teljes API hozzáférést biztosít a kiértékeléshez.

**K: Hogyan generáljak nagy felbontású QR kódot nyomtatáshoz?**  
Állítsa be a `setResolutionDpi` tulajdonságot a `BarcodeGenerator`-on, mielőtt meghívná a `generateBarCodeImage()`-t, majd mentse az eredményt veszteségmentes formátumban, például PNG-ben.

**K: Mit tegyek, ha a kombinált kép levágottnak tűnik?**  
Ellenőrizze, hogy az `offset` és a vászonméret számítások helyesen veszik-e figyelembe az összes vonalkód magasságát; a vászon magasságának növelése vagy az egyes vonalkód méretek csökkentése megoldja a legtöbb levágási problémát.

## Kapcsolódó cikkek

- [Hogyan hozzunk létre vonalkód képet Java-ban – Keret hozzáadása az Aspose-szal](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Hogyan generáljunk vonalkódot Java-ban: mentés stream-ekbe az Aspose.BarCode segítségével](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Hogyan generáljunk vonalkódot Java-ban és nyomtassuk ki az Aspose-szal](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Utoljára frissítve:** 2026-12-19  
**Tesztelve ezzel:** Aspose.BarCode for Java 24.11  
**Szerző:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}