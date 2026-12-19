---
category: general
date: 2026-12-19
description: Dowiedz się, jak tworzyć obraz kodu kreskowego w C# — generować kod kreskowy,
  ustawiać kolumny, ustawiać wiersze i zapisywać pliki PNG przy użyciu Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: pl
lastmod: 2026-12-19
og_description: Szybko utwórz obraz kodu kreskowego w C#. Ten samouczek pokazuje,
  jak wygenerować kod kreskowy, ustawić kolumny, ustawić wiersze i zapisać pliki PNG
  przy użyciu Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Tworzenie obrazu kodu kreskowego w C# – przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Jak utworzyć obraz kodu kreskowego w C# przy użyciu Aspose.BarCode
url: /pl/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć obraz kodu kreskowego w C# z Aspose.BarCode

Jeśli potrzebujesz **utworzyć obraz kodu kreskowego** w aplikacji .NET, ten przewodnik pokaże Ci kompletną, gotową do uruchomienia rozwiązanie. Zobaczysz, jak **wygenerować kod kreskowy**, dostosować liczbę kolumn, zmienić liczbę wierszy oraz zapisać wyniki jako pliki PNG — wszystko przy użyciu biblioteki Aspose.BarCode dla C#.

Generowanie kodów kreskowych jest powszechnym wymogiem w systemach inwentaryzacji, platformach biletowych i terminalach punktu sprzedaży. Po zakończeniu tego samouczka będziesz mieć dwa pliki PNG (`DatabarCols4.png` i `DatabarRows3.png`), które ilustrują, jak kontrolować układ kodu DataBar Expanded Stacked.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 SDK lub nowszy (kod działa także z .NET Framework 4.6+)
* Visual Studio 2022 lub dowolne IDE obsługujące C#
* Odwołanie NuGet do **Aspose.BarCode** (bezpłatna wersja próbna wystarcza do rozwoju)

Pakiet możesz dodać z linii poleceń:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Jeśli planujesz generować wiele kodów kreskowych w partii, ponownie używaj jednej instancji `BarcodeGenerator` i zmieniaj tylko różniące się parametry. To zmniejsza przydziały pamięci.

## Krok 1: Skonfiguruj folder wyjściowy

Najpierw zdecyduj, gdzie będą zapisywane pliki PNG. Poniższy kod tworzy katalog, jeśli nie istnieje.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Krok 2: Utwórz generator kodów kreskowych i wygeneruj bazowy kod kreskowy

Krok **jak wygenerować kod kreskowy** używa `EncodeTypes.DatabarExpandedStacked`. Ten typ obsługuje konfigurację kolumn i wierszy, które zmodyfikujemy później.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Krok 3: Jak ustawić kolumny – skonfiguruj 4 kolumny

Kod DataBar może być podzielony na wiele kolumn. Domyślnie jest to 1 kolumna, ale możesz to zmienić za pomocą właściwości `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Dlaczego kolumny są ważne:** Więcej kolumn rozkłada dane w poziomie, co może być przydatne, gdy kod musi zmieścić się na szerokiej etykiecie lub gdy urządzenia skanujące oczekują określonego układu.

## Krok 4: Jak ustawić wiersze – skonfiguruj 3 wiersze

Po zapisaniu obrazu z dostosowanymi kolumnami możesz zmienić liczbę wierszy. Krok **jak ustawić wiersze** demonstruje to.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Dlaczego wiersze są ważne:** Dodanie wierszy układa kod pionowo, co może zmniejszyć całkowitą szerokość obrazu i poprawić czytelność na wąskich powierzchniach.

## Krok 5: Pełny kod źródłowy do szybkiego kopiowania

Poniżej znajduje się kompletny, samodzielny program. Skopiuj go do nowego projektu konsolowego (`dotnet new console`) i uruchom. Dwa pliki PNG pojawią się w folderze `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Oczekiwany wynik

Uruchomienie programu wypisuje komunikaty w konsoli podobne do:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Otwórz dwa pliki PNG, aby zobaczyć różnicę wizualną:

* **DatabarCols4.png** – jeden wiersz podzielony na cztery poziome kolumny.  
* **DatabarRows3.png** – te same dane ułożone w trzech pionowych wierszach.

Oba obrazy są prawidłowymi **obrazami kodów kreskowych**, które mogą być odczytane przez dowolny standardowy czytnik DataBar.

## Częste pytania i przypadki brzegowe

| Pytanie | Odpowiedź |
|----------|--------|
| *Czy mogę użyć innego typu kodu kreskowego?* | Tak. Zamień `EncodeTypes.DatabarExpandedStacked` na dowolny obsługiwany typ (np. `EncodeTypes.Code128`). Ustawienia kolumn/wierszy mają zastosowanie tylko do rodzin DataBar. |
| *Co zrobić, jeśli potrzebuję innego formatu obrazu?* | Zmień `BarCodeImageFormat.Png` na `Jpeg`, `Bmp` lub `Gif`. Metoda `Save` automatycznie obsłuży konwersję. |
| *Czy muszę zwolnić generator?* | `BarcodeGenerator` implementuje `IDisposable`. W długotrwałej usłudze opakuj go w blok `using` lub wywołaj `Dispose()` po zakończeniu. |
| *Jak ustawić rozmiar obrazu?* | Użyj `barcodeGenerator.Parameters.Image.Width` i `Height` przed wywołaniem `Save`. |
| *Czy wersja próbna jest wystarczająca do produkcji?* | Wersja próbna usuwa znak wodny i jest odpowiednia do rozwoju. Zakup licencję, aby używać w środowisku produkcyjnym. |

## Podsumowanie

Teraz wiesz, jak **utworzyć pliki obrazu kodu kreskowego** w C# przy użyciu Aspose.BarCode, jak **wygenerować kod kreskowy**, jak **ustawić kolumny** oraz jak **ustawić wiersze**. Pełny przykład demonstruje cały przepływ pracy od konfiguracji projektu po zapisane pliki PNG.

Następnie możesz zbadać:

* Dodawanie własnych **kolorów kodu kreskowego** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Osadzanie kodu kreskowego w PDF przy użyciu Aspose.PDF
* Generowanie wielu kodów kreskowych w pętli dla masowej etykietowania inwentarza

Miłego kodowania i zachęcamy do eksperymentowania z innymi symbologiami kodów kreskowych oraz ustawieniami obrazu!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu oraz wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Jak ustawić kolumny i wiersze kodu kreskowego przy użyciu C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Jak wygenerować kod kreskowy, ustawić niestandardowy rozmiar i zapisać obraz w C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Jak utworzyć obraz kodu kreskowego z Aspose.Barcode w C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}