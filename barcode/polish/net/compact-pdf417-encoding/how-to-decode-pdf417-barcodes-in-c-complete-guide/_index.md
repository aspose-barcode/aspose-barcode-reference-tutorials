---
category: general
date: 2026-11-30
description: Dowiedz się, jak dekodować kody kreskowe PDF417 w C# przy użyciu Aspose.BarCode.
  Ten przewodnik krok po kroku pokazuje również, jak odczytywać obrazy kodów kreskowych
  oraz efektywnie odczytywać wiele kodów jednocześnie.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: pl
lastmod: 2026-11-30
og_description: Jak dekodować kody kreskowe PDF417 w C# przy użyciu Aspose.BarCode.
  Skorzystaj z tego przewodnika, aby dowiedzieć się, jak odczytywać obrazy kodów kreskowych
  i odczytywać wiele kodów kreskowych w jednym kroku.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Jak dekodować kody kreskowe PDF417 w C# – szybki, kompletny przewodnik
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Jak dekodować kody kreskowe PDF417 w C# – kompletny przewodnik
url: /pl/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak dekodować kody kreskowe PDF417 w C# – kompletny przewodnik

Jeśli potrzebujesz wiedzieć **jak dekodować kody PDF417** w aplikacji .NET, ten tutorial dostarcza gotowe rozwiązanie. Zobaczysz dokładnie, jak odczytać obrazy kodów kreskowych, wyodrębnić rozszerzone metadane Macro PDF417 oraz **odczytać wiele kodów** z jednego zdjęcia.

Przykład wykorzystuje bibliotekę Aspose.BarCode .NET, która obsługuje pełną specyfikację PDF417, w tym rozszerzenia Macro PDF417 przenoszące informacje na poziomie pliku. Po zakończeniu tego przewodnika będziesz mógł wkleić kod do dowolnego projektu C# i od razu rozpocząć dekodowanie kodów PDF417.

## Wymagania wstępne

Zanim zaczniesz, upewnij się, że masz:

* .NET 6.0 lub nowszy (kod działa także z .NET Framework 4.7+)
* Aktualną wersję pakietu NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Plik obrazu zawierający kod Macro PDF417 (np. `ExtPDF417Meta.png`)
* Podstawową znajomość aplikacji konsolowych w C#

Nie są wymagane dodatkowe SDK ani zewnętrzne narzędzia.

## Jak dekodować kody PDF417 – krok po kroku

Poniższe sekcje przeprowadzają przez każdy etap procesu. Główne słowo kluczowe znajduje się w nagłówku, aby spełnić wymagania SEO, a słowa kluczowe drugorzędne są naturalnie wplecione w tekst.

### Krok 1: Utwórz `BarCodeReader` dla obrazu Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Dlaczego ten krok jest ważny** – Klasa `BarCodeReader` jest punktem wejścia dla **jak odczytywać dane z kodu kreskowego**. Przekazując `DecodeType.MacroPdf417`, informujesz silnik, że ma szukać formatu PDF417 **i** jego rozszerzeń Macro, które zawierają metadane na poziomie pliku, takie jak identyfikatory segmentów i znaczniki czasu.

### Krok 2: Odczytaj wszystkie kody znalezione na obrazie

Macro PDF417 może osadzać kilka segmentów w jednym obrazie, więc musisz iterować po wynikach.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Jak to rozwiązuje „odczyt wielu kodów”** – `ReadBarCodes()` zwraca kolekcję, a nie pojedynczy wynik. To zalecany sposób **odczytywania wielu kodów**, gdy pojawiają się razem (np. ułożone symbole PDF417).

### Krok 3: Wyświetl podstawowe informacje i metadane Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Wyjaśnienie** – Każdy `BarCodeResult` zawiera pola ogólne (`CodeTypeName`, `CodeText`) oraz obiekt `Extended.Pdf417`, który przechowuje metadane Macro PDF417. Te właściwości pozwalają odtworzyć oryginalny plik podzielony na kilka segmentów PDF417.

#### Oczekiwany wynik w konsoli

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Jeśli obraz zawiera trzy segmenty, pętla wydrukuje trzy podobne bloki, każdy z innym `MacroPdf417SegmentID`.

### Krok 4: Obsługa przypadków brzegowych i typowych pułapek

| Sytuacja | Na co zwrócić uwagę | Zalecane rozwiązanie |
|----------|---------------------|----------------------|
| **Nie znaleziono kodu** | `ReadBarCodes()` zwraca pustą kolekcję. | Sprawdź `if (!barcodeReader.ReadBarCodes().Any())` i zaloguj przyjazny komunikat. |
| **Uszkodzony segment** | Niektóre pola (np. `MacroPdf417Checksum`) mogą być `null`. | Zabezpiecz każdą właściwość operatorem łączenia z null (`?? "N/A"`). |
| **Duże obrazy** | Dekodowanie może być wolniejsze przy wysokiej rozdzielczości PNG. | Zmniejsz rozmiar obrazu do maksymalnie 1500 px szerokości przed przekazaniem go do czytnika. |
| **Wiele typów kodów** | Obraz może zawierać także kody QR. | Zainicjuj czytnik z `DecodeType.AllSupported` i przefiltruj wyniki po `CodeTypeName`. |

Te wskazówki zwiększają niezawodność przy implementacji **jak odczytywać kod kreskowy** w systemach produkcyjnych.

### Krok 5: Zbuduj pełny program

Poniżej kompletny, samodzielny program konsolowy. Skopiuj go do nowego projektu `.csproj` i uruchom; zdekoduje obraz PDF417 i wypisze wszystkie metadane.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Dlaczego jest to zalecane** – Program realizuje dokładną sekwencję potrzebną do **jak dekodować PDF417**: tworzy czytnik, wywołuje `ReadBarCodes()`, iteruje wyniki i bezpiecznie odczytuje pola rozszerzone. Wszystkie niezbędne dyrektywy `using` są uwzględnione, a kod kompiluje się przy jedynym odwołaniu do pakietu NuGet.

## Jak efektywnie odczytywać obrazy kodów kreskowych

Gdy potrzebujesz wykrywać tylko jeden typ kodu, zamień `DecodeType.MacroPdf417` na `DecodeType.Pdf417`. Jeśli chcesz uniwersalny skaner, który automatycznie wybiera najlepszy algorytm, użyj `DecodeType.AllSupported`. Ta elastyczność pozwala odpowiedzieć na szersze pytanie **jak odczytywać kod kreskowy** w różnych scenariuszach bez zmiany logiki podstawowej.

## Odczytywanie wielu kodów z jednego obrazu

Metoda `ReadBarCodes()` zwraca `BarCodeResultCollection`. Nawet jeśli obraz zawiera tylko jeden symbol PDF417, kolekcja nadal działa, co oznacza, że możesz zawsze pisać kod, który **odczytuje wiele kodów**, bez dodatkowych warunków. Dla obrazów łączących różne symbologie (np. PDF417 + QR) ta sama pętla wyświetli każdy z nich, a Ty możesz filtrować po `result.CodeTypeName`.

### Przykładowy filtr dla

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}