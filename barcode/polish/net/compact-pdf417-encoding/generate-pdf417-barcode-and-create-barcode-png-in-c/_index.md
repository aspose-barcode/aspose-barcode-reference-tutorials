---
category: barcode
date: 2026-12-22
description: Generuj kod kreskowy PDF417 w C# i dowiedz się, jak stworzyć obraz PNG
  z niestandardowym układem — szybki przewodnik po generowaniu kodów kreskowych.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: pl
lastmod: 2026-12-22
og_description: Wygeneruj kod kreskowy PDF417 w C# i dowiedz się, jak stworzyć obraz
  PNG z niestandardowym układem. Skorzystaj z pełnego przykładu, aby uzyskać gotowy
  plik kodu kreskowego.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generuj kod kreskowy PDF417 i twórz PNG kodu kreskowego w C# – przewodnik
  krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Wygeneruj kod kreskowy PDF417 i utwórz PNG kodu kreskowego w C#
url: /pl/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Generowanie kodu kreskowego PDF417 i tworzenie pliku PNG z kodem kreskowym w C#

Jeśli potrzebujesz **generować kod kreskowy PDF417** dla karty pokładowej, biletu lub etykiety inwentaryzacyjnej, ten przewodnik pokaże Ci dokładnie, jak to zrobić w C#. W pierwszych kilku linijkach zobaczysz kompletny, gotowy do uruchomienia przykład, który tworzy kod kreskowy PDF417 i zapisuje go jako obraz PNG. Dowiesz się także **jak tworzyć PDF417** z własnym układem, aby kod kreskowy pasował do dokładnie wymaganego rozmiaru.

Ten samouczek obejmuje wszystko, czego potrzebujesz:

* Wymaganą paczkę NuGet i przestrzenie nazw.  
* Krok po kroku kod, który inicjalizuje generator, konfiguruje kolumny, wiersze i korekcję błędów oraz zapisuje plik PNG.  
* Wskazówki dotyczące obsługi dużych ciągów danych, dostosowywania rozdzielczości obrazu oraz osadzania kodu kreskowego w dokumencie PDF.

Nie wymagana jest wcześniejsza znajomość bibliotek kodów kreskowych — wystarczy podstawowe środowisko programistyczne .NET.

## Wymagania wstępne

* .NET 6.0 SDK lub nowszy (kod działa również z .NET Core 3.1+).  
* Visual Studio 2022, VS Code lub dowolne IDE kompatybilne z C#.  
* Pakiet NuGet **Aspose.BarCode for .NET** (lub dowolna biblioteka udostępniająca `BarcodeGenerator` z `EncodeTypes.Pdf417`). Zainstaluj go za pomocą:

```bash
dotnet add package Aspose.BarCode
```

## Krok 1: Inicjalizacja generatora kodu kreskowego PDF417

Pierwsza linia tworzy instancję `BarcodeGenerator`, instruuje bibliotekę, aby użyła symbologii PDF417 i podaje dane, które mają zostać zakodowane.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Dlaczego to ważne** – `EncodeTypes.Pdf417` wybiera standard 2‑D PDF417, który może przechowywać do 1 800 znaków. Konstruktor również sprawdza długość danych, więc w razie zbyt długiego ciągu otrzymasz wyjątek już na początku.

## Krok 2: Konfiguracja własnego układu (kolumny, wiersze i korekcja błędów)

PDF417 pozwala kontrolować liczbę kolumn i wierszy, co bezpośrednio wpływa na szerokość i wysokość kodu kreskowego. Dostosowanie tych wartości pomaga dopasować kod do zdefiniowanego rozmiaru etykiety.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Dlaczego możesz chcieć zmienić te ustawienia**  

