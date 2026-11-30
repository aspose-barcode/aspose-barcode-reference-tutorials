---
category: general
date: 2026-11-30
description: Vytvořte QR čárový kód v C# a uložte jej jako PNG obrázek. Naučte se,
  jak generovat QR, generovat micro QR a vytvořit QR obrázek pomocí Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: cs
lastmod: 2026-11-30
og_description: Vytvořte QR kód v C# a uložte jej jako PNG obrázek. Postupujte podle
  tohoto průvodce krok za krokem a naučte se, jak generovat QR, generovat mikro QR
  a vytvořit QR obrázek.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Jak vytvořit QR kód a exportovat jej jako PNG obrázek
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
title: Jak vytvořit QR kód a exportovat jej jako PNG obrázek
url: /cs/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit QR barcode a exportovat jej jako PNG obrázek

Pokud potřebujete **vytvořit QR barcode** v aplikaci .NET, tento průvodce vám přesně ukáže **jak generovat QR** kódy, nakonfigurovat verzi **Micro QR** a **vytvořit QR image** soubory, které lze použít v reportech, mobilních aplikacích nebo tištěných materiálech. Řešení funguje s nejnovější verzí Aspose.BarCode pro .NET (v23.9) a vyžaduje jen několik řádků kódu v C#.

Na konci tohoto tutoriálu budete mít připravený PNG soubor, který obsahuje Micro QR (M4) kódující text „ASPOSE“. Stejný přístup funguje pro jakýkoli řetězec, jakoukoli verzi QR a jakýkoli podporovaný formát obrázku.

## Požadavky

Před psaním kódu se ujistěte, že máte:

| Požadavek | Důvod |
|-------------|--------|
| .NET 6.0 SDK or later | Poskytuje runtime pro C# projekty. |
| Visual Studio 2022 (or any IDE that supports .NET) | Usnadňuje vytváření projektů a ladění. |
| Aspose.BarCode for .NET NuGet package | Poskytuje třídu `BarcodeGenerator` použitou v příkladu. |
| Write permission to the target folder | Vyžadováno, aby `qrGenerator.Save(...)` uspěl. |

NuGet balíček můžete přidat pomocí následujícího příkazu CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Pokud pracujete v CI/CD pipeline, připněte verzi balíčku, aby nedošlo k neočekávaným breaking changes.

## Krok 1: Inicializace generátoru QR barcode

První řádek vytvoří instanci `BarcodeGenerator`, která ví, že má generovat QR kód (`EncodeTypes.QR`) a že zakódovaná data jsou řetězec „ASPOSE“.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Proč je to důležité:**  
`EncodeTypes.QR` říká knihovně, aby použila symbologii QR. Pokud byste tento argument vynechali, generátor by se vrátil k výchozímu (Code128) a výsledný obrázek by nebyl skenovatelný jako QR kód.

## Krok 2: Definice velikosti modulu (pixelová rozměrnost)

QR kód se skládá ze čtvercových modulů. Vlastnost `XDimension` určuje, kolik pixelů každý modul zabírá. Nastavením na `4` získáte modul o rozměrech 4 × 4 pixelů, což vyvažuje čitelnost na obrazovce a velikost souboru.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Proč je to důležité:**  
Pokud je velikost modulu příliš malá (např. 1 pixel), může se kód stát nečitelným na nízkých rozlišeních displeje. Naopak velmi velký modul (např. 10 pixelů) zvětší velikost obrázku, aniž by přinesl praktický přínos.

## Krok 3: Vyberte požadovanou verzi Micro QR

Micro QR kódy jsou k dispozici ve čtyřech verzích (M1‑M4). Verze M4 může uložit až 35 číselných znaků nebo 21 alfanumerických znaků, což ji činí ideální pro krátké identifikátory. Následující řádek vynutí, aby generátor použil **Micro QR verzi M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Proč je to důležité:**  
Bez explicitního nastavení verze knihovna vybere nejmenší verzi, která data pojme. Pro deterministické rozvržení – zejména když potřebujete známý počet modulů pro zarovnání s další grafikou – specifikace `VersionM4` zaručuje stejnou velikost pokaždé.

## Krok 4: Uložení čárového kódu jako PNG obrázek

Poslední krok zapíše vygenerovaný QR kód na disk. PNG je bezztrátový formát, který zachovává ostré hrany potřebné pro spolehlivé skenování.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Important:** Nahraďte `YOUR_DIRECTORY` absolutní nebo relativní cestou, která existuje na stroji, kde se kód spouští. Metoda `Save` vyhodí `DirectoryNotFoundException`, pokud složka neexistuje.

### Očekávaný výstup

