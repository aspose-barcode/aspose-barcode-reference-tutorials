---
category: general
date: 2026-11-30
description: Poznaj sposób tworzenia mikro kodu kreskowego PDF417 w C# oraz generowania
  obrazu kodu kreskowego w C# z pełnym, gotowym do uruchomienia przykładem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create micro PDF417 barcode
- create barcode image C#
- Micro PDF417 C# example
- barcode generator C#
- barcode X‑dimension pixels
language: pl
lastmod: 2026-11-30
og_description: Utwórz mikro kod kreskowy PDF417 w C# i stwórz obraz kodu kreskowego
  w C# dzięki temu kompletnemu samouczkowi, który zawiera pełny kod źródłowy oraz
  wskazówki dotyczące najlepszych praktyk.
og_image_alt: Screenshot of a generated micro PDF417 barcode saved as a PNG file
og_title: Tworzenie mikro‑kodów PDF417 w C# – przewodnik krok po kroku
schemas:
- author: GroupDocs
  dateModified: '2026-11-30'
  description: Learn how to create micro PDF417 barcode in C# and create barcode image
    C# with a complete, runnable example.
  headline: How to create micro PDF417 barcode in C# and generate a barcode image
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Jak utworzyć mikro kod PDF417 w C# i wygenerować obraz kodu kreskowego
url: /pl/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-and-generate-a-barco/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć mikro kod kreskowy PDF417 w C# i wygenerować obraz kodu kreskowego

Jeśli potrzebujesz **utworzyć mikro kod kreskowy PDF417** w aplikacji .NET, ten przewodnik pokaże Ci dokładnie, jak to zrobić oraz jak **utworzyć pliki obrazu kodu kreskowego C#**, które można wykorzystać w raportach, etykietach lub aplikacjach mobilnych. Zobaczysz kompletny, gotowy do uruchomienia przykład, zrozumiesz, dlaczego każde ustawienie ma znaczenie, i nauczysz się dostosowywać kod do różnych wymagań.

Tutorial obejmuje:

* Konfigurację biblioteki generatora kodów kreskowych  
* Ustawienie wymiaru X i liczby kolumn dla symbolu Micro PDF417  
* Zapis wyniku jako plik PNG  
* Wskazówki dotyczące obsługi znaków Unicode i skalowania obrazu  

Nie potrzebujesz dodatkowej dokumentacji – po prostu skopiuj kod, uruchom go i otrzymasz obraz kodu kreskowego na dysku.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.7+)  
* Odwołanie do biblioteki generującej kody kreskowe, która obsługuje Micro PDF417, takiej jak **Aspose.BarCode for .NET** lub **GroupDocs.Barcode**. Przykład używa przestrzeni nazw Aspose, ale wywołania API są podobne w innych bibliotekach.  
* IDE lub edytor, w którym czujesz się komfortowo (Visual Studio, Rider lub VS Code)

## Krok 1: Zainstaluj bibliotekę kodów kreskowych

Dodaj pakiet NuGet do swojego projektu:

```bash
dotnet add package Aspose.BarCode
```

Pakiet udostępnia klasę `BarcodeGenerator`, wyliczenie `EncodeTypes` oraz enum `BarCodeImageFormat` używany później.

## Krok 2: Zainicjalizuj generator i wybierz format Micro PDF417

Tworzenie **mikro kodu kreskowego PDF417** zaczyna się od konstruktora `BarcodeGenerator`. Przekazujesz wartość wyliczenia `EncodeTypes.MicroPdf417` oraz tekst, który chcesz zakodować.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 2: Initialize the generator with Micro PDF417 and the data string
        var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");
```

*Dlaczego to ważne*: `EncodeTypes.MicroPdf417` informuje bibliotekę, że ma wygenerować kompaktową wersję PDF417, idealną dla małych etykiet lub ekranów mobilnych. Ciąg danych może zawierać znaki Unicode; generator automatycznie wybiera odpowiedni tryb kodowania.

## Krok 3: Ustaw wymiar X (szerokość modułu) w pikselach

Wymiar X kontroluje, jak szeroki jest każdy moduł kodu kreskowego. Wartość 2 piksele zapewnia wyraźny, skanowalny obraz przy jednoczesnym zachowaniu małych rozmiarów.

```csharp
        // Step 3: Define the module width (X‑dimension) in pixels
        generator.Parameters.Barcode.XDimension.Pixels = 2;
```

**Wskazówka**: Jeśli potrzebujesz większego kodu kreskowego do druku na plakacie, zwiększ tę wartość do 4 lub 5 pikseli. Obniżenie jej poniżej 1 piksela może spowodować, że kod będzie nieczytelny dla większości skanerów.

## Krok 4: Wybierz liczbę kolumn

Micro PDF417 pozwala określić, ile kolumn ma mieć symbol. Cztery kolumny zapewniają dobrą równowagę między czytelnością a kompaktowością w większości przypadków.

```csharp
        // Step 4: Set the number of columns (4 is a common default)
        generator.Parameters.Barcode.Pdf417.Columns = 4;
```

**Przypadek brzegowy**: Przy kodowaniu bardzo długich ciągów biblioteka może automatycznie zwiększyć liczbę kolumn. Możesz nadpisać to zachowanie, ustawiając także `Rows`, jeśli potrzebny jest stały układ.

## Krok 5: Zapisz kod kreskowy jako obraz PNG

Na koniec zapisz kod kreskowy do pliku. PNG zachowuje ostre krawędzie potrzebne do niezawodnego skanowania.

```csharp
        // Step 5: Save the generated barcode as a PNG file
        string outputPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "MicroPdf417.png");

        generator.Save(outputPath, BarCodeImageFormat.Png);
        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

