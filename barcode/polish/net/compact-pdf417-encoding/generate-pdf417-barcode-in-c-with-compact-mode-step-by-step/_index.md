---
category: barcode
date: 2026-12-30
description: Szybko generuj kod kreskowy PDF417 w C#. Dowiedz się, jak włączyć tryb
  kompaktowy, ustawić liczbę kolumn i zapisać wynik jako obraz PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: pl
lastmod: 2026-12-30
og_description: Generuj kod kreskowy PDF417 w C# przy użyciu Aspose.BarCode. Ten przewodnik
  pokazuje, jak włączyć tryb kompaktowy, ustawić kolumny i wygenerować obraz PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Generowanie kodu kreskowego PDF417 w C# – samouczek trybu kompaktowego
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Generowanie kodu kreskowego PDF417 w C# w trybie kompaktowym – przewodnik krok
  po kroku
url: /pl/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Generowanie kodu kreskowego PDF417 w C# w trybie kompaktowym – przewodnik krok po kroku

Jeśli potrzebujesz **generować kod kreskowy PDF417 w C#**, ten przewodnik przeprowadzi Cię przez kompletną, gotową do uruchomienia rozwiązanie. Zobaczysz, jak biblioteka Aspose.BarCode tworzy kompaktowy symbol PDF417, dostosowuje rozmiar modułu i zapisuje wynik jako plik PNG.

Generowanie kodu kreskowego PDF417 jest powszechne, gdy trzeba zakodować duże ilości danych na biletach, kartach pokładowych lub etykietach inwentaryzacyjnych. Po zakończeniu tego tutorialu będziesz mieć samodzielny program konsolowy, który tworzy obraz kompaktowego kodu PDF417 przy użyciu kilku linii kodu.

## Co obejmuje ten tutorial

* Instalacja pakietu NuGet **Aspose.BarCode**.  
* Konfiguracja wymiaru X (rozmiaru modułu) oraz liczby kolumn.  
* Włączenie trybu kompaktowego poprzez przycięcie symbolu.  
* Zapis kodu kreskowego jako obrazu PNG i weryfikacja wyniku.  

**Wymagania wstępne**: .NET 6+ SDK, środowisko IDE obsługujące C# (Visual Studio, VS Code, Rider) oraz połączenie internetowe do zainstalowania pakietu NuGet. Nie jest wymagana wcześniejsza znajomość kodów kreskowych.

## Krok 1: Zainstaluj bibliotekę Aspose.BarCode

Otwórz terminal w folderze projektu i uruchom:

```bash
dotnet add package Aspose.BarCode
```

Pakiet `Aspose.BarCode` udostępnia klasy `BarcodeGenerator`, `EncodeTypes` oraz wyliczenie `BarCodeImageFormat` używane w przykładzie.

## Krok 2: Utwórz szkielet aplikacji konsolowej

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Dlaczego każda linijka ma znaczenie

* **Inicjalizacja generatora** – `EncodeTypes.Pdf417` wybiera symbologię PDF417. Przykładowy tekst demonstruje obsługę Unicode; PDF417 może kodować dowolny zestaw znaków 8‑bitowy.  
* **Wymiar X** – Kontroluje fizyczny rozmiar każdego modułu (najmniejszego czarnego lub białego kwadratu). Wartość `2` piksele daje wyraźny obraz odpowiedni dla większości ekranów.  
* **Kolumny** – Reguluje szerokość kodu kreskowego. Mniej kolumn sprawia, że symbol jest węższy, ale zwiększa liczbę wierszy.  
* **Tryb kompaktowy** – Ustawienie `Truncate = true` usuwa niepotrzebne wiersze wypełniające, tworząc bardziej zwarty symbol.  
* **Zapis** – Metoda `Save` zapisuje obraz na dysku. `BarCodeImageFormat.Png` zapewnia bezstratną kompresję, idealną do dalszego przetwarzania lub drukowania.

## Dodatkowe ustawienia PDF417, które mogą się przydać

| Ustawienie | Opis | Typowa wartość |
|------------|------|----------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Maksymalna liczba wierszy; `0` pozwala bibliotece obliczyć wartość automatycznie. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Poziom korekcji błędów (0‑8). Wyższe wartości zwiększają nadmiarowość. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Liczba słów kodu korekcji błędów. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Biały margines wokół kodu kreskowego (piksele). | `10` |

Eksperymentuj z tymi wartościami, aby spełnić konkretne wymagania skanera lub ograniczenia wizualne.

## Jak działa tryb kompaktowy – szczegółowe wyjaśnienie

Tryb kompaktowy działa poprzez **przycięcie** symbolu po ostatnim wierszu danych. Biblioteka określa minimalną liczbę wierszy potrzebnych do przechowania ładunku i odrzuca wszystkie puste wiersze wypełniające. Dzięki temu zmniejsza się całkowita wysokość, co jest szczególnie przydatne w mobilnym biletowaniu, gdzie przestrzeń ekranu jest ograniczona.

> **Pro tip:** Gdy włączasz `Truncate`, zawsze testuj kod kreskowy na docelowym skanerze. Niektóre starsze skanery oczekują pełnowymiarowego symbolu i mogą odrzucić przycięte wersje. Nowoczesne skanery radzą sobie z kompaktowym PDF417 bez problemów.

## Dynamiczne obliczanie liczby kolumn

Jeśli potrzebujesz kodu kreskowego, który zmieści się w określonej szerokości, oblicz liczbę kolumn na podstawie pożądanego rozmiaru modułu:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Dostosowywanie liczby kolumn w czasie wykonywania pozwala generować kody, które dopasowują się do różnych rozmiarów etykiet lub elementów interfejsu użytkownika.

## Oczekiwany wynik

Uruchomienie programu tworzy plik o nazwie **CompactPdf417.png** w folderze projektu. Obraz wygląda podobnie do ilustracji poniżej:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Kompaktowy kod PDF417 wyświetlony jako obraz PNG"}

Kod kreskowy zawiera ciąg Unicode `"Åspóse.Barcóde©"` i jest renderowany w trybie kompaktowym, więc zajmuje mniej wierszy niż standardowy symbol PDF417.

## Typowe pułapki i jak ich unikać

1. **Znaki Unicode nie są renderowane** – Upewnij się, że źródłowy ciąg jest kodowany jako UTF‑8. Konstruktor `BarcodeGenerator` obsługuje to automatycznie, ale jeśli odczytujesz tekst z pliku, otwórz go przy pomocy `Encoding.UTF8`.  
2. **Zbyt mały wymiar X** – Wartości poniżej `1` piksela mogą powodować rozmyty obraz na drukarkach o wysokiej rozdzielczości. Trzymaj się `1` px lub wyższej wartości.  
3. **Niekompatybilność skanera z trybem kompaktowym** – Testuj na rzeczywistym sprzęcie. Jeśli skaner zawiedzie, ustaw `Truncate = false` jako rozwiązanie awaryjne.  
4. **Problemy ze ścieżką pliku** – Użyj ścieżki bezwzględnej lub `Path.Combine(Environment.CurrentDirectory, "output.png")`, aby uniknąć błędów uprawnień.

## Pełny kod źródłowy podsumowanie



## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu wraz z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)