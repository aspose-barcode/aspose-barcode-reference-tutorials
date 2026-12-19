---
date: 2026-12-19
description: Dowiedz się, jak tworzyć kod QR w Javie i generować wiele kodów kreskowych
  na jednym obrazie przy użyciu Aspose.BarCode for Java. Zawiera setup, code i troubleshooting.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Generowanie wielu kodów kreskowych na jednym obrazie
og_description: Tworzenie kodu QR w Javie i łączenie kilku typów kodów kreskowych
  w jeden obraz przy użyciu Aspose.BarCode for Java. Ten przewodnik krok po kroku
  pokazuje code snippets, configuration tips i troubleshooting advice, aby zapewnić
  niezawodne generowanie kodów kreskowych.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Tworzenie kodu QR w Javie – generowanie wielu kodów kreskowych na obrazie
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: Tworzenie kodu QR w Javie – generowanie wielu kodów kreskowych na jednym obrazie
url: /pl/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz kod QR w Javie – generuj wiele kodów kreskowych na jednym obrazie

## Wprowadzenie

W tym samouczku dowiesz się **jak utworzyć kod QR w Javie** i połączyć kilka różnych typów kodów kreskowych na jednej płótnie przy użyciu **Aspose.BarCode for Java**. Niezależnie od tego, czy potrzebujesz kompaktowej etykiety QR, kodu kreskowego produktu, czy mieszanki symbologii 2‑D i liniowych, ten przewodnik przeprowadzi Cię przez każdy krok — od konfiguracji projektu po zapisanie ostatecznego połączonego obrazu — abyś mógł od razu rozpocząć integrację generowania kodów kreskowych w swoich aplikacjach Java. Podejście działa na Java 8 i nowszych, a ten sam kod może być ponownie użyty w środowiskach desktop, serwerowych lub Android.

## Szybkie odpowiedzi
- **Jakiej biblioteki powinienem używać?** Aspose.BarCode for Java zapewnia najbardziej kompletny zestaw symbologii.  
- **Czy mogę generować różne typy kodów kreskowych razem?** Tak, możesz mieszać CODE_39, QR, AZTEC i inne na jednej płótnie.  
- **Czy potrzebuję licencji do rozwoju?** Darmowa wersja próbna działa do testów; licencja komercyjna jest wymagana w produkcji.  
- **Która wersja Java jest wspierana?** Java 8 i nowsze są w pełni kompatybilne.  
- **Czy format wyjściowy jest konfigurowalny?** Możesz wyeksportować połączony obraz jako PNG, JPEG, BMP lub TIFF.

## Co to jest utworzenie kodu QR w Javie?

`create QR code java` to proces konwertowania ciągu tekstowego na dwuwymiarową macierz, którą mogą odczytać smartfony lub skanery kodów kreskowych. W Javie macierz ta jest renderowana jako plik obrazu, który może być wyświetlany, drukowany lub osadzany w innych dokumentach. Aspose.BarCode for Java obsługuje kodowanie, poziom korekcji błędów oraz renderowanie pikseli, więc nie musisz samodzielnie zarządzać niskopoziomową manipulacją obrazem.

## Dlaczego używać Aspose.BarCode Java do generowania kodów kreskowych w Javie?

Aspose.BarCode obsługuje ponad 50 symbologii — w tym QR, Data Matrix, Code 128, AZTEC oraz tradycyjne kody liniowe — co czyni go wszechstronną biblioteką kodów kreskowych dla Javy. Renderuje obrazy antyaliasowane do 1200 dpi i może generować pliki rastrowe do 2000 × 2000 pikseli. Czyste API Java działa na dowolnej maszynie JVM, od serwerów lokalnych po kontenery w chmurze.

Dodatkowe korzyści to wyjście w wysokiej rozdzielczości, rozbudowane opcje dostosowywania oraz prosty interfejs API, który działa na wszystkich głównych platformach.

## Prerequisites

