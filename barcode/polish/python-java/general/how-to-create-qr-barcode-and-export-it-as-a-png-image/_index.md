---
category: general
date: 2026-11-30
description: Utwórz kod QR w C# i zapisz go jako obraz PNG. Dowiedz się, jak generować
  kod QR, generować mikro‑QR oraz tworzyć obraz QR przy użyciu Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: pl
lastmod: 2026-11-30
og_description: Utwórz kod QR w C# i zapisz go jako obraz PNG. Skorzystaj z tego przewodnika
  krok po kroku, aby dowiedzieć się, jak generować QR, generować mikro‑QR i tworzyć
  obraz QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Jak stworzyć kod QR i wyeksportować go jako obraz PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Jak stworzyć kod QR i wyeksportować go jako obraz PNG
url: /pl/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć kod kreskowy QR i wyeksportować go jako obraz PNG

Jeśli potrzebujesz **utworzyć kod kreskowy QR** w aplikacji .NET, ten przewodnik pokazuje dokładnie **jak generować kody QR**, skonfigurować wersję **Micro QR** oraz **utworzyć pliki obrazu QR**, które można wykorzystać w raportach, aplikacjach mobilnych lub materiałach drukowanych. Rozwiązanie działa z najnowszą wersją Aspose.BarCode for .NET (v23.9) i wymaga tylko kilku linii kodu C#.

Zakończysz ten samouczek z gotowym do użycia plikiem PNG, który zawiera Micro QR (M4) kodujący tekst „ASPOSE”. To samo podejście działa dla dowolnego ciągu znaków, dowolnej wersji QR i dowolnego obsługiwanego formatu obrazu.

## Wymagania wstępne

| Wymaganie | Powód |
|-----------|-------|
| .NET 6.0 SDK or later | Zapewnia środowisko uruchomieniowe dla projektów C#. |
| Visual Studio 2022 (or any IDE that supports .NET) | Ułatwia tworzenie projektów i debugowanie. |
| Aspose.BarCode for .NET NuGet package | Dostarcza klasę `BarcodeGenerator` używaną w przykładzie. |
| Write permission to the target folder | Wymagane, aby `qrGenerator.Save(...)` zakończyło się sukcesem. |

Możesz dodać pakiet NuGet za pomocą następującego polecenia CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Jeśli pracujesz w pipeline CI/CD, przypnij wersję pakietu, aby uniknąć nieoczekiwanych zmian łamiących.

## Krok 1: Zainicjalizuj generator kodu kreskowego QR

