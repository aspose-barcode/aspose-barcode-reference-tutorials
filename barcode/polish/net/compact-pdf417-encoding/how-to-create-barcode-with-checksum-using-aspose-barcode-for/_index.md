---
category: general
date: 2026-12-30
description: Dowiedz się, jak stworzyć kod kreskowy z sumą kontrolną w C#, generując
  kod Macro PDF417, który zawiera metadane na poziomie pliku oraz sumę kontrolną CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: pl
lastmod: 2026-12-30
og_description: Utwórz kod kreskowy z sumą kontrolną w C# przy użyciu Aspose.BarCode.
  Ten samouczek pokazuje, jak skonfigurować kod kreskowy Macro PDF417, ustawić metadane
  i dodać sumę kontrolną CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Tworzenie kodu kreskowego z sumą kontrolną w C# – przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Jak utworzyć kod kreskowy z sumą kontrolną przy użyciu Aspose.BarCode dla C#
url: /pl/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Jak utworzyć kod kreskowy z sumą kontrolną przy użyciu Aspose.BarCode dla C#

Jeśli potrzebujesz **utworzyć kod kreskowy z sumą kontrolną** w aplikacji .NET, ten przewodnik przeprowadzi Cię przez cały proces. Wygenerujesz kod kreskowy Macro PDF417, dodasz metadane na poziomie pliku i osadzisz sumę kontrolną CCITT‑16 — wszystko przy użyciu Aspose.BarCode dla C#.

Generowanie kodu kreskowego zawierającego sumę kontrolną zapewnia integralność danych podczas skanowania kodu przez systemy downstream. Ten tutorial obejmuje wszystko, od konfiguracji projektu po ostateczny obraz PNG, dzięki czemu możesz skopiować kod bezpośrednio do własnego projektu.

## Czego się nauczysz

* Jak zainstalować i odwołać się do biblioteki Aspose.BarCode.  
* Jak skonfigurować **kod kreskowy Macro PDF417** z własnym tekstem.  
* Jak ustawić wygląd kodu kreskowego, np. szerokość modułu i liczbę kolumn.  
* Jak dodać metadane na poziomie pliku (ID pliku, ID segmentu, nazwa pliku itp.).  
* Jak osadzić **sumę kontrolną kodu kreskowego** przy użyciu algorytmu CCITT‑16.  
* Jak zapisać kod kreskowy jako obraz PNG.

## Wymagania wstępne

* .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.6+).  
* Visual Studio 2022 (lub dowolne IDE obsługujące C#).  
* Aktywna licencja NuGet na **Aspose.BarCode** lub darmowy klucz ewaluacyjny.  
* Podstawowa znajomość składni C#.

## Krok 1: Zainstaluj Aspose.BarCode przez NuGet

Otwórz konsolę Package Manager i uruchom:

```powershell
Install-Package Aspose.BarCode
```

Pakiet dodaje przestrzeń nazw `Aspose.BarCode.Generation`, która zawiera klasę `BarcodeGenerator` używaną w całym tym tutorialu.

## Krok 2: Utwórz generator kodu kreskowego dla Macro PDF417

Pierwszy blok kodu tworzy instancję `BarcodeGenerator`, która generuje **kod kreskowy Macro PDF417**. Enum `EncodeTypes.MacroPdf417` informuje bibliotekę, jaką symbologię użyć, a drugi argument dostarcza tekst czytelny dla człowieka.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Dlaczego to ważne:** Inicjalizacja generatora wewnątrz instrukcji `using` zapewnia automatyczne zwolnienie niezarządzanych zasobów (takich jak bufory obrazu).

## Krok 3: Ustaw podstawowy wygląd kodu kreskowego

Dostosowanie szerokości modułu (`XDimension`) oraz liczby kolumn określa ogólny rozmiar i gęstość kodu kreskowego. Te ustawienia są niezbędne, gdy kod musi pasować do określonego rozmiaru etykiety.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Dlaczego to ważne:** Mniejszy `XDimension` tworzy bardziej zwarty kod kreskowy, natomiast większa liczba kolumn zwiększa wymaganą przestrzeń poziomą. Dobierz wartości pasujące do Twojego sprzętu drukującego.

## Krok 4: Zdefiniuj metadane na poziomie pliku dla Macro PDF417

Macro PDF417 umożliwia podzielenie dużego zestawu danych na kilka symboli kodu kreskowego. Pola metadanych (FileId, SegmentId itp.) pozwalają skanerowi odtworzyć oryginalny plik.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Dlaczego to ważne:** Bez odpowiednich metadanych skaner nie może określić kolejności segmentowanych symboli, co prowadzi do utraty danych.

## Krok 5: Dodaj sumę kontrolną i dodatkowe informacje makro

Suma kontrolna weryfikuje integralność zakodowanych danych. Dla Macro PDF417 domyślnym algorytmem jest CCITT‑16, który można ustawić explicite za pomocą właściwości `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Dlaczego to ważne:** Suma kontrolna (`MacroPdf417Checksum`) umożliwia skanerowi wykrycie błędów transmisji. Pozostałe pola (rozmiar pliku, znacznik czasu, nadawca itp.) są opcjonalne, ale często wymagane w systemach logistycznych lub zarządzania dokumentami.

## Krok 6: Zapisz kod kreskowy jako obraz PNG

Na koniec wyeksportuj wygenerowany kod kreskowy do pliku PNG. Możesz zmienić format na JPEG, BMP lub TIFF, zamieniając `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Oczekiwany wynik


## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak utworzyć kod kreskowy macro PDF417 w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [Jak utworzyć obraz kodu PDF417 w C# z opcjami Macro PDF417](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [Jak utworzyć kod PDF417 z Aspose – Kompletny przewodnik krok po kroku](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)