- Solidna znajomość podstaw Javy.  
- Zainstalowany i skonfigurowany w `PATH` JDK 8 lub nowszy.  
- Plik JAR Aspose.BarCode for Java (pobierz z oficjalnej strony pobierania Aspose.BarCode for Java).  
- IDE, takie jak IntelliJ IDEA lub Eclipse, do edycji i uruchamiania przykładu.  
- (Opcjonalnie) Plik licencji próbnej, jeśli chcesz ocenić pełny zestaw funkcji bez ograniczeń.

## Importowanie przestrzeni nazw

Instrukcje importu wprowadzają klasy Aspose.BarCode do zakresu, umożliwiając odwoływanie się do nich bez pełnych nazw kwalifikowanych.

- `BarcodeGenerator` to podstawowa klasa tworząca obrazy kodów kreskowych z ciągów danych.  
- `EncodeTypes` to wyliczenie określające, którą symbologię kodu kreskowego wygenerować.  
- `BarCodeImageFormat` definiuje format wyjściowego obrazu dla wygenerowanego kodu kreskowego.

## Krok 1: ustaw katalog zasobów

**Katalog zasobów** to folder w systemie plików, w którym będą zapisywane wszystkie wygenerowane obrazy kodów kreskowych. Zdefiniowanie go raz utrzymuje projekt w porządku i ułatwia usuwanie starych plików.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Krok 2: utwórz kolekcję kodów kreskowych

`HashMap<String, EncodeTypes>` przechowuje ciąg danych każdego kodu kreskowego wraz z symbologią, której chcesz użyć. `HashMap` to kolekcja Javy mapująca klucze na wartości. Ta kolekcja napędza pętlę generowania, która następuje dalej.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Krok 3: generuj obrazy kodów kreskowych

Pętla generująca iteruje po `HashMap`, tworzy `BarcodeGenerator` dla każdego wpisu i wywołuje `generateBarCodeImage()`, aby uzyskać `BufferedImage`.

`BarcodeGenerator` to podstawowa klasa w Aspose.BarCode for Java, która tworzy obrazy kodów kreskowych z ciągów danych.

`BufferedImage` to klasa Javy reprezentująca obraz w pamięci, który później możesz narysować na innym płótnie. Wszystkie obrazy są dodawane do `ArrayList<BufferedImage>` w celu późniejszego łączenia. `ArrayList` to implementacja listy o zmiennym rozmiarze w Javie.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Krok 4: utwórz połączony obraz

Najpierw algorytm oblicza **maksymalną szerokość** spośród wszystkich obrazów kodów kreskowych oraz **całkowitą wysokość** potrzebną do ich pionowego ułożenia z opcjonalnym odstępem. Następnie tworzy `BufferedImage` o tym rozmiarze i rysuje każdy kod kreskowy na płótnie przy użyciu obiektu `Graphics2D`.

`Graphics2D` to klasa Javy zapewniająca możliwości renderowania 2D do rysowania kształtów i obrazów. Ponowne użycie jednej instancji `Graphics2D` minimalizuje narzut alokacji obiektów i poprawia wydajność przy przetwarzaniu dziesiątek kodów kreskowych.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Krok 5: zapisz wynik

Na koniec połączony obraz jest zapisywany na dysku przy użyciu `ImageIO.write`, w formacie, który określiłeś (PNG, JPEG, BMP lub TIFF). `ImageIO.write` zapisuje `BufferedImage` do pliku w wybranym formacie. Ścieżka pliku jest względna względem wcześniej zdefiniowanego katalogu zasobów, co ułatwia odnalezienie wyniku w środowisku programistycznym.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Typowe zastosowania generowania wielu kodów kreskowych

