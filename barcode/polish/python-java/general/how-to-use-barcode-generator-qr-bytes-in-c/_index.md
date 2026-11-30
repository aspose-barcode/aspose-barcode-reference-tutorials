---
category: general
date: 2026-11-30
description: Poradnik generatora kodów QR bajtowych pokazuje, jak zakodować surowe
  dane bajtowe i dostosować rozmiar kodu QR przy użyciu Aspose.BarCode w C#. Naucz
  się krok po kroku.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: pl
lastmod: 2026-11-30
og_description: Samouczek generatora kodów QR bytes wyjaśnia kodowanie surowych bajtów
  i dostosowywanie rozmiaru kodu QR przy użyciu Aspose.BarCode. Zapoznaj się z pełnym
  przykładem w C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Generator kodów kreskowych QR bajtów w C# – pełny przewodnik
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Jak używać bajtów QR generatora kodów kreskowych w C#
url: /pl/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak używać generatora kodów kreskowych QR bytes w C#

Jeśli potrzebujesz pracować z surowymi danymi bajtowymi w kodzie QR, podejście **barcode generator QR bytes** pozwala zakodować dokładnie to, co podasz. Ten samouczek przeprowadzi Cię przez tworzenie kodu QR z tablicy bajtów oraz **dostosowywanie rozmiaru kodu QR** w C#.

Nauczysz się, jak przygotować ładunek bajtowy, skonfigurować generator, dostosować wymiary modułów i zapisać wynik jako obraz. Poradnik zakłada, że masz zainstalowaną bibliotekę Aspose.BarCode for .NET oraz podstawową znajomość składni C#.

## Czego będziesz potrzebować

- .NET 6.0 lub nowszy (kod działa również z .NET Framework 4.6+)
- Aspose.BarCode for .NET (pakiet NuGet `Aspose.BarCode`)
- Dowolne IDE obsługujące C# (Visual Studio, Rider, VS Code itp.)

Posiadanie tych wymagań zapewnia, że przykład skompiluje się bez dodatkowej konfiguracji.

## Jak używać generatora kodów kreskowych QR bytes w C#

Poniżej znajduje się kompletny, gotowy do uruchomienia program, który demonstruje przepływ pracy **barcode generator QR bytes** i pokazuje, jak **dostosować rozmiar kodu QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Wyjaśnienie każdego kroku

1. **Zdefiniuj surowe bajty** – Tablica `rawBytes` zawiera dokładne wartości bajtowe, które mają być reprezentowane w kodzie QR. Tryb *bytes* zapewnia, że żadna konwersja zestawu znaków nie zmieni danych.

2. **Konwertuj na łańcuch** – Aspose.BarCode oczekuje wejścia typu `string`. Pętla w `StringBuilder` rzutuje każdy bajt na `char` i buduje łańcuch bez zmiany wartości podstawowych.

3. **Utwórz `BarcodeGenerator`** – Konstruktor otrzymuje `EncodeTypes.QR`, aby wskazać kod QR, oraz łańcuch `dataToEncode`.

4. **Dostosuj rozmiar kodu QR** – `XDimension.Pixels` określa, ile pikseli zajmuje każdy moduł QR. Zwiększenie tej wartości powiększa kod QR i ułatwia skanowanie na wyświetlaczach o niskiej rozdzielczości. Domyślnie jest to 2 piksele; ustawienie na 4 piksele podwaja całkowity rozmiar.

5. **Ustaw tryb kodowania na Bytes** – `QrEncodeMode.Bytes` informuje generator, że wejście jest surowymi bajtami, a nie tekstem ani danymi liczbowymi.

6. **Dodaj etykietę** – `TwoDDisplayText` umieszcza czytelny dla człowieka podpis pod symbolem QR, co może być przydatne przy debugowaniu lub w interfejsach użytkownika.

7. **Zapisz jako PNG** – Metoda `Save` zapisuje kod QR do pliku. Możesz zmienić format na `Jpeg`, `Bmp` lub `Svg`, używając innej wartości `BarCodeImageFormat`.

#### Oczekiwany wynik

Uruchomienie programu tworzy plik o nazwie **QrEncodeModeBytes.png** w folderze wyjściowym projektu. Obraz zawiera kod QR, który po zeskanowaniu zwraca pierwotną sekwencję bajtów. Pod symbolem pojawia się podpis „Bytes mode”.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="przykład generatora kodów kreskowych QR bytes"}

## Dostosuj rozmiar kodu QR przy użyciu XDimension

Rozmiar kodu QR zależy od dwóch czynników:

| Czynnik                         | Jak dostosować                                 |
|--------------------------------|-----------------------------------------------|
| **Rozmiar piksela modułu**     | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Całkowite wymiary obrazu**   | Użyj `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (opcjonalnie) |

Zwiększenie `Pixels` z domyślnego **2** do **4** (jak w przykładzie) podwaja szerokość i wysokość macierzy QR. Jeśli potrzebujesz kodu QR pasującego do określonego obszaru druku, eksperymentuj z wartościami od **2** do **10**. Większe wartości poprawiają czytelność na ekranach, ale zwiększają rozmiar pliku.

**Wskazówka:** Gdy planujesz osadzenie kodu QR w PDF lub wydruk na etykiecie, ustaw `Pixels` na wartość odpowiadającą docelowemu DPI. Dla druku 300 DPI rozmiar piksela **6** lub **8** zazwyczaj daje ostre rezultaty.

## Obsługa przypadków brzegowych i najczęstsze pytania

- **Co jeśli tablica bajtów jest pusta?**  
  Generator utworzy kod QR, który koduje pusty łańcuch. Skanery nie zwrócą danych, co jest prawidłowym wynikiem. Warto zwalidować wejście przed stworzeniem kodu kreskowego.

- **Czy mogę łączyć bajty z tekstem?**  
  Kody QR obsługują tryby mieszane, ale gdy ustawisz `QrEncodeMode.Bytes`, biblioteka traktuje cały ładunek jako surowe bajty. Aby mieszać, pozostaw tryb `Auto` i pozwól bibliotece zdecydować.

- **Jak zmienić poziom korekcji błędów?**  
  Użyj `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (lub `Medium`, `Quartile`, `Low`). Wyższe poziomy zwiększają odporność na uszkodzenia, ale zmniejszają pojemność danych.

- **Czy format PNG jest obowiązkowy?**  
  Nie. Zastąp `BarCodeImageFormat.Png` przez `Jpeg`, `Bmp` lub `Svg` w zależności od dalszych wymagań.

## Pełny listing źródłowy

Dla wygody, oto cały program w jednym bloku. Skopiuj go do nowego projektu konsolowego, dodaj pakiet NuGet Aspose.BarCode i uruchom.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Podsumowanie

Masz teraz kompletną **barcode generator QR bytes** rozwiązanie, które koduje surowe dane bajtowe i pozwala **dostosować rozmiar kodu QR** poprzez właściwość `XDimension.Pixels`. Dzięki regulacji rozmiaru piksela oraz opcjonalnie poziomu korekcji błędów, możesz generować kody QR spełniające zarówno wymagania wizualne, jak i techniczne.

## Co powinieneś się nauczyć dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, pomagające opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Jak kodować bajty Aztec przy użyciu generatora kodów kreskowych .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Jak używać generowania kodów kreskowych Aspose do dostosowywania rozmiaru kodu w C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Samouczek generatora kodów kreskowych: tworzenie i dostosowywanie kodów](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}