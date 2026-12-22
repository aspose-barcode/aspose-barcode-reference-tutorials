---
category: general
date: 2026-12-22
description: Jak wygenerować obraz kodu kreskowego przy użyciu Aspose.BarCode dla
  .NET. Dowiedz się, jak utworzyć kod PDF417 z polami MacroPdf417 i zapisać go jako
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: pl
lastmod: 2026-12-22
og_description: Jak wygenerować obraz kodu kreskowego i utworzyć plik PNG MacroPdf417
  przy użyciu Aspose.BarCode dla .NET. Śledź ten kompletny, krok po kroku poradnik.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Jak wygenerować obraz kodu kreskowego przy użyciu Aspose.BarCode – przewodnik
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Jak wygenerować obraz kodu kreskowego przy użyciu Aspose.BarCode w C#
url: /pl/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wygenerować obraz kodu kreskowego przy użyciu Aspose.BarCode w C#

Jeśli potrzebujesz **jak wygenerować obraz kodu kreskowego** w ramach przepływu pracy automatyzacji dokumentów, ten przewodnik pokaże Ci dokładne kroki. Dowiesz się także, **jak utworzyć dane kodu pdf417**, które spełniają specyfikację MacroPdf417, wszystko w jednym, samodzielnym programie C#.

Generowanie obrazu kodu kreskowego jest powszechnym wymaganiem przy tworzeniu etykiet wysyłkowych, systemów inwentaryzacji lub dokumentów zabezpieczonych. Pod koniec tego samouczka będziesz mieć działającą aplikację konsolową, która zapisuje plik PNG zawierający w pełni skonfigurowany symbol MacroPdf417.

## Wymagania wstępne

Przed rozpoczęciem upewnij się, że masz:

* .NET 6.0 SDK lub nowszy zainstalowany  
* Visual Studio 2022 (lub dowolne IDE obsługujące .NET)  
* Aktywną licencję na **Aspose.BarCode for .NET** (bezpłatna wersja próbna wystarczy do rozwoju)

Dodaj pakiet NuGet Aspose.BarCode do swojego projektu:

```bash
dotnet add package Aspose.BarCode
```

Pakiet udostępnia klasę `BarcodeGenerator` używaną w całym tym samouczku.

## Przegląd MacroPdf417

MacroPdf417 jest rozszerzeniem standardowego kodu kreskowego PDF417 2‑D. Umożliwia podzielenie dużego ładunku danych na wiele symboli kodu kreskowego, a następnie ich ponowne złożenie. Ustawione pola makro — identyfikator pliku, identyfikator segmentu, łączna liczba segmentów itp. — pozwalają skanerowi rozpoznać zależności pomiędzy symbolami.

Aspose.BarCode udostępnia te pola poprzez grupę właściwości `Parameters.Barcode.Pdf417`, więc wystarczy przypisać wartości; biblioteka zajmuje się kodowaniem i obliczaniem sumy kontrolnej.

## Krok 1: Jak wygenerować obraz kodu kreskowego – utwórz generator

Pierwszym krokiem jest utworzenie instancji `BarcodeGenerator` dla symboliki **MacroPdf417** i podanie tekstu, który ma zostać zakodowany. Tekst może zawierać znaki Unicode, które biblioteka obsługuje od razu.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Dlaczego to ważne:** Utworzenie generatora z odpowiednim `EncodeTypes` informuje silnik, aby traktował dane jako symbol MacroPdf417. Ciąg Unicode pokazuje, że biblioteka potrafi obsłużyć znaki nie‑ASCII bez dodatkowych kroków.

## Krok 2: Jak wygenerować obraz kodu kreskowego – określ podstawowy wygląd

Czytelny kod kreskowy wymaga odpowiedniego rozmiaru modułu i liczby kolumn. Właściwość `XDimension` kontroluje szerokość pojedynczego modułu (najmniejszego paska lub przerwy). Dostosowanie `Columns` wpływa na ogólny kształt i pojemność danych.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Porada:** `XDimension` o wartości 2 punktów dobrze sprawdza się przy PNG wyświetlanych na ekranie. Zwiększ tę wartość dla wydruków w wysokiej rozdzielczości.

## Krok 3: Jak utworzyć kod PDF417 – ustaw pola specyficzne dla MacroPdf417

MacroPdf417 wymaga kilku pól pomocniczych. Pola te są opcjonalne w zwykłym PDF417, ale obowiązkowe dla symbolu z włączonym makrem, gdy zamierzasz podzielić dane na wiele kodów kreskowych.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Dlaczego każde pole jest ważne:**  
> * `MacroPdf417FileID` jednoznacznie identyfikuje cały zestaw danych we wszystkich segmentach.  
> * `MacroPdf417SegmentID` informuje dekoder, którą część sekwencji reprezentuje ten symbol.  
> * `MacroPdf417SegmentsCount` pozwala skanerowi wiedzieć, kiedy zebrano pełny zestaw.  
> * `MacroPdf417Checksum` dodaje możliwość wykrywania błędów, szczególnie przy dużych plikach.

Jeśli pominiesz któreś z tych pól, wygenerowany kod kreskowy nadal będzie prawidłowym PDF417, ale nie zostanie rozpoznany jako symbol makro przez zgodne czytniki.

## Krok 4: Jak wygenerować obraz kodu kreskowego – zapisz plik PNG

Na koniec zapisz kod kreskowy do pliku graficznego. Aspose.BarCode obsługuje PNG, JPEG, BMP, GIF i TIFF. PNG jest bezstratny i idealny do dalszego przetwarzania.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Powstały plik, **MacroPdf417.png**, zawiera wyraźny, wysokokontrastowy symbol MacroPdf417 gotowy do druku lub osadzenia w plikach PDF.

## Pełny, działający przykład

Skopiuj poniższy kod do nowego projektu konsolowego (`dotnet new console`) i uruchom go. Program tworzy plik PNG w folderze wyjściowym projektu.



## Co powinieneś się nauczyć dalej?

Następujące samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wygenerować obraz kodu PDF417 przy użyciu Aspose.BarCode w .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Jak wygenerować obraz kodu kreskowego z MacroPdf417 w C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Jak utworzyć mikro kod PDF417 i wygenerować PNG w C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}