- **Etykiety opakowań** – połącz kod produktu, partii i wysyłki na jednej etykiecie, aby obniżyć koszty druku.  
- **Bilety na wydarzenia** – osadź identyfikatory QR, Data Matrix i Code 128 dla różnych stanowisk skanowania w miejscu wydarzenia.  
- **Zarządzanie zapasami** – wyświetl jednocześnie SKU, dane tagu RFID i numery seryjne, aby szybko przeprowadzić audyt i zapewnić śledzenie.  
- **Etykiety cenowe w handlu detalicznym** – pokaż kod UPC obok kodu QR, który prowadzi do szczegółów produktu online, wszystko na jednej drukowanej kartce.

## Rozwiązywanie problemów i wskazówki

- **Problemy z rozmiarem obrazu** – dostosuj zmienną `offset`, aby zwiększyć lub zmniejszyć odstęp między kodami kreskowymi.  
- **Nieobsługiwana symbologia** – sprawdź, czy Twoja wersja Aspose.BarCode obsługuje żądany typ kodu kreskowego; nowsze wydania dodają dodatkowe kody 2‑D.  
- **Wydajność** – ponownie używaj jednego obiektu `Graphics2D` przy generowaniu wielu obrazów w pętli, aby zminimalizować narzut alokacji obiektów.  
- **Zużycie pamięci** – przy bardzo dużych partiach rozważ zapisywanie każdego kodu kreskowego do pliku tymczasowego i łączenie ich przy użyciu API strumieniowych, aby uniknąć przechowywania wszystkich obiektów `BufferedImage` w pamięci jednocześnie.

## Najczęściej zadawane pytania

**Q: Czy mogę dostosować wygląd poszczególnych kodów kreskowych w wygenerowanym obrazie?**  
A: Tak. Użyj właściwości `BarcodeGenerator`, takich jak `setBarColor`, `setBackgroundColor` i `setXDimension`, aby stylizować każdy kod kreskowy niezależnie przed dodaniem go do płótna.

**Q: Czy Aspose.BarCode jest kompatybilny z różnymi symbologiami kodów kreskowych?**  
A: Zdecydowanie. Biblioteka obsługuje ponad 50 symbologii, w tym CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 i AZTEC, jak pokazano w tym samouczku.

**Q: Jak zintegrować Aspose.BarCode w moim projekcie Java?**  
A: Pobierz plik JAR ze strony pobierania biblioteki Aspose.BarCode for Java, dodaj go do classpath projektu i zaimportuj wymagane przestrzenie nazw, jak pokazano w sekcji „Importowanie przestrzeni nazw”.

**Q: Czy mogę używać Aspose.BarCode w aplikacjach komercyjnych?**  
A: Tak. Kup licencję na stronie zakupu licencji Aspose.BarCode, aby usunąć ograniczenia wersji próbnej i uzyskać pełne wsparcie produkcyjne.

**Q: Czy dostępne są opcje wersji próbnej dla Aspose.BarCode?**  
A: Oczywiście. Bezpłatna licencja próbna jest dostępna na stronie pobierania wersji próbnej Aspose.BarCode, zapewniając pełny dostęp do API w celu oceny.

**Q: Jak wygenerować kod QR w wysokiej rozdzielczości do druku?**  
A: Ustaw właściwość `setResolutionDpi` w `BarcodeGenerator` przed wywołaniem `generateBarCodeImage()`, a następnie zapisz wynik w formacie bezstratnym, takim jak PNG.

**Q: Co zrobić, gdy połączony obraz jest obcięty?**  
A: Sprawdź, czy obliczenia `offset` i rozmiaru płótna prawidłowo uwzględniają wszystkie wysokości kodów kreskowych; zwiększenie wysokości płótna lub zmniejszenie rozmiarów poszczególnych kodów kreskowych rozwiązuje większość problemów z obcięciem.

## Powiązane artykuły

- [Jak utworzyć obraz kodu kreskowego w Javie – Dodaj obramowanie z Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Jak generować kod kreskowy w Javie: zapisywanie do strumieni z Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Jak generować kod kreskowy w Javie i drukować kod kreskowy z Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Ostatnia aktualizacja:** 2026-12-19  
**Testowano z:** Aspose.BarCode for Java 24.11  
**Autor:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}