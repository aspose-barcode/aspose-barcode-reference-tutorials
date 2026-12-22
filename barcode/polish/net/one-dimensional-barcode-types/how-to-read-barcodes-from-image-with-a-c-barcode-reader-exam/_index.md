---
category: general
date: 2026-12-22
description: Dowiedz się, jak odczytywać kody kreskowe z obrazu w C#, korzystając
  z pełnego przykładu czytnika kodów kreskowych obsługującego pola Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: pl
lastmod: 2026-12-22
og_description: Odczytuj kody kreskowe z obrazu w C# przy użyciu pełnego przykładu
  czytnika kodów. Postępuj zgodnie z przewodnikiem krok po kroku, aby zdekodować Macro
  PDF417 i uzyskać dostęp do rozszerzonych pól.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Odczytywanie kodów kreskowych z obrazu w C# – kompletny przykład czytnika
  kodów kreskowych
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Jak odczytać kody kreskowe z obrazu za pomocą przykładu czytnika kodów kreskowych
  w C#
url: /pl/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak odczytywać kody kreskowe z obrazu przy użyciu przykładu czytnika kodów kreskowych w C#

Jeśli potrzebujesz **odczytywać kody kreskowe z obrazu** w aplikacji .NET, ten przewodnik pokazuje gotowy do uruchomienia przykład czytnika kodów kreskowych w C#. Po zakończeniu tutorialu będziesz mieć program konsolowy, który dekoduje kod Macro PDF417, wypisuje podstawowe dane i wyodrębnia rozszerzone pola Macro PDF417.

Odczytywanie kodów kreskowych z obrazu jest częstym wymaganiem w systemach inwentaryzacji, digitalizacji dokumentów oraz aplikacjach mobilnego skanowania. Prezentowane podejście działa z każdym plikiem obrazu obsługiwanym przez bibliotekę kodów kreskowych i może być dostosowane do innych symbologii.

## Wymagania wstępne

Przed rozpoczęciem upewnij się, że masz:

* .NET 6 SDK lub nowszy zainstalowany (kod kompiluje się również z .NET Framework 4.7.2+)
* Środowisko programistyczne C# takie jak Visual Studio 2022, Visual Studio Code lub Rider
* Pakiet NuGet **Aspose.BarCode for .NET** (udostępnia klasy `BarCodeReader`, `DecodeType` i `BarCodeResult`)
* Plik obrazu zawierający kod Macro PDF417 (np. `MacroPdf417.png`)

Dodaj bibliotekę do swojego projektu przy użyciu następującego polecenia:

```bash
dotnet add package Aspose.BarCode
```

## Odczytywanie kodów kreskowych z obrazu – konfiguracja czytnika

Utwórz nowy projekt konsolowy i odwołaj się do biblioteki kodów kreskowych.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Otwórz `Program.cs` i dodaj wymagane dyrektywy `using`:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Te przestrzenie nazw udostępniają klasy `BarCodeReader`, `DecodeType` oraz klasy wynikowe, których będziesz używać.

## Krok 1: Zainicjalizuj czytnik kodów kreskowych w C# dla obrazu Macro PDF417

Utwórz instancję `BarCodeReader`, która wskazuje na plik obrazu i informuje bibliotekę, jaką symbologię ma szukać.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Dlaczego to ważne*: Określenie `DecodeType.MacroPdf417` ogranicza skanowanie do formatu Macro PDF417, co poprawia wydajność i zapobiega fałszywym trafieniom z innymi typami kodów kreskowych.

## Krok 2: Zdekoduj wszystkie kody kreskowe znajdujące się na obrazie

Pojedynczy obraz może zawierać wiele symboli Macro PDF417. Przejdź przez kolekcję zwróconą przez `ReadBarCodes()`, aby obsłużyć każdy z nich.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` zwraca `IEnumerable<BarCodeResult>`, które możesz bezpiecznie iterować wewnątrz bloku `using`.

## Krok 3: Wyświetl podstawowe informacje o kodzie kreskowym

Wewnątrz pętli wypisz najczęstsze pola: nazwę typu oraz zdekodowany tekst.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` podaje dokładną symbologię (np. „MacroPdf417”), natomiast `CodeText` zawiera surowe dane zakodowane w kodzie kreskowym.

## Krok 4: Uzyskaj dostęp do specyficznych rozszerzonych pól Macro PDF417

Macro PDF417 dodaje metadane, które pomagają odtworzyć dokumenty wielosegmentowe. SDK Aspose.BarCode udostępnia te pola za pośrednictwem właściwości `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Dlaczego te pola są przydatne*  

* **MacroPdf417FileID** jednoznacznie identyfikuje logiczny plik we wszystkich segmentach.  
* **MacroPdf417SegmentID** wskazuje numer kolejny bieżącego segmentu.  
* **MacroPdf417SegmentCount** określa, ile segmentów należy do pliku.  
* **MacroPdf417FileName** przechowuje oryginalną nazwę pliku, którą można wykorzystać przy odtwarzaniu.

## Pełny działający przykład

Poniżej znajduje się pełny plik `Program.cs`, który łączy wszystkie kroki. Zastąp `YOUR_DIRECTORY` rzeczywistą ścieżką do swojego obrazu.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [samouczek czytnika kodów kreskowych w C# – odczyt kodów Macro PDF417 krok po kroku przy użyciu GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Jak odczytać kod macro PDF417 w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Jak dekodować kody PDF417 w C# i odczytywać obraz kodu kreskowego w C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}