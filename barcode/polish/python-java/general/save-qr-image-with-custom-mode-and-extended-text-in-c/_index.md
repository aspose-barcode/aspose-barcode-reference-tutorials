---
category: general
date: 2026-11-30
description: Zapisz obraz QR w C#, ustawiając tryb QR, dostosowując kod kreskowy i
  tworząc rozszerzony kod QR z tekstem w UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: pl
lastmod: 2026-11-30
og_description: Zapisz obraz QR w C#, ustawiając tryb QR, dostosowując kod kreskowy
  i dodając tekst w UTF‑8, aby utworzyć rozszerzony kod QR.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Zapisz obraz QR w trybie niestandardowym w C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Zapisz obraz QR z niestandardowym trybem i rozszerzonym tekstem w C#
url: /pl/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Zapisz obraz QR z niestandardowym trybem i rozszerzonym tekstem w C#

Jeśli potrzebujesz **zapisz obraz QR** kontrolując tryb kodowania, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Dowiesz się, jak ustawić tryb QR, dostosować wygląd kodu kreskowego oraz stworzyć rozszerzony kod QR, który miesza kilka zestawów znaków — w tym tekst UTF‑8.

Generowanie kodu QR, który zawiera różne kodowania, jest przydatne, gdy chcesz osadzić wielojęzyczne dane w jednym symbolu. Poniższy przykład używa biblioteki Aspose.BarCode for .NET, ale koncepcje mają zastosowanie do dowolnego API generującego QR, które obsługuje rozszerzony kod tekstowy.

## Zapisz obraz QR – przewodnik krok po kroku

Poniższe sekcje przeprowadzą Cię przez każde wymagane działanie. Każdy fragment kodu jest kompletny i gotowy do uruchomienia.

### Wymagania wstępne

- .NET 6.0 lub nowszy (przykład celuje w .NET 6)
- Pakiet NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- IDE lub edytor według wyboru (Visual Studio, VS Code, Rider itp.)

### Pełny kod źródłowy

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Co robi program**

1. **Utwórz builder dla rozszerzonego tekstu kodu QR** – `QrExtCodetextBuilder` pozwala łączyć wiele segmentów ECI (Extended Channel Interpretations).
2. **Dodaj ECIs** dla Windows‑1251, UTF‑8 i UTF‑16BE, pokazując dokładnie **jak dodać UTF8** tekst obok innych kodowań.
3. **Dołącz zwykły tekst** (`"!!!"`), który nie wymaga znacznika ECI.
4. **Zainicjalizuj `BarcodeGenerator`** z `EncodeTypes.QR` i połączonym kodem tekstowym.
5. **Ustaw tryb kodowania QR** na `ExtendedCodetext`, odpowiadając na pytanie **jak ustawić tryb QR**.
6. **Dostosuj kod kreskowy** – rozmiar piksela i tekst wyświetlany pod kodem ilustrują **jak dostosować QR**.
7. **Zapisz obraz QR** jako plik PNG, spełniając główny cel **zapisz obraz QR**.

### Jak ustawić tryb QR dla rozszerzonego kodu tekstowego

Specyfikacja QR definiuje kilka trybów kodowania (Numeric, Alphanumeric, Byte, Kanji). Gdy potrzebujesz mieszać zestawy znaków, musisz włączyć tryb **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Ustawienie tej właściwości informuje generator, aby respektował znaczniki ECI dodane przy pomocy `QrExtCodetextBuilder`. Bez tego trybu biblioteka traktowałaby cały ciąg jako jedną sekwencję bajtów, tracąc zamierzoną wielojęzyczną strukturę.

### Jak dostosować wygląd QR

Dostosowanie kodu QR to coś więcej niż zmiana jego rozmiaru. Możesz kontrolować:

| Property                              | Effect |
|---------------------------------------|--------|
| `XDimension.Pixels`                   | Szerokość pojedynczego modułu QR (piksel) |
| `CodeTextParameters.TwoDDisplayText` | Tekst wyświetlany pod symbolem QR |
| `BarCodeColor` (optional)            | Kolor pierwszoplanowy pasków |
| `BackgroundColor` (optional)         | Kolor wypełnienia tła |