Pierwsza linia tworzy instancję `BarcodeGenerator`, która wie, że musi wygenerować kod QR (`EncodeTypes.QR`) oraz że zakodowany ładunek to ciąg znaków `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Dlaczego to ważne:**  
`EncodeTypes.QR` informuje bibliotekę, aby użyła symboliki QR. Jeśli pominiesz ten argument, generator przełączy się na domyślną (Code128), a powstały obraz nie będzie możliwy do zeskanowania jako kod QR.

## Krok 2: Zdefiniuj rozmiar modułu (wymiary w pikselach)

Kod QR składa się z kwadratowych modułów. Właściwość `XDimension` kontroluje, ile pikseli zajmuje każdy moduł. Ustawienie jej na `4` daje moduł 4 × 4 piksele, co zapewnia równowagę między czytelnością na ekranie a rozmiarem pliku.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Dlaczego to ważne:**  
Jeśli rozmiar modułu jest zbyt mały (np. 1 piksel), kod może stać się nieczytelny na wyświetlaczach o niskiej rozdzielczości. Natomiast bardzo duży moduł (np. 10 pikseli) zwiększa rozmiar obrazu bez praktycznego zysku.

## Krok 3: Wybierz potrzebną wersję Micro QR

Kody Micro QR występują w czterech wersjach (M1‑M4). Wersja M4 może przechowywać do 35 znaków numerycznych lub 21 znaków alfanumerycznych, co czyni ją idealną dla krótkich identyfikatorów. Poniższa linia wymusza użycie **wersji Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Dlaczego to ważne:**  
Bez wyraźnego ustawienia wersji biblioteka wybiera najmniejszą wersję, która mieści dane. Dla deterministycznych układów — szczególnie gdy potrzebna jest znana liczba modułów do wyrównania z innymi grafikami — określenie `VersionM4` zapewnia te same wymiary za każdym razem.

## Krok 4: Zapisz kod kreskowy jako obraz PNG

Ostatni krok zapisuje wygenerowany kod QR na dysku. PNG jest bezstratny, co zachowuje ostre krawędzie niezbędne do niezawodnego skanowania.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Ważne:** Zastąp `YOUR_DIRECTORY` ścieżką absolutną lub względną, która istnieje na maszynie uruchamiającej kod. Metoda `Save` zgłosi `DirectoryNotFoundException`, jeśli folder nie istnieje.

### Oczekiwany wynik

Po uruchomieniu programu znajdziesz plik o nazwie **QRVersionM4.png** w docelowym folderze. Otworzenie go w dowolnej przeglądarce obrazów pokazuje czysty Micro QR (M4) kodujący słowo „ASPOSE”. Zeskanowanie obrazu smartfonem z czytnikiem QR zwróci ten sam tekst.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Tekst alternatywny obrazu (dla SEO i dostępności):* **Kod kreskowy QR wygenerowany przy użyciu Aspose.BarCode pokazujący, jak utworzyć kod kreskowy QR i zapisać go jako plik PNG**.

## Pełny, działający przykład

Poniżej znajduje się samodzielna aplikacja konsolowa, która łączy wszystkie cztery kroki. Skopiuj kod do nowego pliku `Program.cs`, przywróć pakiety NuGet i uruchom go.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Wyjaśnienie pełnego przykładu**

* Instrukcje `using` importują przestrzeń nazw Aspose.BarCode.
* Cała konfiguracja odbywa się poprzez właściwość `Parameters`, która grupuje ustawienia specyficzne dla kodu kreskowego.
* Metoda `Save` przyjmuje dwa argumenty: nazwę pliku (wraz ze ścieżką) oraz żądany format obrazu (`BarCodeImageFormat.Png`).

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

i tworzy plik obrazu w tym samym folderze co plik wykonywalny.

## Obsługa typowych wariantów

| Sytuacja | Co zmienić | Powód |
|----------|------------|-------|
| **Inny ładunek** | Zastąp `"ASPOSE"` dowolnym ciągiem UTF‑8 (np. `"https://example.com"`). | Kody QR mogą kodować adresy URL, informacje kontaktowe lub dowolny krótki tekst. |
| **Większa wersja QR** | Ustaw `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (lub dowolną wersję nie‑Micro). | Wymagane, gdy dane przekraczają pojemność Micro QR. |
| **Wyższa rozdzielczość** | Zwiększ `XDimension.Pixels` do `6` lub `8`. | Przydatne przy drukowaniu na dużych powierzchniach, gdzie każdy moduł musi być wyraźnie widoczny. |
| **Inny format obrazu** | Użyj `BarCodeImageFormat.Jpeg` lub `BarCodeImageFormat.Bmp`. | JPEG zmniejsza rozmiar pliku do użytku w sieci, BMP może być wymagany przez starsze systemy. |
| **Przezroczyste tło** | Ustaw `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Umożliwia umieszczenie kodu QR na kolorowych elementach UI bez białego pola. |

### Rozważania dotyczące przypadków brzegowych

* **Uprawnienia do katalogu:** Jeśli aplikacja działa pod ograniczonym kontem serwisowym, upewnij się, że docelowy folder ma przyznany dostęp do zapisu.
* **Znaki Unicode:** Aspose.BarCode obsługuje UTF‑8, ale niektóre starsze skanery mogą nie obsługiwać niektórych skryptów. Przetestuj na docelowym sprzęcie skanującym.
* **Automatyczny wybór wersji:** Gdy pomijasz ustawienie `QrVersion`, biblioteka wybiera najmniejszą pasującą wersję. Jest to wygodne przy dynamicznych danych, ale sprawia, że rozmiar końcowego obrazu jest nieprzewidywalny.

## Najlepsze praktyki dla kodu produkcyjnego

1. **Sprawdź długość wejścia** przed przypisaniem go do generatora. Jeśli ciąg przekracza pojemność wybranej wersji, biblioteka zgłosi wyjątek.
2. **Umieść generowanie w bloku `try/catch`**, aby wyświetlić znaczące błędy (np. brak pamięci, nieprawidłowa ścieżka).
3. **Cache'uj generator** jeśli musisz wygenerować wiele kodów QR z tymi samymi ustawieniami; zmienić trzeba tylko ciąg ładunku.
4. **Zwolnij generator** po zakończeniu (implementuje `IDisposable`), aby zwolnić zasoby natywne:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Podsumowanie

Teraz wiesz, jak **utworzyć kod kreskowy QR**, kontrolować jego rozmiar, wybrać wersję **Micro QR** i **utworzyć pliki obrazu QR** w C#. Postępując zgodnie z czterema krokami — inicjalizacją, określaniem rozmiaru modułu, wyborem wersji i zapisem — możesz osadzać kody QR wszędzie tam, gdzie Twoja aplikacja ich potrzebuje, od załączników e‑mail po nakładki na ekranie.

Następnie poznaj powiązane tematy, takie jak **jak generować kody QR** z różnymi poziomami korekcji błędów, osadzanie logotypów wewnątrz symboli QR lub masowe generowanie obrazów QR z listy CSV. Każdy z nich opiera się na podstawach omówionych tutaj i może być zaimplementowany przy użyciu tego samego API Aspose.BarCode.

Śmiało eksperymentuj z większymi modułami, alternatywnymi formatami lub dynamicznymi źródłami danych. Jeśli napotkasz pytania, dokumentacja Aspose.BarCode oraz fora społecznościowe oferują szczegółowe przykłady i wskazówki rozwiązywania problemów. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak utworzyć obraz kodu kreskowego przy użyciu Aspose.Barcode – przewodnik krok po kroku](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Utwórz obraz kodu kreskowego i zapisz w formacie PNG w C# przy użyciu Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Jak utworzyć kod kreskowy micro PDF417 i wygenerować PNG w C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}