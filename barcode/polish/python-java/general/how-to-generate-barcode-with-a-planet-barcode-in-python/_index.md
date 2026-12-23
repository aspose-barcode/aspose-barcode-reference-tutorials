---
category: general
date: 2026-12-22
description: Dowiedz się, jak generować kod kreskowy w Pythonie przy użyciu symboliki
  Planet. Ten przewodnik krok po kroku pokazuje również, jak stworzyć kod kreskowy
  Planet z pustymi paskami.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: pl
lastmod: 2026-12-22
og_description: Jak wygenerować kod kreskowy w Pythonie przy użyciu symboliki Planet.
  Skorzystaj z tego przewodnika, aby stworzyć kod kreskowy Planet o własnych wymiarach
  i pustych kreskach.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Jak wygenerować kod kreskowy przy użyciu kodu Planet w Pythonie
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Jak wygenerować kod kreskowy typu Planet w Pythonie
url: /pl/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak generować kod kreskowy Planet w Pythonie

Jeśli potrzebujesz dowiedzieć się **jak generować kod kreskowy** w Pythonie, ten przewodnik przeprowadzi Cię przez cały proces. Pokażemy również, jak **utworzyć kod kreskowy Planet** z konfigurowalnymi wymiarami i pustymi paskami, a następnie zapisać wynik jako obraz PNG.

Generowanie kodów kreskowych programowo usuwa ręczny krok użycia edytora graficznego i gwarantuje, że każdy odczyt jest spójny. Po zakończeniu tego samouczka będziesz w stanie:

* Zainstalować wymaganą bibliotekę.
* Zainicjować generator kodu kreskowego Planet z własnymi danymi.
* Dostosować wymiar X dla większej szczegółowości.
* Wygenerować kod kreskowy z pustymi (nie wypełnionymi) paskami.
* Zapisać obraz na dysku i zweryfikować wynik.

Przykład używa biblioteki **Aspose.BarCode for Python via .NET**, która obsługuje ponad 150 symbologii kodów kreskowych, w tym rzadko używany format Planet.

## Prerequisites

Zanim zaczniesz, upewnij się, że masz:

| Wymaganie | Powód |
|-------------|--------|
| Python 3.9 lub nowszy | Biblioteka celuje w .NET 6+, który jest udostępniany Pythonowi poprzez `pythonnet`. |
| `pip` (menedżer pakietów Pythona) | Do zainstalowania pakietu Aspose.BarCode. |
| Zapisywalny katalog dla obrazu wyjściowego | Skrypt zapisuje plik PNG w tej lokalizacji. |

### Install the Aspose.BarCode package

```bash
pip install aspose-barcode
```

Jeśli napotkasz `ImportError` dotyczący brakującego środowiska .NET, zainstaluj najnowszy .NET 6 SDK ze strony Microsoft i upewnij się, że `dotnet` znajduje się w Twojej zmiennej PATH.

## Jak generować kod kreskowy – kompletny przykład w Pythonie

Poniższy skrypt jest samodzielnym, uruchamialnym przykładem, który **tworzy kod kreskowy Planet**, konfiguruje puste paski i zapisuje obraz jako `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Dlaczego każdy krok ma znaczenie**

1. **Creating the generator** – Klasa `BarcodeGenerator` jest punktem wejścia dla każdego typu kodu kreskowego. Przekazując `EncodeTypes.PLANET`, informujesz bibliotekę, aby użyła symbologii Planet, co jest idealne dla usług pocztowych w niektórych krajach.  
2. **Setting the X‑dimension** – Właściwość `x_dimension.pixels` kontroluje szerokość pojedynczego modułu. Wartość `4` daje kod kreskowy o wyższej rozdzielczości, który pozostaje czytelny, jednocześnie zapewniając większą szczegółowość wizualną.  
3. **Empty bar rendering** – Ustawienie `filled_bars` na `False` nakazuje rendererowi rysować jedynie kontury pasków. Jest to przydatne, gdy potrzebny jest „pusty” wygląd ze względu na branding lub ograniczenia projektowe.  
4. **Saving as PNG** – `BarCodeImageFormat.PNG` tworzy obraz bezstratny, zachowując ostre krawędzie niezbędne do niezawodnego skanowania.

### Oczekiwany wynik

Uruchomienie skryptu tworzy plik podobny do pokazanego poniżej (obraz jest jedynie przykładem ilustracyjnym).

![Kod kreskowy Planet z pustymi paskami wygenerowany w Pythonie](/images/planet-empty-bars.png){: .align-center alt="Python code generating a Planet barcode saved as PNG"}

Otwórz `output/PlanetEmptyBars.png` w dowolnym przeglądarce obrazów; powinieneś zobaczyć prostokątny wzór nie wypełnionych pasków reprezentujących ciąg liczbowy `123456`. Skanowanie obrazu przy użyciu czytnika kodów kreskowych obsługującego Planet zwróci pierwotne dane.

## Kroki do stworzenia kodu kreskowego Planet z własnymi opcjami

Jeśli potrzebujesz dalej dopasować kod kreskowy, API Aspose.BarCode oferuje wiele dodatkowych parametrów. Poniżej znajdują się typowe warianty, które możesz napotkać podczas **tworzenia kodu kreskowego Planet**.

### Dostosowywanie rozmiaru obrazu i koloru tła

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Zmiana koloru pierwszego planu

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Eksport do innych formatów

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Obsługa danych nienumerycznych

Kody kreskowe Planet akceptują maksymalnie sześć znaków numerycznych. Próba zakodowania `"ABC123"` powoduje podniesienie `ArgumentException`. Zweryfikuj swoje dane wejściowe przed wywołaniem `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Częste pułapki i wskazówki profesjonalistów

