---
category: general
date: 2026-12-30
description: Szybko utwórz obraz kodu kreskowego w Pythonie — wygeneruj kod Databar
  Expanded Stacked z własnymi kolumnami, dodaj tekst i dowiedz się, jak zapisać kod
  kreskowy jako PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: pl
lastmod: 2026-12-30
og_description: Utwórz obraz kodu kreskowego w Pythonie dzięki temu samouczkowi. Dowiedz
  się, jak generować kod kreskowy z tekstem, konfigurować kolumny i zapisywać kod
  kreskowy jako PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Tworzenie obrazu kodu kreskowego w Pythonie – przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Jak utworzyć obraz kodu kreskowego w Pythonie i skonfigurować kolumny
url: /pl/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Jak utworzyć obraz kodu kreskowego w Pythonie i skonfigurować kolumny

Jeśli potrzebujesz **utworzyć obraz kodu kreskowego** z kodu Pythona, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Wygenerujemy kod Databar Expanded Stacked, który zawiera niestandardowy tekst, skonfigurujemy liczbę kolumn, a następnie zapisujemy wynik jako plik PNG.  

Wielu programistów zastanawia się, jak **generować kod kreskowy z tekstem**, jednocześnie kontrolując szczegóły układu, takie jak liczba kolumn. Ten tutorial odpowiada na to pytanie i dostarcza gotowy do uruchomienia przykład.

Przejdziesz przez każdy krok, od instalacji wymaganej biblioteki, po dostosowanie parametrów kodu kreskowego i ostateczne zapisanie obrazu na dysku. Nie potrzebujesz dodatkowej dokumentacji — po prostu skopiuj kod, uruchom go i otrzymasz obraz kodu kreskowego, który możesz osadzić w raportach, etykietach lub stronach internetowych.

## Wymagania wstępne

* Zainstalowany Python 3.8+.
* Dostęp do pakietu `python-barcode` lub dowolnego SDK kodów kreskowych, które udostępnia klasę `BarcodeGenerator` (przykład używa hipotetycznego API w stylu `aspose.barcode`, ale koncepcje mają zastosowanie w większości bibliotek).
* Uprawnienia do zapisu w katalogu, w którym zamierzasz zapisać obraz.

Jeśli nie zainstalowałeś jeszcze biblioteki, uruchom:

```bash
pip install aspose-barcode
```

> **Porada:** Użyj wirtualnego środowiska (`python -m venv venv`), aby utrzymać zależności w izolacji.

## Krok 1: Importuj klasy kodu kreskowego i utwórz generator

Pierwszą rzeczą, którą musisz zrobić, aby **utworzyć obraz kodu kreskowego**, jest utworzenie obiektu generatora z żądaną symbologią i tekstem, który ma być zakodowany.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Dlaczego ten krok jest ważny*: `BarcodeGenerator` łączy typ kodu kreskowego (`EncodeTypes.DatabarExpandedStacked`) z tekstem czytelnym dla człowieka. Jeśli pominiesz argument tekstowy, wygenerowany obraz będzie pusty lub będzie zawierał domyślne dane, co podważa cel **generowania kodu kreskowego z tekstem**.

## Krok 2: Jak skonfigurować kolumny dla kodu kreskowego

