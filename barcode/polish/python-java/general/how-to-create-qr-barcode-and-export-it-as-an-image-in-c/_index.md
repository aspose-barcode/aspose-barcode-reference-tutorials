---
category: general
date: 2026-11-30
description: Dowiedz się, jak tworzyć kod QR, generować obraz kodu QR i włączać kodowanie
  ECI w C#. Przewodnik krok po kroku z pełnym kodem źródłowym.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: pl
lastmod: 2026-11-30
og_description: Utwórz kod QR w C# dzięki temu kompletnemu samouczkowi. Dowiedz się,
  jak wygenerować obraz kodu QR, włączyć kodowanie ECI i wyeksportować wynik.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Tworzenie kodu QR w C# – pełny przewodnik generowania i eksportowania obrazów
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Jak utworzyć kod QR i wyeksportować go jako obraz w C#
url: /pl/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć kod QR i wyeksportować go jako obraz w C#

Jeśli potrzebujesz **utworzyć kod QR** dla kampanii marketingowej, systemu inwentaryzacji lub procesu uwierzytelniania, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Przejdziemy przez generowanie obrazu kodu QR, włączanie ECI dla znaków UTF‑8 oraz eksport wyniku do pliku PNG — wszystko przy użyciu klasy **BarcodeGenerator** z biblioteki Aspose.BarCode.

Po zakończeniu samouczka będziesz mieć gotowy do uruchomienia program w C#, który tworzy wyraźny obraz QR, który możesz osadzić na stronie internetowej, wydrukować na etykiecie lub wysłać e‑mailem. Krok po kroku omówimy także **jak włączyć ECI**, co jest częstym wymogiem, gdy ładunek QR zawiera znaki spoza zestawu ASCII.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.7+)
* Visual Studio 2022 lub dowolne IDE dla C#
* Pakiet NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Nie są potrzebne dodatkowe konfiguracje; biblioteka obsługuje kodowanie QR od razu po zainstalowaniu.

## Krok 1: Utwórz generator kodu QR – rdzeń **create qr barcode**

Pierwszą operacją jest utworzenie instancji `BarcodeGenerator` z typem `EncodeTypes.QR` oraz tekstem, który chcesz zakodować.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Dlaczego ten krok?*  
`BarcodeGenerator` jest punktem wejścia dla wszystkich zadań związanych z tworzeniem kodów kreskowych. Przekazując `EncodeTypes.QR`, informujesz bibliotekę, że ma zbudować macierz QR, a drugi argument dostarcza ładunek. To kluczowy element **create QR barcode**.

## Krok 2: Ustaw rozmiar modułu – poprawia czytelność przy **generate QR code image**

Kod QR składa się z małych kwadratów zwanych modułami. Dostosowanie wymiaru w pikselach (`XDimension.Pixels`) kontroluje, jak duży będzie każdy moduł w końcowym obrazie.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Wartość `4` piksele na moduł daje obraz 200 × 200 px dla typowego krótkiego ładunku, co zapewnia równowagę między rozmiarem pliku a niezawodnością skanowania. Możesz zwiększyć tę wartość dla większych wydruków lub zmniejszyć ją dla kompaktowego wyświetlania na ekranie.

## Krok 3: Włącz kodowanie ECI – odpowiedź na **how to enable eci**

ECI (Extended Channel Interpretation) informuje skaner QR, że dane używają określonego zestawu znaków, np. UTF‑8. Jest to kluczowe, gdy ładunek zawiera znaki akcentowane, emoji lub inne symbole spoza ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Dlaczego włączać ECI?*  
Bez ECI czytnik QR zakłada ISO‑8859‑1, co może uszkodzić tekst wielojęzyczny. Ustawienie `QrEncodeMode` na `ECIEncoding` i wybranie `UTF8` gwarantuje, że zakodowane bajty odpowiadają oryginalnemu ciągowi.

## Krok 4: Zapisz obraz kodu QR – ostatni element **how to export qr**

Po skonfigurowaniu generatora po prostu wywołujesz `Save`. Metoda przyjmuje ścieżkę pliku oraz enum formatu obrazu.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Format PNG zachowuje ostre krawędzie, które preferują skanery. Plik `QrEncodeModeECIEncoding.png` pojawi się w folderze wyjściowym projektu (zwykle `bin\Debug\net6.0`).

## Pełny przykład – od **create qr barcode** do gotowego obrazu

Łącząc wszystkie elementy, otrzymujemy kompletny, samodzielny program:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Oczekiwany wynik

Uruchomienie programu tworzy `UnicodeQr.png`. Otwarcie pliku wyświetla standardową macierz QR, którą po zeskanowaniu smartfonem odczytuje się jako:

```
Пример текста с Unicode 🚀
```

Ponieważ **włączono ECI**, skaner poprawnie wyświetla znaki cyrylicy oraz emoji rakiety.

## Jak generować obraz kodu QR w różnych formatach

Jeśli potrzebujesz JPEG, BMP lub SVG zamiast PNG, po prostu zmień argument `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Wszystkie formaty zachowują te same ustawienia kodowania, więc **how to generate QR** pozostaje spójny niezależnie od typu obrazu.

## Jak wyeksportować QR dla aplikacji webowych

API webowe często zwracają obraz QR jako tablicę bajtów. Możesz dostosować poprzedni kod w następujący sposób:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Ten fragment odpowiada na pytanie **how to export QR** z endpointu po stronie serwera, bez zapisywania na dysku.

## Typowe pułapki i najlepsze praktyki

| Problem | Dlaczego się pojawia | Rozwiązanie |
|---------|----------------------|-------------|
| Skanery zwracają nieczytelny tekst | ECI nie włączono przy ładunku Unicode | Ustaw `QrEncodeMode = ECIEncoding` i `QrECIEncoding = UTF8` |
| Obraz jest rozmyty po skalowaniu | Zbyt mała wartość `XDimension.Pixels` | Zwiększ wymiar w pikselach (np. `6` lub `8`) przed zapisem |
| Ścieżka pliku powoduje `UnauthorizedAccessException` | Próba zapisu poza katalogiem zapisywalnym aplikacji | Użyj ścieżki względnej lub folderu `%TEMP%` |
| Rozmiar pliku PNG jest duży | Duży rozmiar modułu + brak kompresji | Użyj `BarCodeImageFormat.Jpeg` dla kompresji stratnej lub zmniejsz `XDimension` |

### Porada eksperta

Gdy **tworzysz kod QR** do druku na fizycznych nośnikach, generuj format wektorowy (`Svg`) i pozwól drukarce zająć się rasteryzacją. Obrazy wektorowe skalują się bez utraty ostrości, co zapewnia, że kod QR pozostanie skanowalny w dowolnym rozmiarze.

## Kolejne kroki

* **Generuj obraz kodu QR** z własnymi kolorami (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Dodaj logo w centrum QR przy użyciu `generator.Parameters.Barcode.QR.QrLogo`.
* Poznaj inne typy kodów kreskowych (DataMatrix, PDF417) korzystając z tej samej klasy `BarcodeGenerator`.

Opanowując **create QR barcode**, **generate QR code image**, **how to enable ECI** oraz **how to export QR**, możesz osadzać solidne, wielojęzyczne kody QR w dowolnej aplikacji .NET.

---


## Co powinieneś nauczyć się dalej?


Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu oraz wyczerpujące wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Jak wygenerować obraz kodu QR w Pythonie z Aspose.Barcode – pełny przewodnik](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Jak wygenerować kod QR w Javie przy użyciu biblioteki Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Jak utworzyć obraz kodu PDF417 w C# – kompletny przewodnik](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}