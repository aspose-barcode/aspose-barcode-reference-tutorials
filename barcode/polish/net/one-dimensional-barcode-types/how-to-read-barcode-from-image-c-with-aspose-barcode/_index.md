---
category: general
date: 2026-12-03
description: Odczytaj kod kreskowy z obrazu w C# przy użyciu Aspose.BarCode. Postępuj
  zgodnie z tym przewodnikiem krok po kroku, aby dekodować kody Macro PDF417 w .NET.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcode from image c#
- Aspose.BarCode
- Macro PDF417 decoding
- BarCodeReader C#
- C# barcode decoding
language: pl
lastmod: 2026-12-03
og_description: Odczytaj kod kreskowy z obrazu w C# przy użyciu Aspose.BarCode. Ten
  przewodnik przeprowadzi Cię przez dekodowanie kodów Macro PDF417, kompletny kod
  oraz najlepsze praktyki.
og_image_alt: Screenshot of a C# console app decoding a barcode image
og_title: Odczyt kodu kreskowego z obrazu w C# – kompletny samouczek Aspose.BarCode
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Read barcode from image C# using Aspose.BarCode. Follow this step‑by‑step
    guide to decode Macro PDF417 barcodes in .NET.
  headline: How to read barcode from image C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- image processing
title: Jak odczytać kod kreskowy z obrazu w C# przy użyciu Aspose.BarCode
url: /pl/net/one-dimensional-barcode-types/how-to-read-barcode-from-image-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak odczytać kod kreskowy z obrazu w C# przy użyciu Aspose.BarCode

Jeśli potrzebujesz **odczytać kod kreskowy z obrazu w C#**, ten tutorial pokazuje gotowe rozwiązanie. Nauczysz się, jak wczytać plik PNG, wywołać `BarCodeReader` z Aspose.BarCode oraz wyodrębnić metadane Macro PDF417, na których opiera się wiele systemów wysyłkowych i magazynowych.

Odczytywanie kodów kreskowych z obrazów to powszechne zadanie w logistyce, handlu detalicznym i zarządzaniu dokumentami. Po zakończeniu tego przewodnika będziesz mieć aplikację konsolową, która wypisuje typ kodu, zdekodowany tekst oraz identyfikator pliku Macro dla każdego symbolu Macro PDF417 znalezionego na obrazie.

## Co obejmuje ten tutorial

* Dokładny pakiet NuGet wymagany do dekodowania kodów kreskowych.  
* Jak skonfigurować `BarCodeReader` do wykrywania **Macro PDF417**.  
* Krok po kroku kod z komentarzami wyjaśniającymi *dlaczego* każda linia istnieje.  
* Porady dotyczące obsługi wielu kodów kreskowych na jednym obrazie oraz rozwiązywania typowych problemów.  

**Wymagania wstępne**

* Zainstalowany .NET 6.0 SDK lub nowszy.  
* Podstawowa znajomość projektów konsolowych w C#.  
* Dostęp do pliku obrazu zawierającego kod kreskowy (np. `ExtPDF417Meta.png`).  

Jeśli masz już te elementy, możesz od razu rozpocząć kodowanie.

## Krok 1: Zainstaluj pakiet Aspose.BarCode

Otwórz terminal w katalogu projektu i uruchom:

```bash
dotnet add package Aspose.BarCode
```

Pakiet dostarcza klasę `BarCodeReader` oraz wyliczenie `DecodeType` używane później w tutorialu. Jednorazowa instalacja udostępnia bibliotekę całemu rozwiązaniu.

## Krok 2: Utwórz nową aplikację konsolową

Utwórz nowy projekt konsolowy, aby przykład był odizolowany:

```bash
dotnet new console -n BarcodeDemo
cd BarcodeDemo
```

To polecenie generuje `Program.cs` oraz plik projektu, który domyślnie celuje w .NET 6.0.

## Krok 3: Dodaj kod odczytujący kod kreskowy

Zastąp zawartość `Program.cs` poniższym kompletnym przykładem. Każdy region jest oznaczony, aby wyjaśnić jego przeznaczenie.

```csharp
using System;
using Aspose.BarCode.BarCodeImage;
using Aspose.BarCode.ReadRecognition;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -------------------------------------------------
            // 1️⃣ Specify the path to the barcode image.
            // -------------------------------------------------
            // Update this string to point at your own PNG/JPEG/TIFF file.
            string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

            // -------------------------------------------------
            // 2️⃣ Initialize BarCodeReader for Macro PDF417 barcodes.
            // -------------------------------------------------
            // DecodeType.MacroPdf417 tells the library to look for
            // the extended Macro PDF417 fields (File ID, Segment ID, etc.).
            using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // -------------------------------------------------
                // 3️⃣ Iterate through each detected barcode.
                // -------------------------------------------------
                // The ReadBarCodes method returns an IEnumerable<BarCodeResult>.
                foreach (BarCodeResult result in reader.ReadBarCodes())
                {
                    // Output basic information.
                    Console.WriteLine($"Code Type: {result.CodeTypeName}");
                    Console.WriteLine($"Code Text: {result.CodeText}");

                    // -------------------------------------------------
                    // 4️⃣ Access Macro PDF417 specific metadata.
                    // -------------------------------------------------
                    // The Extended property holds format‑specific data.
                    // For Macro PDF417 we can read the File ID, Segment ID,
                    // and other optional fields.
                    Console.WriteLine($"Macro File ID: {result.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"Macro Segment ID: {result.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"Macro Segment Count: {result.Extended.Pdf417.MacroPdf417SegmentCount}");

                    // Add a separator for readability when multiple barcodes exist.
                    Console.WriteLine(new string('-', 40));
                }
            }

            // -------------------------------------------------
            // 5️⃣ Keep the console window open.
            // -------------------------------------------------
            Console.WriteLine("Decoding finished. Press any key to exit.");
            Console.ReadKey();
        }
    }
}
```

