---
category: general
date: 2026-12-03
description: Aspose generuje kod QR z obsługą ECI w Pythonie – dowiedz się, jak dodać
  ECI i stworzyć kod QR z ciągu zawierającego tekst w wielu językach.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: pl
lastmod: 2026-12-03
og_description: Aspose generuje kod QR z ECI w Pythonie. Ten przewodnik pokazuje,
  jak dodać ECI, utworzyć kod QR z ciągu znaków oraz obsłużyć dane w mieszanych językach.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose generuje QR – wielojęzyczny QR z ECI w Pythonie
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
title: 'Aspose generuje QR: utwórz kod QR wielojęzyczny z ECI w Pythonie'
url: /pl/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: utwórz kod QR wielojęzyczny z ECI w Pythonie

Jeśli potrzebujesz **aspose generate qr** obrazów zawierających więcej niż jeden język, ten przewodnik pokaże Ci, jak zrobić to w kilku linijkach Pythona. Nauczysz się, jak dodać segmenty ECI (Extended Channel Identifier), połączyć zwykły i zakodowany tekst oraz ostatecznie wygenerować kod QR z ciągu znaków wyświetlający zarówno angielskie, jak i rosyjskie znaki.

Generowanie kodów QR z danymi w wielu językach jest powszechnym wymogiem dla międzynarodowych etykiet wysyłkowych, wielojęzycznych materiałów marketingowych lub każdej aplikacji, która musi osadzić tekst Unicode w jednym symbolu. Po zakończeniu tego samouczka będziesz mieć w pełni funkcjonalny skrypt tworzący kod QR z obsługą ECI i zrozumiesz, dlaczego każdy krok ma znaczenie.

## Wymagania wstępne

- Zainstalowany Python 3.8 lub nowszy.
- Aktywna licencja **Aspose.BarCode for Python via .NET** (darmowa wersja próbna wystarczy do nauki).
- Wykonane `pip install aspose.barcode` w Twoim środowisku wirtualnym.
- Podstawowa znajomość standardów kodów QR (opcjonalna, ale przydatna).

> **Pro tip:** Utrzymuj swoją wersję Aspose aktualną; najnowsze wydanie (stan na grudzień 2026) zawiera poprawki błędów związanych z obsługą ECI.

## Krok 1: Importuj wymagane przestrzenie nazw Aspose

Pierwszą rzeczą, którą robisz przy **aspose generate qr**, jest importowanie klas generowania kodów kreskowych. Importowanie tylko tego, co potrzebne, utrzymuje skrypt lekki.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` udostępnia klasę `BarcodeGenerator`, która faktycznie renderuje symbol.
- `ExtCodetextBuilder` pozwala budować segmenty **qr code with eci**, co jest niezbędne przy danych wielojęzycznych.

## Krok 2: Zbuduj rozszerzony kod tekstowy

Kod **qr barcode from string** może zawierać zwykły tekst, tekst zakodowany ECI lub ich kombinację. `ExtCodetextBuilder` abstrahuje niskopoziomową składnię wymaganą przez specyfikację QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Dlaczego używać `add_eci_codetext`?

Krok **how to add eci** jest kluczowy, ponieważ kody QR domyślnie używają kodowania ISO‑8859‑1. Określając ECI 26, informujesz dekoder, że kolejne bajty są w UTF‑8, co pozwala na prawidłową interpretację znaków takich jak „Привет”. Pominięcie tego kroku spowoduje zniekształcony wynik na większości skanerów.

## Krok 3: Pobierz połączony rozszerzony kod tekstowy

Gdy konstruktor ma zarówno segment zwykły, jak i ECI, wyodrębniasz pojedynczy ciąg znaków, który generator może przetworzyć.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Wydrukowana wartość wygląda podobnie do:

```
Extended codetext: HELLO[ECI26] – Привет
```

Część w nawiasach to wewnętrzna reprezentacja segmentu ECI; nie musisz już nigdy ręcznie jej modyfikować.

## Krok 4: Wygeneruj kod QR przy użyciu Aspose

Teraz, gdy masz **qr barcode from string**, przekaż go do `BarcodeGenerator`. Określasz także typ kodowania (`QR`) i opcjonalnie ustawiasz wymiary obrazu lub poziom korekcji błędów.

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

### Co robi kod

- `EncodeTypes.QR` informuje Aspose, że ma używać symboliki QR.
- `error_correction = H` maksymalizuje nadmiarowość, co jest przydatne, gdy QR zawiera dane wielojęzyczne.
- Metoda `save` zapisuje plik PNG, który możesz otworzyć w dowolnej przeglądarce obrazów.

## Krok 5: Zweryfikuj wynik

Otwórz `qr_extended.png` za pomocą skanera w smartfonie lub internetowego dekodera QR obsługującego ECI (np. demonstracja online ZXinga). Powinieneś zobaczyć:

```
HELLO – Привет
```

Zarówno angielskie słowo **HELLO**, jak i rosyjskie powitanie **Привет** wyświetlają się poprawnie, potwierdzając, że **qr code with eci** został wygenerowany pomyślnie.

## Typowe pułapki i jak ich uniknąć

| Problem | Przyczyna | Rozwiązanie |
|-------|-------|-----|
| Zniekształcony tekst rosyjski | Brak lub nieprawidłowa wartość ECI | Użyj `add_eci_codetext(26, ...)` dla UTF‑8 |
| Skaner nie odczytuje kodu | Niski poziom korekcji błędów | Ustaw `error_correction` na `Q` lub `H` |
| Plik nie został zapisany | Katalog nie istnieje | Utwórz docelowy folder (`os.makedirs("output", exist_ok=True)`) przed zapisem |
| Błąd importu Aspose | Nieprawidłowa wersja pakietu | Zaktualizuj przy pomocy `pip install --upgrade aspose.barcode` |

## Rozszerzanie przykładu

Możesz dodać więcej segmentów językowych, wywołując `add_eci_codetext` wielokrotnie:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Każde wywołanie dodaje kolejny segment ECI, umożliwiając stworzenie prawdziwego **mixed language qr**, który zawiera angielski, rosyjski, japoński i chiński w jednym symbolu.

## Pełny skrypt do szybkiego kopiowania i wklejania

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

Uruchom skrypt przy pomocy `python generate_qr.py`. Obraz wyjściowy zostanie zapisany w folderze `output`.

## Podsumowanie

Teraz wiesz, jak **aspose generate qr** generować kody, które łączą zwykłe i zakodowane segmenty ECI, umożliwiając **qr barcode from string** zawierający treść w wielu językach. Korzystając z `ExtCodetextBuilder` i metody `add_eci_codetext`, możesz niezawodnie tworzyć **qr code with eci** dla dowolnego tekstu Unicode.

Następnie, zapoznaj się z innymi funkcjami Aspose, takimi jak niestandardowe kolory, osadzanie logo czy masowa generacja kodów QR z danych CSV. Te tematy naturalnie rozwijają przedstawione tutaj koncepcje i pozwalają budować solidne, wielojęzyczne rozwiązania kodów kreskowych dla środowisk produkcyjnych.

---

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wygenerować obraz kodu QR w Pythonie z Aspose.Barcode – pełny przewodnik](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [użyj extcodetextbuilder aspose: generuj kody QR z mieszanym tekstem ECI](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Jak wygenerować kod kreskowy z ECI przy użyciu Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}