---
category: general
date: 2026-11-30
description: Dowiedz się, jak generować kod kreskowy PDF417 w C# i zmniejszyć jego
  rozmiar. Ten krok po kroku poradnik pokazuje, jak ustawić rozmiar kodu kreskowego
  i zapisać obraz.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: pl
lastmod: 2026-11-30
og_description: Szybko generuj kod kreskowy PDF417 w C#. Skorzystaj z tego przewodnika,
  aby dowiedzieć się, jak wygenerować obraz kodu kreskowego, zmniejszyć jego rozmiar
  i ustawić rozmiar kodu dla optymalnych rezultatów.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Generowanie kodu kreskowego PDF417 w C# – pełny przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Jak wygenerować kod kreskowy PDF417 w C# – kompletny przewodnik
url: /pl/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wygenerować kod kreskowy PDF417 w C# – kompletny przewodnik

Jeśli potrzebujesz **wygenerować kod kreskowy PDF417** dla biletu mobilnego, karty identyfikacyjnej lub etykiety inwentaryzacyjnej, ten samouczek pokaże Ci dokładnie, jak to zrobić. Zobaczysz, jak wygenerować obraz kodu kreskowego, zmniejszyć jego rozmiar i ustawić dokładne wymiary kodu kreskowego przy użyciu zaledwie kilku linii kodu C#.

W kolejnych sekcjach dowiesz się, jak skonfigurować generator kodów kreskowych, dostosować wymiary modułu, wybrać liczbę kolumn, włączyć tryb kompaktowy oraz ostatecznie zapisać wynik jako plik PNG. Nie są wymagane żadne zewnętrzne narzędzia — wystarczy biblioteka Aspose.BarCode for .NET (lub dowolne kompatybilne API) oraz środowisko programistyczne .NET.

---

## Czego będziesz potrzebować

Przed rozpoczęciem upewnij się, że masz:

* .NET 6.0 lub nowszy (kod działa z .NET Core i .NET Framework)
* Odwołanie do pakietu NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Podstawową znajomość składni C# oraz Visual Studio (lub wybranego IDE)

Te wymagania zapewniają, że kod kompiluje się bez dodatkowej konfiguracji.

---

## Generowanie kodu kreskowego PDF417 w C# (pierwszy krok)

Pierwszym krokiem jest utworzenie instancji `BarcodeGenerator` i określenie typu `EncodeTypes.Pdf417`. To informuje bibliotekę, której symbologię użyć.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Dlaczego to ważne*: Utworzenie generatora z `EncodeTypes.Pdf417` automatycznie wybiera właściwe zasady kodowania dla PDF417, który jest stosowanym liniowym kodem kreskowym zdolnym do przechowywania dużych ilości danych.

---

## Jak ustawić rozmiar kodu kreskowego – dostosowanie wymiarów modułu

Wizualny rozmiar kodu kreskowego jest determinowany przez **wymiar modułu (X)**, który definiuje szerokość najmniejszego elementu. Możesz kontrolować go w pikselach:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Ustawienie `XDimension.Pixels` na **2** daje kompaktowy, ale czytelny kod kreskowy. Większe wartości zwiększają całkowitą szerokość, natomiast mniejsze wartości sprawiają, że kod jest bardziej zwarty. Dostosuj tę wartość do DPI drukarki lub rozdzielczości ekranu.

---

## Jak wygenerować obraz kodu kreskowego – wybór kolumn i formatu

PDF417 umożliwia określenie liczby kolumn, co wpływa na równowagę wysokości i szerokości kodu kreskowego. Mniej kolumn daje wyższy kod, więcej kolumn sprawia, że jest szerszy.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Po skonfigurowaniu kolumn możesz wygenerować obraz w dowolnym obsługiwanym formacie (PNG, JPEG, BMP itp.). PNG jest bezstratny i dobrze sprawdza się w większości scenariuszy UI.

---

## Jak zmniejszyć rozmiar kodu kreskowego – włączenie trybu kompaktowego

Gdy potrzebny jest mniejszy rozmiar, włącz **tryb kompaktowy** poprzez przycięcie kodu kreskowego. Usuwa to niepotrzebne wypełnienie i zmniejsza ostateczny rozmiar obrazu bez uszczerbku na integralności danych.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Wskazówka*: Tryb kompaktowy jest szczególnie przydatny w aplikacjach mobilnych, gdzie przestrzeń ekranu jest ograniczona.

---

## Zapisywanie wygenerowanego kodu kreskowego – ostatni krok