Po uruchomieniu programu znajdziesz plik `MicroPdf417.png` na pulpicie. Otwierając go, zobaczysz czysty symbol Micro PDF417, który koduje oryginalny tekst Unicode.

## Pełny, gotowy do uruchomienia przykład

Łącząc wszystkie elementy, oto kompletny plik źródłowy, który możesz skopiować do nowego projektu konsolowego:

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialize generator with Micro PDF417 and sample data
            var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, "Åspóse.Barcóde©");

            // Configure visual properties
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            generator.Parameters.Barcode.Pdf417.Columns = 4;    // column count

            // Determine output location (desktop for convenience)
            string outputPath = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
                "MicroPdf417.png");

            // Save as PNG
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"Barcode saved to {outputPath}");
        }
    }
}
```

### Oczekiwany wynik

Uruchomienie programu wypisuje wiersz potwierdzający:

```
Barcode saved to C:\Users\<YourUser>\Desktop\MicroPdf417.png
```

Otwarcie pliku PNG wyświetla kompaktowy kod kreskowy Micro PDF417, który koduje ciąg `Åspóse.Barcóde©`.

## Częste pytania i ich rozwiązania

| Pytanie | Odpowiedź |
|----------|-----------|
| **Czy mogę generować inne formaty obrazu?** | Tak. Zamień `BarCodeImageFormat.Png` na `Jpeg`, `Bmp` lub `Gif` w zależności od wymagań downstream. |
| **Co zrobić, gdy kod kreskowy jest za mały na ekranach o wysokiej rozdzielczości DPI?** | Zwiększ `XDimension.Pixels` lub ustaw `generator.Parameters.Barcode.YDimension.Pixels`, aby kontrolować skalowanie pionowe. |
| **Czy muszę ręcznie ustawiać korekcję błędów?** | Micro PDF417 używa wbudowanej korekcji błędów; biblioteka automatycznie wybiera optymalny poziom w zależności od długości danych. |
| **Jak wstawić PNG do raportu PDF?** | Użyj biblioteki PDF (np. iText7), aby dodać strumień obrazu zwrócony przez `generator.GenerateBarCodeImage()` zamiast najpierw zapisywać go na dysku. |
| **Czy tekst Unicode jest bezpieczny dla wszystkich skanerów?** | Większość nowoczesnych skanerów obsługuje UTF‑8 w PDF417. Jeśli napotkasz problemy kompatybilności, zamień znaki specjalne na ich odpowiedniki ASCII przed kodowaniem. |

## Pro tip: ponowne użycie generatora przy przetwarzaniu wsadowym

Jeśli musisz stworzyć wiele kodów kreskowych (np. dla katalogu produktów), zainicjalizuj `BarcodeGenerator` raz, modyfikuj `generator.CodeText` dla każdego elementu i wywołuj `Save` wielokrotnie. Dzięki temu unikniesz kosztów ponownego tworzenia obiektu i przyspieszysz zadania wsadowe.

```csharp
var generator = new BarcodeGenerator(EncodeTypes.MicroPdf417, string.Empty);
generator.Parameters.Barcode.XDimension.Pixels = 2;
generator.Parameters.Barcode.Pdf417.Columns = 4;

foreach (var product in productList)
{
    generator.CodeText = product.Sku;          // set new data
    string fileName = $"{product.Sku}.png";
    generator.Save(Path.Combine(outputFolder, fileName), BarCodeImageFormat.Png);
}
```

## Zakończenie

Teraz wiesz, jak **utworzyć mikro kod kreskowy PDF417** w C# oraz **utworzyć pliki obrazu kodu kreskowego C#**, które są gotowe do druku, osadzania lub dystrybucji cyfrowej. Przykład demonstruje kluczowe kroki – inicjalizację generatora, konfigurację wymiaru X i liczby kolumn oraz zapis obrazu PNG – a także omawia typowe warianty, takie jak różne formaty obrazu, skalowanie i przetwarzanie wsadowe.

### Co warto zbadać dalej

* **Zeskanuj kod kreskowy** przy użyciu mobilnego SDK (np. ZXing.Net), aby zweryfikować czytelność.  
* **Generuj inne symbole 2‑D** jak QR Code lub Data Matrix, używając tej samej klasy `BarcodeGenerator`.  
* **Dostosuj kolory** ustawiając `generator.Parameters.Barcode.ForeColor` i `BackColor`.  
* **Zintegruj z ASP.NET Core**, aby udostępniać obrazy kodów kreskowych na żądanie przez endpoint API.

Śmiało eksperymentuj z ustawieniami, zamień przykładowy tekst i włącz kod do własnych projektów. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, pomagające opanować dodatkowe funkcje API i poznać alternatywne podejścia implementacyjne w własnych projektach.

- [How to create micro PDF417 barcode and convert it to PNG in C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-convert-it-to-png-in/)
- [Create barcode PNG in C# – full guide to GS1 Micro PDF417](/barcode/english/net/gs1-barcode-encoding/create-barcode-png-in-c-full-guide-to-gs1-micro-pdf417/)
- [How to create micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}