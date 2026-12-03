---
category: general
date: 2026-12-03
description: Aspose generuje QR kód s podporou ECI v Pythonu – naučte se, jak přidat
  ECI a vytvořit QR čárový kód ze řetězce obsahujícího text v různých jazycích.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: cs
lastmod: 2026-12-03
og_description: Aspose generuje QR kód s ECI v Pythonu. Tento návod ukazuje, jak přidat
  ECI, vytvořit QR čárový kód ze řetězce a pracovat s daty v různých jazycích.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose generuje QR – smíšený jazykový QR s ECI v Pythonu
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose generuje QR: vytvořte QR kód s více jazyky pomocí ECI v Pythonu'
url: /cs/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: vytvořte QR kód s více jazyky a ECI v Pythonu

Pokud potřebujete **aspose generate qr** obrázky, které obsahují více než jeden jazyk, tento návod vám ukáže, jak to provést pomocí několika řádků v Pythonu. Naučíte se přidávat segmenty ECI (Extended Channel Identifier), kombinovat prostý a kódovaný text a nakonec vytvořit QR čárový kód ze řetězce, který zobrazuje jak anglické, tak ruské znaky.

Generování QR kódů s více jazykovými daty je běžná potřeba pro mezinárodní přepravní štítky, vícejazyčný marketingový materiál nebo jakoukoli aplikaci, která musí vložit Unicode text do jediného symbolu. Na konci tohoto tutoriálu budete mít plně funkční skript, který vytváří QR kód s podporou ECI, a pochopíte, proč je každý krok důležitý.

## Požadavky

- Python 3.8 nebo novější nainstalovaný.
- Aktivní licence **Aspose.BarCode for Python via .NET** (bezplatná zkušební verze funguje pro výuku).
- `pip install aspose.barcode` spuštěn ve vašem virtuálním prostředí.
- Základní povědomí o standardech QR kódů (volitelné, ale užitečné).

> **Tip:** Udržujte svou verzi Aspose aktuální; nejnovější vydání (k prosinci 2026) obsahuje opravy chyb pro práci s ECI.

## Krok 1: Importujte požadované jmenné prostory Aspose

První věc, kterou uděláte při **aspose generate qr**, je importovat třídy pro generování čárových kódů. Importování jen toho, co potřebujete, udržuje skript lehký.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` poskytuje třídu `BarcodeGenerator`, která skutečně vykresluje symbol.
- `ExtCodetextBuilder` vám umožňuje vytvořit segmenty **qr code with eci**, což je nezbytné pro data s více jazyky.

## Krok 2: Vytvořte rozšířený kódový text

**qr barcode from string** může obsahovat prostý text, ECI‑kódovaný text nebo kombinaci obojího. `ExtCodetextBuilder` abstrahuje nízkoúrovňovou syntaxi požadovanou specifikací QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Proč použít `add_eci_codetext`?

Krok **how to add eci** je klíčový, protože QR kódy ve výchozím nastavení používají kódování ISO‑8859‑1. Zadáním ECI 26 říkáte dekodéru, že následující bajty jsou UTF‑8, což umožní správnou interpretaci znaků jako “Привет”. Vynechání tohoto kroku by vedlo k poškozenému výstupu na většině skenerů.

## Krok 3: Získejte kombinovaný rozšířený kódový text

Jakmile má builder jak prosté, tak ECI segmenty, extrahujete jediný řetězec, který může generátor použít.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Vytisknutá hodnota vypadá přibližně takto:

```
Extended codetext: HELLO[ECI26] – Привет
```

Závorkovaná část je interní reprezentace ECI segmentu; už ji nikdy nemusíte ručně upravovat.

## Krok 4: Vygenerujte QR čárový kód pomocí Aspose

Nyní, když máte **qr barcode from string**, předáte jej `BarcodeGenerator`. Také specifikujete typ kódování (`QR`) a volitelně nastavíte rozměry obrázku nebo úroveň korekce chyb.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Co kód dělá

- `EncodeTypes.QR` říká Aspose, aby použil symbologii QR.
- `error_correction = H` maximalizuje redundanci, což je užitečné, když QR obsahuje vícejazyčná data.
- Metoda `save` zapíše soubor PNG, který můžete otevřít v libovolném prohlížeči obrázků.

## Krok 5: Ověřte výsledek

Otevřete `qr_extended.png` pomocí skeneru v chytrém telefonu nebo online QR dekodéru, který podporuje ECI (např. online demo ZXing). Měli byste vidět:

```
HELLO – Привет
```

Jak anglické slovo **HELLO**, tak ruský pozdrav **Привет** se zobrazí správně, což potvrzuje, že **qr code with eci** byl úspěšně vygenerován.

## Časté problémy a jak se jim vyhnout

| Problém | Příčina | Řešení |
|---------|---------|--------|
| Rozmazaný ruský text | Chybějící nebo špatná hodnota ECI | Použijte `add_eci_codetext(26, ...)` pro UTF‑8 |
| Scanner nemůže kód přečíst | Nízká úroveň korekce chyb | Nastavte `error_correction` na `Q` nebo `H` |
| Soubor nebyl uložen | Adresář neexistuje | Vytvořte cílovou složku (`os.makedirs("output", exist_ok=True)`) před uložením |
| Chyba importu Aspose | Nesprávná verze balíčku | Aktualizujte pomocí `pip install --upgrade aspose.barcode` |

## Rozšíření příkladu

Můžete přidat další jazykové segmenty opakovaným voláním `add_eci_codetext`:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Každé volání přidá další ECI segment, což vám umožní vytvořit skutečný **mixed language qr**, který obsahuje angličtinu, ruštinu, japonštinu a čínštinu v jednom symbolu.

## Kompletní skript pro rychlé zkopírování

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Spusťte skript pomocí `python generate_qr.py`. Výstupní obrázek bude umístěn ve složce `output`.

## Závěr

Nyní víte, jak **aspose generate qr** kódy kombinovat s prostými a ECI‑kódovanými segmenty, což umožňuje **qr barcode from string** obsahující více jazykový obsah. Použitím `ExtCodetextBuilder` a metody `add_eci_codetext` můžete spolehlivě vytvořit **qr code with eci** pro jakýkoli Unicode text, který potřebujete.

Dále prozkoumejte další funkce Aspose, jako jsou vlastní barvy, vkládání loga nebo hromadné generování QR kódů z CSV dat. Tyto témata přirozeně rozšiřují zde představené koncepty a umožní vám vytvořit robustní, vícejazyčná řešení čárových kódů pro produkční prostředí.

---


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vašich vlastních projektech.

- [Jak vygenerovat obrázek QR kódu v Pythonu s Aspose.Barcode – Kompletní průvodce](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [použijte extcodetextbuilder aspose: Generování QR kódů s kombinovaným ECI textem](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Jak vygenerovat čárový kód s ECI pomocí Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}