Na koniec zapisz kod kreskowy do pliku. Metoda `Save` przyjmuje ścieżkę pliku oraz enum formatu obrazu.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Po uruchomieniu programu, `CompactPdf417.png` będzie zawierał wyraźny kod PDF417, który respektuje ustawienia rozmiaru, które zdefiniowałeś.

---

## Pełny, gotowy do uruchomienia przykład

Połączenie wszystkich elementów daje samodzielny program, który możesz skopiować, wkleić i uruchomić:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Oczekiwany wynik**: Konsola wypisuje ścieżkę pliku, a obraz PNG wyświetla kompaktowy kod PDF417, który koduje ciąg znaków `"Åspóse.Barcóde©"`.

---

## Częste pytania i obsługa przypadków brzegowych

| Pytanie | Odpowiedź |
|----------|--------|
| *Co zrobić, jeśli dane zawierają więcej znaków niż może pomieścić pojedynczy symbol PDF417?* | PDF417 automatycznie dzieli dane na wiele wierszy. Możesz zwiększyć `Columns` lub pozwolić bibliotece obsłużyć przepełnienie wierszy. |
| *Czy mogę zmienić poziom korekcji błędów?* | Tak. Użyj `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Wyższe poziomy zwiększają nadmiarowość, ale także rozmiar. |
| *Jak wygenerować kod kreskowy z przezroczystym tłem?* | Ustaw `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` przed wywołaniem `Save`. |
| *Czy Unicode jest obsługiwany?* | Zdecydowanie. Przykład używa znaków takich jak `Å` i `©`. Biblioteka koduje je wewnętrznie przy użyciu UTF‑8. |
| *Co zrobić, jeśli potrzebuję JPEG zamiast PNG?* | Zastąp `BarCodeImageFormat.Png` przez `BarCodeImageFormat.Jpeg`. Dostosuj jakość za pomocą `barcodeGenerator.Parameters.Image.JpegQuality`. |

Te odpowiedzi przewidują scenariusze „co jeśli”, które programiści często napotykają przy pracy z generowaniem kodów kreskowych.

---

## Najlepsze praktyki i wskazówki dotyczące wydajności

* **Ponownie używaj generatora**, jeśli musisz tworzyć wiele kodów kreskowych w pętli — zmieniaj tylko właściwość `CodeText` zamiast tworzyć nowy obiekt.
* **Cache'uj wartości XDimension** przy generowaniu kodów kreskowych dla tego samego DPI drukarki, aby uniknąć ponownego obliczania rozmiaru.
* **Waliduj dane wejściowe** przed kodowaniem; PDF417 zgłasza wyjątek w przypadku null lub pustych ciągów.
* **Zwalniaj obiekty** po zakończeniu (np. otocz generator blokiem `using`), aby szybko zwolnić zasoby natywne.

---

## Kolejne kroki

Teraz, gdy wiesz **jak wygenerować obraz kodu kreskowego**, **jak zmniejszyć rozmiar kodu kreskowego** oraz **jak ustawić rozmiar kodu kreskowego**, możesz zgłębiać powiązane tematy:

* **Osadzanie kodu kreskowego w PDF** – użyj Aspose.PDF, aby umieścić PNG bezpośrednio na stronie dokumentu.
* **Skanowanie kodów PDF417** – zintegrować `BarcodeReader` z Aspose.BarCode, aby odczytać właśnie utworzony obraz.
* **Dynamiczne generowanie kodów kreskowych w ASP.NET Core** – zwróć PNG jako odpowiedź HTTP do renderowania w locie.

Każde z tych rozszerzeń opiera się na koncepcjach omówionych w tym przewodniku i zwiększa użyteczność Twojego przepływu pracy z kodami kreskowymi.

---

## Podsumowanie

Masz teraz kompletną, gotową do produkcji metodę **generowania kodu kreskowego PDF417** w C#. Konfigurując wymiary modułu, liczbę kolumn i tryb kompaktowy, kontrolujesz **jak ustawić rozmiar kodu kreskowego** i **jak zmniejszyć rozmiar kodu kreskowego**, a wywołanie `Save` pokazuje **jak wygenerować obraz kodu kreskowego** w formacie PNG. Eksperymentuj z różnymi ustawieniami, integruj kod w swoich usługach i ciesz się niezawodnym generowaniem kodów kreskowych bez zewnętrznych narzędzi.

## Co warto się nauczyć dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wygenerować kod kreskowy PDF417 w C# i ustawić rozmiar kodu kreskowego](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Jak wygenerować kod kreskowy PDF417 w C# – przewodnik krok po kroku](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Jak wygenerować mikro kod kreskowy PDF417 w C# – przewodnik krok po kroku](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}