* **Columns** wpływają na rozmiar w poziomie; mniejsza liczba kolumn powoduje, że kod kreskowy jest węższy.  
* **Rows** wpływają na rozmiar w pionie; większa liczba wierszy zwiększa wysokość, ale poprawia czytelność przy skanerach o niskiej rozdzielczości.  
* **ErrorLevel** dodaje nadmiarowe dane, przydatne, gdy kod może zostać uszkodzony lub wydrukowany na nośniku niskiej jakości.

## Krok 3: Zapisz kod kreskowy jako obraz PNG

PNG jest bezstratny, co czyni go idealnym do druku i wyświetlania na ekranie. Metoda `Save` zapisuje wygenerowany obraz na dysku.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Co zobaczysz** – W folderze projektu pojawi się plik o nazwie `CustomPdf417.png`. Po otwarciu zobaczysz czysty kod kreskowy PDF417, który koduje podany przez Ciebie adres URL.

## Pełny, gotowy do uruchomienia przykład

Utwórz nowy projekt konsolowy (`dotnet new console`), zamień wygenerowany plik `Program.cs` na poniższy kod i uruchom go. Program tworzy plik PNG w tym samym folderze co plik wykonywalny.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Oczekiwany wynik w konsoli**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Otwórz plik PNG dowolnym przeglądarką obrazów, aby zweryfikować, że kod kreskowy został wygenerowany poprawnie.

## Obsługa dużych ciągów danych

PDF417 może kodować do 1 800 znaków, ale domyślne ustawienia kolumn/wierszy mogą nie wystarczyć dla bardzo długich ciągów. Jeśli otrzymasz `ArgumentException` o niewystarczającej liczbie wierszy, pozwól bibliotece obliczyć optymalny rozmiar:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Ustawienie `AutoSize` na `true` pozwala Aspose automatycznie wybrać kombinację kolumn/wierszy pasującą do danych, eliminując potrzebę ręcznego dostrajania.

## Osadzanie kodu kreskowego w dokumencie PDF (opcjonalnie)

Jeśli potrzebujesz kodu kreskowego w raporcie PDF, możesz zapisać go do `MemoryStream` i dodać do dokumentu Aspose.PDF bez tworzenia pliku pośredniego:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

To podejście utrzymuje wszystko w pamięci, co jest szybsze dla usług internetowych generujących PDF-y w locie.

## Typowe pułapki i jak ich uniknąć

| Problem                             | Przyczyna                               | Rozwiązanie |
|-------------------------------------|----------------------------------------|-------------|
| Kod kreskowy jest rozmyty po wydrukowaniu | PNG zapisany w niskiej DPI               | Ustaw `generator.Parameters.ImageResolution = 300;` przed `Save`. |
| Skaner nie odczytuje kodu kreskowego | Niewystarczająca korekcja błędów          | Zwiększ `ErrorLevel` (0‑8). |
| Wyjątek File‑not‑found               | Nieprawidłowa ścieżka wyjściowa          | Użyj `Path.Combine(Directory.GetCurrentDirectory(), ...)` lub podaj ścieżkę bezwzględną. |
| Dane obcięte                         | Dane przekraczają 1 800 znaków            | Podziel dane na kilka kodów kreskowych lub przejdź na symbologię o większej pojemności (np. QR). |

## Porada: Dodawanie tekstu czytelnego dla człowieka

Jeśli chcesz, aby zakodowana wartość pojawiła się pod kodem kreskowym, włącz podpis:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Tekst zostanie automatycznie wyrenderowany przy zapisie obrazu.

## Podsumowanie

Teraz wiesz, jak **generować kod kreskowy PDF417** w C# oraz **tworzyć pliki PNG z kodem kreskowym** z własnym układem. Pełny przykład obejmuje inicjalizację, konfigurację układu, dostrajanie korekcji błędów, rozdzielczość obrazu i zapisywanie pliku. Sekcje opcjonalne

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wygenerować kod kreskowy PDF417 z Aspose – Kompletny przewodnik](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Tworzenie kodu kreskowego PDF417 z własnym układem w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Jak wygenerować kod kreskowy PDF417 w C# – przykład kompaktowy](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}