---
category: general
date: 2026-12-19
description: Dowiedz się, jak zapisywać obrazy kodów kreskowych w C# oraz jak ustawiać
  proporcje dla kodów DataBar Stacked Omnidirectional, korzystając z pełnego, działającego
  przykładu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: pl
lastmod: 2026-12-19
og_description: Jak zapisać obrazy kodów kreskowych w C# oraz jak ustawić proporcje
  dla kodów DataBar Stacked Omnidirectional – przewodnik krok po kroku z pełnym kodem.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Jak zapisać obrazy kodów kreskowych i ustawić proporcje w C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Jak zapisać obrazy kodów kreskowych i ustawić proporcje w C#
url: /pl/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak zapisać obrazy barcode i ustawić proporcje w C#

Jeśli potrzebujesz **jak zapisać barcode** w C#, ten przewodnik pokaże Ci dokładne kroki. Omówimy także **jak ustawić aspect ratio** dla kodów DataBar Stacked Omnidirectional, abyś mógł kontrolować gęstość wizualną generowanych symboli. Po zakończeniu tutorialu będziesz mieć dwa pliki PNG — każdy z innym aspect ratio — zapisane w wybranym przez Ciebie folderze.

Ten tutorial zakłada, że masz aktualną wersję biblioteki Aspose.BarCode for .NET oraz podstawową znajomość C#. Nie są wymagane żadne zewnętrzne usługi; wszystko działa lokalnie. Nauczysz się:

* Bezpiecznie definiować katalog wyjściowy.
* Generować kod DataBar Stacked Omnidirectional z przykładowymi danymi.
* Dostosowywać najmniejszą szerokość kreski (X‑Dimension) dla wyraźnego renderowania.
* Zmieniać **aspect ratio** symbolu DataBar.
* Zapisywać kod kreskowy jako pliki PNG przy użyciu właściwego formatu obrazu.

---

## Jak zapisać obrazy barcode w C#

Pierwszym krokiem jest przygotowanie środowiska do zapisywania plików. Poniższy kod tworzy folder wyjściowy, jeśli jeszcze nie istnieje, a następnie inicjalizuje generator kodów kreskowych.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Dlaczego to jest ważne:**  
*Tworzenie folderu programowo* zapobiega `FileNotFoundException` podczas wywoływania `Save`. Ustawienie `XDimension` kontroluje minimalną szerokość kreski, co bezpośrednio wpływa na czytelność zapisanego obrazu.

---

## Jak ustawić aspect ratio dla kodów DataBar

Symbologia DataBar pozwala kontrolować stosunek wysokości do szerokości poprzez właściwość **AspectRatio**. Zmiana tej wartości wpływa na „wysokość” kodu kreskowego bez zmiany zakodowanych danych.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Dlaczego warto ustawić aspect ratio:**  
Domyślne aspect ratio może powodować, że kod wygląda zbyt ściśnięcie dla niektórych skanerów lub procesów drukowania. Dostosowując współczynnik, możesz:

* Zwiększyć pionową przestrzeń dla lepszej tolerancji skanera (`AspectRatio = 30`).
* Zmniejszyć pionową przestrzeń, gdy potrzebna jest kompaktowa etykieta (`AspectRatio = 15`).

**Wskazówka na wypadek skrajnych wartości:** Wartości poza zakresem 10‑40 mogą powodować zniekształcenia lub błędy renderowania. Zawsze testuj wygenerowany obraz na docelowym skanerze.

---

## Pełny, gotowy do uruchomienia przykład

Poniżej znajduje się kompletny program, który możesz skopiować, wkleić i uruchomić. Zawiera wszystkie niezbędne dyrektywy `using`, obsługę folderu, konfigurację kodu kreskowego oraz logikę zapisu.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Oczekiwany wynik**

Uruchomienie programu tworzy dwa pliki PNG w `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – stosunkowo kompaktowy kod kreskowy.
* `DatabarAspectRatio30.png` – wyższy kod kreskowy z większym pionowym odstępem.

Oba pliki zawierają te same zakodowane dane `(01)12345678901231` i mogą być odczytane przez dowolny czytnik obsługujący DataBar.

---

## Typowe pułapki i praktyczne wskazówki

| Problem | Jak uniknąć / naprawić |
|-------|--------------------|
| **Folder wyjściowy nie istnieje** | Użyj `Directory.CreateDirectory` jak pokazano; jest idempotentny. |
| **Brak wystarczających uprawnień do zapisu** | Zapisz w lokalizacji dostępnej dla użytkownika (np. Pulpit lub `Environment.SpecialFolder.MyDocuments`). |
| **Nieprawidłowy format obrazu** | `BarCodeImageFormat.Png` tworzy obrazy bezstratne; przełącz na `Jpeg` tylko jeśli rozmiar pliku jest krytyczny. |
| **Aspect ratio poza zakresem** | Trzymaj wartość między 10 a 40; przetestuj na swoim skanerze, aby znaleźć optymalny współczynnik. |
| **Kod kreskowy jest rozmyty** | Zwiększ `XDimension.Pixels` (np. do 3 lub 4) dla wyższej rozdzielczości, szczególnie w mediach drukowanych. |

---

## Podsumowanie

Teraz wiesz **jak zapisać barcode** w C# oraz **jak ustawić aspect ratio** dla symboli DataBar Stacked Omnidirectional. Pełny przykład pokazuje przygotowanie folderu, tworzenie kodu kreskowego, manipulację aspect‑ratio i zapisywanie pliku — wszystko w jednym, samodzielnym programie.

Od tego momentu możesz eksplorować:

* Generowanie innych typów kodów kreskowych (`EncodeTypes.QR`, `EncodeTypes.Code128` itd.).
* Eksport do dodatkowych formatów (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Dynamiczne dostosowywanie `XDimension` w zależności od rozdzielczości wyjścia.
* Integrację wygenerowanych obrazów w PDF‑ach lub raportach.

Śmiało eksperymentuj z różnymi aspect ratio i formatami obrazu, aby dopasować je do wymagań skanowania w Twoim projekcie. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, pomagające opanować dodatkowe funkcje API i poznać alternatywne podejścia implementacyjne w własnych projektach.

- [How to generate barcode image in C# with DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [How to create barcode image and adjust its aspect ratio in C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [How to save barcode images in C# using the BarcodeGenerator API](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}