Po spuštění programu najdete v cílové složce soubor pojmenovaný **QRVersionM4.png**. Otevřením v libovolném prohlížeči obrázků zobrazí čistý Micro QR (M4) kódující slovo „ASPOSE“. Skenováním obrázku pomocí čtečky QR na smartphonu získáte stejný text.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Alternativní text obrázku (pro SEO a přístupnost):* **QR barcode vygenerovaný pomocí Aspose.BarCode ukazující, jak vytvořit QR barcode a uložit jej jako PNG obrázek**.

## Kompletní, spustitelný příklad

Níže je samostatná konzolová aplikace, která spojuje všechny čtyři kroky. Zkopírujte kód do nového souboru `Program.cs`, obnovte NuGet balíčky a spusťte jej.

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

**Vysvětlení kompletního příkladu**

* `using` příkazy importují jmenný prostor Aspose.BarCode.
* Veškerá konfigurace se provádí přes vlastnost `Parameters`, která seskupuje nastavení specifická pro čárový kód.
* Metoda `Save` přijímá dva argumenty: název souboru (včetně cesty) a požadovaný formát obrázku (`BarCodeImageFormat.Png`).

Spuštěním programu se vypíše:

```
QR barcode saved to QRVersionM4.png
```

a vytvoří soubor obrázku ve stejné složce jako spustitelný soubor.

## Řešení běžných variant

| Situace | Co změnit | Důvod |
|-----------|----------------|--------|
| **Different payload** | Nahraďte `"ASPOSE"` libovolným UTF‑8 řetězcem (např. `"https://example.com"`). | QR kódy mohou kódovat URL, kontaktní informace nebo jakýkoli krátký text. |
| **Larger QR version** | Nastavte `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (nebo libovolnou ne‑Micro verzi). | Potřebné, když data přesahují kapacitu Micro QR. |
| **Higher resolution** | Zvyšte `XDimension.Pixels` na `6` nebo `8`. | Užitečné při tisku na velké plochy, kde musí být každý modul dobře viditelný. |
| **Different image format** | Použijte `BarCodeImageFormat.Jpeg` nebo `BarCodeImageFormat.Bmp`. | JPEG snižuje velikost souboru pro webové použití, BMP může být vyžadován staršími systémy. |
| **Transparent background** | Nastavte `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Umožňuje umístit QR kód na barevné UI prvky bez bílé krabice. |

### Úvahy o okrajových případech

* **Directory permissions:** Pokud aplikace běží pod omezeným servisním účtem, zajistěte, aby cílová složka poskytovala právo zápisu.
* **Unicode characters:** Aspose.BarCode podporuje UTF‑8, ale některé starší skenery nemusí zvládat určité skripty. Otestujte s cílovým skenerovým hardwarem.
* **Version‑auto selection:** Když vynecháte nastavení `QrVersion`, knihovna vybere nejmenší vhodnou verzi. To je výhodné pro dynamická data, ale velikost výsledného obrázku je nepředvídatelná.

## Nejlepší postupy pro produkční kód

1. **Ověřte délku vstupu** před přiřazením do generátoru. Pokud řetězec překročí kapacitu zvolené verze, knihovna vyhodí výjimku.
2. **Zabalte generování do bloku `try/catch`** pro zobrazení smysluplných chyb (např. nedostatek paměti, neplatná cesta).
3. **Ukládejte generátor do cache** pokud potřebujete vytvořit mnoho QR kódů se stejným nastavením; mění se jen řetězec payload.
4. **Uvolněte generátor** po dokončení (implementuje `IDisposable`) pro uvolnění nativních zdrojů:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Závěr

Nyní víte, jak **vytvořit QR barcode**, ovládat jeho velikost, vybrat **Micro QR** verzi a **vytvořit QR image** soubory v C#. Dodržením čtyř kroků – inicializace, nastavení velikosti modulu, výběr verze a uložení – můžete QR kódy vložit kamkoli, kde je vaše aplikace potřebuje, od e‑mailových příloh po překryvy na obrazovce.

Dále prozkoumejte související témata, jako **jak generovat QR** kódy s různými úrovněmi korekce chyb, vkládání log do QR symbolů nebo hromadné generování QR obrázků ze seznamu CSV. Každé z nich staví na základech zde popsaných a lze jej implementovat pomocí stejného Aspose.BarCode API.

Neváhejte experimentovat s většími moduly, alternativními formáty nebo dynamickými zdroji dat. Pokud narazíte na otázky, dokumentace Aspose.BarCode a komunitní fóra poskytují podrobné příklady a tipy na řešení problémů. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vytvořit obrázek čárového kódu s Aspose.Barcode – krok za krokem](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Vytvořit obrázek čárového kódu a uložit ve formátu PNG v C# s Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Jak vytvořit micro pdf417 čárový kód a vygenerovat PNG v C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}