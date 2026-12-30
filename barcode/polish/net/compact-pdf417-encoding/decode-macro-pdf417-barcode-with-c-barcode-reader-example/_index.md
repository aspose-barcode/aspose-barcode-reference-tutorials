---
category: general
date: 2026-12-30
description: Zdekoduj makro kod PDF417 przy użyciu przykładu czytnika kodów kreskowych
  w C#, który pokazuje, jak wyodrębnić wszystkie pola makro PDF417 z obrazu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: pl
lastmod: 2026-12-30
og_description: Zdekoduj kod kreskowy macro PDF417 przy użyciu przykładu czytnika
  kodów kreskowych w C#. Postępuj zgodnie z przewodnikiem krok po kroku, aby odczytać
  wszystkie metadane Macro PDF417 z obrazu.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Dekodowanie makro‑kodów PDF417 w C# – kompletny przykład czytnika
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Dekodowanie makro PDF417 przy użyciu przykładu czytnika kodów kreskowych w
  C#
url: /pl/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Odczyt makro‑PDF417 kodu kreskowego w przykładzie czytnika kodów w C#  

Jeśli potrzebujesz **odkodować makro‑PDF417 kod kreskowy** w aplikacji .NET, ten tutorial pokaże Ci kompletny, gotowy do uruchomienia przykład czytnika kodów w C#. Zobaczysz, jak skonfigurować czytnik, iterować po wykrytych symbolach i pobrać wszystkie rozszerzone właściwości Macro PDF417, takie jak identyfikator pliku, identyfikator segmentu, suma kontrolna i znacznik czasu.  

Odczyt danych macro‑PDF417 jest powszechny przy skanowaniu etykiet wysyłkowych, kart pokładowych lub dowolnych dokumentów, które dzielą duży ładunek na wiele symboli. Ten przewodnik obejmuje cały przepływ pracy, abyś mógł zintegrować rozwiązanie z systemem punktu sprzedaży, aplikacją mobilną do skanowania lub przetwarzaniem wsadowym w back‑office.  

![Proces odczytu makro‑PDF417 kodu kreskowego w C#](placeholder.png "Proces odczytu makro‑PDF417 kodu kreskowego w C#")  

## Wymagania wstępne  

* .NET 6.0 SDK lub nowszy (kod działa również z .NET Framework 4.7+)  
* Środowisko IDE dla C# (Visual Studio, Rider lub VS Code z rozszerzeniem C#)  
* Pakiet NuGet **GroupDocs.Barcode**, który dostarcza `BarCodeReader`, `DecodeType` oraz grupę właściwości `Extended.Pdf417`  
* Plik obrazu zawierający makro‑PDF417 kod kreskowy (przykład używa `ExtPDF417Meta.png`)  

> **Wskazówka:** Jeśli nie masz przykładowego obrazu, wygeneruj go za pomocą darmowego generatora makro‑PDF417 online i zapisz jako PNG.  

## Krok 1: Zainstaluj bibliotekę kodów kreskowych  

Otwórz terminal w folderze projektu i uruchom:  

```bash
dotnet add package GroupDocs.Barcode
```  

## Krok 2: Utwórz nowy projekt konsolowy  

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```  

## Krok 3: Dodaj ścieżkę do obrazu i zainicjalizuj czytnik  

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```  

### Dlaczego to działa  

* **`DecodeType.MacroPdf417`** informuje bibliotekę, aby szukała wariantu makro, który zawiera dodatkowe metadane poza standardowym ładunkiem PDF417.  
* **`result.Extended.Pdf417`** udostępnia dodatkowe pola zdefiniowane w standardzie ISO/IEC 15438 dla symboli makro. Bezpośredni dostęp eliminuje potrzebę ręcznego parsowania.  

## Krok 4: Zbuduj i uruchom przykład  

```bash
dotnet run
```  

Powinieneś zobaczyć wyjście podobne do poniższego (wartości zależą od obrazu źródłowego):  

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```  

Konsola wyświetla zarówno czytelny dla człowieka ładunek (`CodeText`), jak i każdą **rozszerzoną właściwość Macro PDF417**. Teraz możesz przechowywać te wartości w bazie danych, weryfikować sumę kontrolną lub ponownie składać podzielone pliki.  

## Przykład czytnika kodów w C#: obsługa wielu symboli  

W rzeczywistych scenariuszach pojedynczy obraz może zawierać kilka symboli Macro PDF417 (np. dokument wielostronicowy). Ta sama pętla `foreach` już przetwarza każdy symbol, ale możesz chcieć pogrupować je według `MacroPdf417FileId`, aby odtworzyć oryginalne dane.  

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```  

**Wyjaśnienie**  

* Słownik używa identyfikatora segmentu jako klucza, co zapewnia prawidłową kolejność.  
* `OrderBy` zapewnia, że segmenty są łączone w kolejności określonej w specyfikacji kodu kreskowego.  
* Ten wzorzec jest zalecanym sposobem odtworzenia dużej wiadomości podzielonej na wiele symboli Macro PDF417.  

## Typowe pułapki i jak ich unikać  

| Problem | Dlaczego się pojawia | Rozwiązanie |
|-------|----------------|-----|
| **Brak wyników** | Obraz jest zbyt rozmyty lub `DecodeType` jest ustawiony na `Pdf417` zamiast `MacroPdf417`. | Upewnij się, że przekazujesz `DecodeType.MacroPdf417` i dostarczasz obraz o wysokiej rozdzielczości (≥300 dpi). |
| **Rozszerzone właściwości są null** | Wersja biblioteki jest starsza niż rozszerzenia specyficzne dla makro. | Zaktualizuj do najnowszego pakietu GroupDocs.Barcode. |
| **Nieprawidłowa kolejność segmentów** | Poleganie na kolejności zwracanej przez `ReadBarCodes()` zamiast na identyfikatorze segmentu. | Użyj identyfikatora segmentu (`MacroPdf417SegmentId`) do sortowania, jak pokazano powyżej. |
| **Niezgodność sumy kontrolnej** | Uszkodzony kod kreskowy lub niezgodny poziom korekcji błędów. | Sprawdź `MacroPdf417Checksum` względem obliczonej sumy kontrolnej; jeśli nie pasuje, poproś o ponowne zeskanowanie obrazu. |

## Rozszerzanie przykładu  

Możesz połączyć czytnik makro z innymi typami dekodowania w jednym wywołaniu:  

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```  

Jest to przydatne, gdy etykieta łączy kod QR dla szybkiego dostępu do URL i blok Macro PDF417 dla dużych danych. Pokazuje również, jak możesz **odczytywać kod kreskowy w C#** w wielu symbologiach bez tworzenia osobnych czytników.  

## Zakończenie  

## Co powinieneś się nauczyć dalej?  

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.  

- [tutorial czytnika kodów w C# – odczyt makro‑PDF417 krok po kroku przy użyciu GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)  
- [Generowanie kodu kreskowego w C# z makro‑PDF417 – pełny przykład](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)  
- [Jak odczytać makro‑PDF417 kod kreskowy w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)