Domyślnie format Databar Expanded Stacked używa jednej kolumny. Aby dostosować gęstość wizualną, możesz ustawić właściwość `columns` w grupie parametrów `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Zrozumienie ustawienia kolumn

* **Co robi:** Zwiększenie liczby kolumn rozkłada zakodowane dane na więcej pionowych segmentów, co powoduje, że kod kreskowy jest szerszy, ale łatwiejszy do odczytania przez skanery przy drukowaniu w większych rozmiarach.
* **Kiedy używać:** Jeśli Twoja etykieta ma dużo miejsca w poziomie lub potrzebujesz wyższej niezawodności skanowania, zaleca się konfigurowanie kolumn.
* **Przypadek brzegowy:** Ustawienie `columns` na wartość spoza dozwolonego zakresu (zazwyczaj 1‑4) powoduje wyrzucenie wyjątku. Zawsze waliduj wartość, jeśli pochodzi od użytkownika.

## Krok 3: Jak zapisać kod kreskowy jako plik obrazu

Teraz, gdy generator jest w pełni skonfigurowany, możesz **zapisać kod kreskowy** do pliku PNG (lub dowolnego obsługiwanego formatu). Metoda `save` przyjmuje ścieżkę docelową oraz wyliczenie formatu obrazu.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Dlaczego to ważne*: Operacja `save` zapisuje reprezentację rastrową na dysku, umożliwiając osadzenie pliku w PDF‑ach, stronach HTML lub bezpośrednie drukowanie. Użycie `BarCodeImageFormat.PNG` zapewnia bezstratną kompresję i szeroką kompatybilność.

### Oczekiwany wynik

Uruchomienie powyższych trzech kroków tworzy plik o nazwie `DatabarExpandedCols4.png`. Otworzenie pliku pokazuje **obraz kodu kreskowego**, który wygląda podobnie do ilustracji poniżej:

![Kod Databar Expanded Stacked z 4 kolumnami](databar_expanded_cols4.png){alt="Kod Databar Expanded Stacked wygenerowany w Pythonie z 4 kolumnami zapisany jako PNG"}

Obraz zawiera zakodowany tekst „Databar Expanded Stacked long” pod paskami, potwierdzając, że pomyślnie **wygenerowaliśmy kod kreskowy z tekstem**.

## Pełny, gotowy do uruchomienia przykład

Łącząc wszystko razem, oto samodzielny skrypt, który możesz skopiować i wkleić do pliku `create_barcode.py` i uruchomić:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Uruchomienie tego skryptu generuje ten sam plik PNG opisany wcześniej. Śmiało zmień wartość `columns`, wyliczenie `EncodeTypes` lub ciąg tekstowy, aby dopasować je do własnego przypadku użycia.

## Częste pytania i rozwiązywanie problemów

| Pytanie | Odpowiedź |
|----------|--------|
| **Czy mogę generować inne typy kodów kreskowych?** | Tak. Zastąp `EncodeTypes.DatabarExpandedStacked` dowolną obsługiwaną wartością wyliczenia, taką jak `EncodeTypes.Code128` lub `EncodeTypes.QR`. |
| **Co zrobić, jeśli katalog nie istnieje?** | Metoda `save` zgłasza `FileNotFoundError`. Najpierw utwórz katalog (`os.makedirs(output_dir, exist_ok=True)`). |
| **Jak zmienić format obrazu?** | Przekaż inną wartość `BarCodeImageFormat`, np. `BarCodeImageFormat.JPEG` lub `BarCodeImageFormat.BMP`. |
| **Czy istnieje sposób na ustawienie rozdzielczości obrazu?** | Tak. Dostosuj `generator.parameters.image.resolution` przed wywołaniem `save`. |
| **Co zrobić, jeśli muszę osadzić kod kreskowy w PDF?** | Najpierw wygeneruj PNG, a następnie użyj biblioteki PDF (np. `reportlab`), aby wstawić obraz. |

## Wskazówki do użycia w produkcji

* **Waliduj dane wejściowe** – zawsze oczyszczaj tekst przekazywany do generatora, aby uniknąć ataków wstrzyknięcia, jeśli źródło jest kontrolowane przez użytkownika.
* **Cache'uj wygenerowane obrazy** – jeśli ten sam kod kreskowy jest żądany wielokrotnie, przechowuj PNG i serwuj go z dysku lub CDN.
* **Przetwarzanie wsadowe** – otocz logikę tworzenia pętlą, aby wygenerować wiele kodów kreskowych w jednym uruchomieniu, ponownie używając jednej instancji `BarcodeGenerator` dla wydajności.

## Zakończenie

Teraz wiesz, jak **utworzyć obraz kodu kreskowego** w Pythonie, **generować kod kreskowy z tekstem**, **konfigurować kolumny** i **zapisać kod kreskowy** jako PNG. Postępując zgodnie z procesem trzech kroków — inicjalizacją generatora, dostosowaniem liczby kolumn i zapisem obrazu — możesz osadzać kody kreskowe w dowolnym przepływie pracy opartym na Pythonie, od systemów inwentaryzacji po automatyczne generowanie raportów.

Gotowy, aby dalej eksplorować? Spróbuj generować kody QR, dostosowywać kolory lub integrować wynik bezpośrednio w PDF przy użyciu `reportlab`. Każde z tych rozszerzeń opiera się na tych samych podstawach omówionych tutaj, zapewniając płynny krzywy uczenia się.

Miłego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak utworzyć obraz kodu kreskowego w Pythonie z Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Jak utworzyć kod QR i wyeksportować go jako obraz PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Jak utworzyć obraz kodu pocztowego w Pythonie](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)