### Dlaczego każdy element ma znaczenie

* **`DecodeType.MacroPdf417`** – Bez tego flagi czytnik potraktowałby kod jako zwykły PDF417 i zignorował pola makro.  
* **`result.Extended.Pdf417`** – Obiekt `Extended` udostępnia rozszerzenia specyficzne dla formatu; w przypadku Macro PDF417 zapewnia identyfikator pliku, który łączy wiele segmentów.  
* **instrukcja `using`** – Gwarantuje, że zasoby natywne (uchwyty plików, bufory obrazu) zostaną szybko zwolnione, co zapobiega wyciekom pamięci w usługach działających długo.  

## Krok 4: Zbuduj i uruchom aplikację

Skompiluj projekt:

```bash
dotnet build
```

Uruchom ją:

```bash
dotnet run
```

Zakładając, że obraz zawiera prawidłowy symbol Macro PDF417, powinieneś zobaczyć wyjście podobne do:

```
Code Type: MacroPdf417
Code Text: https://example.com/invoice/12345
Macro File ID: 42
Macro Segment ID: 1
Macro Segment Count: 3
----------------------------------------
Decoding finished. Press any key to exit.
```

Jeśli nie wykryto żadnego kodu kreskowego, sprawdź, czy ścieżka do obrazu jest poprawna i czy kod jest wystarczająco wyraźny do rozpoznania optycznego. Zwiększenie kontrastu obrazu lub konwersja do odcieni szarości często poprawia wskaźniki wykrywania.

## Krok 5: Obsługa wielu kodów kreskowych na jednym obrazie (opcjonalnie)

Niektóre etykiety wysyłkowe zawierają kilka symboli Macro PDF417 obok siebie. Ta sama pętla `foreach` już przetwarza każdy wynik, ale możesz chcieć zebrać je w listę do późniejszej agregacji:

```csharp
var macroBarcodes = new List<BarCodeResult>();
foreach (BarCodeResult result in reader.ReadBarCodes())
{
    macroBarcodes.Add(result);
}

// Example: concatenate all decoded texts.
string combinedText = string.Join("; ", macroBarcodes.Select(r => r.CodeText));
Console.WriteLine($"Combined Text: {combinedText}");
```

Ten wzorzec pozwala traktować obraz jako kontener powiązanych danych, co jest typowym scenariuszem w systemach skanowania wsadowego.

## Profesjonalne wskazówki i typowe pułapki

* **Jakość obrazu ma znaczenie** – Aspose.BarCode działa najlepiej przy minimalnej rozdzielczości 300 dpi. Użyj edytora obrazu, aby zwiększyć rozdzielczość skanów o niskiej jakości przed przekazaniem ich do czytnika.  
* **Określ właściwy `DecodeType`** – Jeśli przełączysz się na standardowy PDF417, zamień `DecodeType.MacroPdf417` na `DecodeType.Pdf417`. Biblioteka wtedy zignoruje pola makro.  
* **Bezpieczeństwo wątków** – Instancje `BarCodeReader` nie są bezpieczne wątkowo. Twórz osobny czytnik dla każdego wątku przy równoległym dekodowaniu obrazów.  
* **Egzekwowanie licencji** – Tryb darmowej oceny dodaje mały znak wodny do wyniku dekodowania. Zastosuj ważną licencję Aspose, aby usunąć go w środowisku produkcyjnym.  

## Zakończenie

Teraz wiesz, jak **odczytać kod kreskowy z obrazu w C#** przy użyciu Aspose.BarCode, skonfigurować czytnik dla Macro PDF417 oraz wyodrębnić zarówno tekst czytelny dla człowieka, jak i metadane makro. Pełny, działający kod demonstruje najlepsze praktyki, takie jak zwalnianie zasobów, szczegółowe logowanie oraz opcjonalna obsługa wielu kodów kreskowych.

Następnie, poznaj powiązane tematy, takie jak **dekodowanie kodów kreskowych w C#** dla QR kodów, DataMatrix lub Code128, zmieniając wyliczenie `DecodeType`. Możesz także zintegrować tę logikę z API ASP.NET Core, aby udostępniać usługi skanowania kodów kreskowych w czasie rzeczywistym dla aplikacji mobilnych lub portali internetowych. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i zbadać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak odczytać kod kreskowy macro PDF417 w C# przy użyciu Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Jak dekodować kody PDF417 w C# i odczytać obraz kodu kreskowego w C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)
- [Generowanie obrazu kodu PDF417 przy użyciu Aspose.BarCode w C# – przewodnik krok po kroku](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-pdf417-in-c-step-by-step-gu/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}