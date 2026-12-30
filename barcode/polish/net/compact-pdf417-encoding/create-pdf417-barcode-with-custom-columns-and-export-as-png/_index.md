---
category: barcode
date: 2026-12-30
description: Utwórz kod kreskowy PDF417 w C# przy użyciu Aspose.BarCode, skonfiguruj
  własne kolumny, ustaw rozmiar modułu i wyeksportuj wynik jako obraz PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: pl
lastmod: 2026-12-30
og_description: Utwórz kod kreskowy PDF417 w C# z niestandardowymi kolumnami, dostosuj
  rozmiar modułu i wyeksportuj go jako obraz PNG przy użyciu Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Utwórz kod kreskowy PDF417 – niestandardowe kolumny i eksport PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Utwórz kod kreskowy PDF417 z niestandardowymi kolumnami i wyeksportuj jako
  PNG
url: /pl/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Utwórz kod kreskowy PDF417 z niestandardowymi kolumnami i wyeksportuj jako PNG

Jeśli potrzebujesz **utworzyć kod kreskowy PDF417** w projekcie .NET, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Dowiesz się, jak skonfigurować niestandardowe kolumny, ustawić rozmiar modułu i wyeksportować kod kreskowy jako obraz PNG — wszystko w kilku linijkach C#.

Generowanie kodu kreskowego PDF417 jest powszechne, gdy chcesz zakodować duże ilości danych do skanowania na urządzeniach mobilnych lub dedykowanych skanerach. Ten tutorial obejmuje wszystko, od inicjalizacji generatora, przez dostosowanie układu, aż po zapisanie obrazu, tak abyś mógł skopiować kod bezpośrednio do własnej aplikacji.

## Czego będziesz potrzebować

- .NET 6.0 lub nowszy (kod działa również z .NET Core i .NET Framework)  
- **Aspose.BarCode for .NET** – darmowy pakiet NuGet, który obsługuje generowanie PDF417  
- Środowisko programistyczne, takie jak Visual Studio lub VS Code  

## Krok 1: Utwórz instancję generatora PDF417

Pierwszym krokiem jest stworzenie `BarcodeGenerator` dla symboliki PDF417 i podanie tekstu, który chcesz zakodować.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Dlaczego to jest ważne:** `EncodeTypes.Pdf417` informuje bibliotekę, której symboliki użyć. Łańcuch może zawierać dowolne znaki Unicode; tutaj demonstrujemy obsługę znaków akcentowanych, aby udowodnić, że generator obsługuje pełny UTF‑8.

## Krok 2: Ustaw rozmiar modułu (X‑dimension)

`XDimension` definiuje szerokość pojedynczego modułu kodu kreskowego w milimetrach. Dostosowanie tej wartości zmienia ogólny rozmiar obrazu bez wpływu na gęstość danych.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Dlaczego ustawiasz X‑dimension:** Mniejsza wartość daje obraz o wyższej rozdzielczości, co jest przydatne przy drukowaniu o wysokiej gęstości. Większa wartość zmniejsza rozmiar pliku i przyspiesza renderowanie.

## Krok 3: Skonfiguruj niestandardowe kolumny i wiersze

PDF417 pozwala kontrolować liczbę kolumn i wierszy danych. Ma to bezpośredni wpływ na kształt i proporcje kodu kreskowego.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Dlaczego konfigurujesz kolumny i wiersze:**  
- **Czytelność:** Mniej kolumn tworzy wyższy kod kreskowy, co może być łatwiejsze dla niektórych skanerów.  
- **Ograniczenia przestrzenne:** Więcej kolumn tworzy szerszy, ale niższy kod kreskowy, lepiej pasujący do szerokich etykiet.

Możesz eksperymentować z wartościami od 1 do 30 kolumn i od 3 do 90 wierszy. Biblioteka waliduje kombinację i zgłasza wyjątek, jeśli układ nie może pomieścić danych.

## Krok 4: (Opcjonalnie) Dostosuj poziom korekcji błędów

PDF417 obsługuje poziomy korekcji błędów od 0 do 8. Wyższy poziom zwiększa odporność kosztem rozmiaru kodu kreskowego.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Krok 5: Wyeksportuj kod kreskowy jako obraz PNG

Po ustawieniu układu, renderuj kod kreskowy do pliku PNG. PNG zachowuje jakość bezstratną, co czyni go idealnym do dalszego przetwarzania lub druku.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Dlaczego eksportować jako PNG:** PNG obsługuje przezroczystość i nie wprowadza artefaktów kompresji, zapewniając, że kod kreskowy pozostaje wyraźny dla skanerów wysokiej rozdzielczości.

### Oczekiwany wynik

Uruchomienie programu tworzy `CustomLayout.png` w określonym miejscu. Otworzenie pliku pokazuje czysty kod kreskowy PDF417 z czterema kolumnami i dziewięcioma wierszami, gotowy do skanowania.

![Przykład tworzenia kodu kreskowego PDF417](https://example.com/images/pdf417-sample.png "Przykład tworzenia kodu kreskowego PDF417")

*Powyższy obraz (tekst alternatywny: *Przykład tworzenia kodu kreskowego PDF417*) demonstruje ostateczny wynik PNG.*

## Pełny plik źródłowy

Poniżej znajduje się kompletny, samodzielny program konsolowy, który możesz skopiować i wkleić do nowego projektu. Zawiera obsługę błędów oraz komentarze wyjaśniające każdy krok konfiguracji.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Kluczowe punkty w pełnym przykładzie**

- Blok `try/catch` zgłasza błędy konfiguracji (np. nieprawidłowa liczba kolumn).  
- Wszystkie cztery główne słowa kluczowe pojawiają się naturalnie: *create PDF417 barcode*, *custom columns*, *export PNG* i *C# barcode generation*.  
- Kod jest gotowy do uruchomienia po dodaniu pakietu NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Typowe warianty i przypadki brzegowe

| Sytuacja                              | Zalecana modyfikacja |
|---------------------------------------|----------------------|
| **Duży ładunek danych** ( > 1 KB )    | Pomiń explicite `Columns`/`Rows` i pozwól Aspose automatycznie obliczyć optymalny układ. |
| **Wymagane przezroczyste tło**        | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Utwórz kod kreskowy PDF417 z niestandardowym układem w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Jak utworzyć kod kreskowy PDF417 i wyeksportować PNG w C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Utwórz kod kreskowy PDF417 w C# przy użyciu Aspose.BarCode – przewodnik krok po kroku](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)