| Pułapka | Jak jej uniknąć |
|---------|-----------------|
| **Brak środowiska .NET** | Zainstaluj najnowszy .NET 6 SDK i sprawdź, czy `dotnet --info` działa bez błędów. |
| **Nieprawidłowa długość danych** | Kody kreskowe Planet przyjmują maksymalnie sześć cyfr; przytnij lub uzupełnij ciąg w razie potrzeby. |
| **Błędy uprawnień do pliku** | Upewnij się, że katalog, do którego zapisujesz, istnieje i masz do niego uprawnienia zapisu. Użyj `os.makedirs(..., exist_ok=True)` jak pokazano. |
| **Nieoczekiwany rozmiar obrazu** | Domyślny rozmiar obrazu może być za mały do druku; jawnie ustaw `image.width` i `image.height`. |
| **Myląca flaga `filled_bars`** | `True` renderuje pełne paski; `False` renderuje kontury. Sprawdź flagę pod kątem pożądanego stylu wizualnego. |

**Wskazówka profesjonalisty:** Przy generowaniu wielu kodów kreskowych w partii, ponownie używaj jednej instancji `BarcodeGenerator` i jedynie aktualizuj właściwość `code_text`. Redukuje to narzut tworzenia obiektów i przyspiesza przetwarzanie.

## Zweryfikuj działanie kodu kreskowego

Po zapisaniu pliku PNG możesz użyć dowolnej darmowej aplikacji skanującej kody kreskowe (np. ZXing Companion), aby potwierdzić dane:

1. Otwórz aplikację skanera na swoim urządzeniu mobilnym.  
2. Skieruj kamerę na `PlanetEmptyBars.png` wyświetlony na monitorze.  
3. Aplikacja powinna wyświetlić `123456` (lub dowolne zakodowane dane).

Jeśli skaner zgłosi błąd, sprawdź, czy:

* Obraz nie jest skompresowany (użyj PNG dla jakości bezstratnej).  
* Wymiar X nie jest ustawiony zbyt nisko (wartości < 2 piksele mogą stać się nieczytelne).  
* Dane kodu kreskowego spełniają jedynie numeryczną regułę Planet.

## Zakończenie

W tym samouczku nauczyłeś się **jak generować kod kreskowy** w Pythonie oraz, konkretnie, **jak utworzyć kod kreskowy Planet** z pustymi paskami, własnym rozmiarem modułu i wyjściem PNG. Kompletny, uruchamialny przykład demonstruje każdy wymagany krok — od instalacji pakietu Aspose.BarCode po weryfikację finalnego obrazu.

Możesz teraz rozbudować tę bazę, aby:

* Generować inne symbologie (QR, Code128, DataMatrix) zmieniając `EncodeTypes.PLANET`.  
* Zintegrować generowanie kodów kreskowych z usługą webową lub potokiem przetwarzania wsadowego.  
* Dostosować kolory, rozmiary i formaty obrazów do wytycznych Twojej marki.

Miłego kodowania i niech Twoje skany zawsze będą perfekcyjne!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak utworzyć kod kreskowy Planet PNG w Pythonie](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Jak utworzyć kod kreskowy z tekstem używając formatu Planet w Pythonie](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Jak utworzyć kod kreskowy Planet z wypełnionymi i pustymi paskami](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}