Przykład z kodu:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Te ustawienia dają Ci kod QR, który jest zarówno skanowalny, jak i estetycznie dopasowany do Twojego interfejsu.

### Utwórz rozszerzony kod QR z wieloma kodowaniami

`QrExtCodetextBuilder` abstrahuje niskopoziomową składnię ECI. Każde wywołanie `AddECICodetext` tworzy segment:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – przydatny dla skryptów cyrylicy.
- **UTF‑8** – obejmuje większość współczesnych języków, dlatego często pytasz **jak dodać UTF8**.
- **UTF‑16BE** – wymagany dla niektórych znaków wschodnioazjatyckich.

Gdy wywołasz `GetExtendedCodetext()`, builder zwraca pojedynczy ciąg zawierający odpowiednie znaczniki ECI. Generator QR następnie osadza każdy segment dokładnie tak, jak go zdefiniowałeś.

### Jak dodać tekst UTF‑8 do kodu QR

Dodanie UTF‑8 to jedna linia:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Ponieważ generator QR jest już w trybie **ExtendedCodetext**, segment UTF‑8 jest kodowany przy użyciu właściwego identyfikatora ECI (26). Dzięki temu skanery rozumiejące ECI poprawnie odkodują tekst.

### Zweryfikuj, że obraz został zapisany

Po uruchomieniu programu powinieneś zobaczyć plik o nazwie `QrEncodeModeExtendedCodetext.png` w katalogu wykonywania. Otwarcie pliku ujawnia symbol QR z trzema odrębnymi blokami tekstu zakodowanymi wewnątrz. Skanowanie kodu nowoczesnym czytnikiem QR wyświetla:

```
Aspose
常に先
を行く!!!
```

Jeśli plik jest nieobecny, sprawdź ponownie, czy aplikacja ma uprawnienia do zapisu w docelowym folderze.

## Typowe pułapki i profesjonalne wskazówki

- **Nie zapomnij ustawić `QrEncodeMode`** – bez tego znaczniki ECI są ignorowane, a QR staje się zwykłym strumieniem bajtów.
- **Rozmiar piksela ma znaczenie** – wartość niższa niż 2 px może sprawić, że symbol będzie nieczytelny na wyświetlaczach o niskiej rozdzielczości.
- **UTF‑8 vs UTF‑16** – wybierz UTF‑8, chyba że masz konkretny wymóg użycia UTF‑16, ponieważ UTF‑8 generuje mniejszy symbol QR.
- **Testowanie** – zawsze testuj wygenerowany kod QR przynajmniej w dwóch różnych aplikacjach skanujących (np. Android Camera, ZXing), aby potwierdzić prawidłową interpretację wszystkich segmentów ECI.

## Podsumowanie

Teraz wiesz, jak **zapisz obraz QR** kontrolując tryb QR, dostosowując właściwości wizualne i budując **rozszerzony kod QR**, który miesza kilka kodowań znaków — w tym **jak dodać UTF8** tekst. Pełny przykład demonstruje każdy krok, od budowania rozszerzonego kodu tekstowego po zapisanie ostatecznego pliku PNG.

Od tego momentu możesz eksplorować:

- Dodawanie poziomów korekcji błędów (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Osadzanie logo lub obrazów wewnątrz symbolu QR
- Generowanie innych kodów 2‑D (DataMatrix, Aztec) przy użyciu podobnych technik rozszerzonego tekstu

Śmiało eksperymentuj z różnymi ECI, rozmiarami modułów i kolorami, aby dopasować je do identyfikacji wizualnej Twojej aplikacji. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak zapisać kod kreskowy jako obraz – kompletny przewodnik C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Utwórz obraz kodu kreskowego i zapisz w formacie PNG w C# z Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Jak wygenerować obraz kodu QR w Pythonie z Aspose.Barcode – pełny przewodnik](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}