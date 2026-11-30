---
category: general
date: 2026-11-30
description: Μάθετε πώς να αποκωδικοποιείτε γραμμωτούς κώδικες PDF417 σε C# με το
  Aspose.BarCode. Αυτός ο οδηγός βήμα‑βήμα δείχνει επίσης πώς να διαβάζετε εικόνες
  γραμμωτών κωδίκων και να διαβάζετε πολλαπλούς γραμμωτούς κώδικες αποδοτικά.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: el
lastmod: 2026-11-30
og_description: Πώς να αποκωδικοποιήσετε γραμμωτούς κώδικες PDF417 σε C# χρησιμοποιώντας
  το Aspose.BarCode. Ακολουθήστε αυτόν τον οδηγό για να μάθετε πώς να διαβάζετε εικόνες
  γραμμωτών κωδίκων και να διαβάζετε πολλαπλούς γραμμωτούς κώδικες σε ένα μόνο βήμα.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Πώς να αποκωδικοποιήσετε γραμμωτούς κώδικες PDF417 σε C# – γρήγορος, πλήρης
  οδηγός
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Πώς να αποκωδικοποιήσετε γραμμωτούς κώδικες PDF417 σε C# – πλήρης οδηγός
url: /el/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αποκωδικοποιήσετε τους κωδικούς PDF417 σε C# – πλήρης οδηγός

Αν χρειάζεστε να μάθετε **πώς να αποκωδικοποιήσετε PDF417** κωδικούς σε μια εφαρμογή .NET, αυτό το tutorial σας παρέχει μια έτοιμη προς εκτέλεση λύση. Θα δείτε ακριβώς πώς να διαβάζετε εικόνες κωδικών, να εξάγετε τα εκτεταμένα μεταδεδομένα Macro PDF417, και **να διαβάζετε πολλαπλούς κωδικούς** από την ίδια εικόνα.

Το παράδειγμα χρησιμοποιεί τη βιβλιοθήκη Aspose.BarCode .NET, η οποία υποστηρίζει την πλήρη προδιαγραφή PDF417, συμπεριλαμβανομένων των επεκτάσεων Macro PDF417 που μεταφέρουν πληροφορίες σε επίπεδο αρχείου. Στο τέλος αυτού του οδηγού θα μπορείτε να ενσωματώσετε τον κώδικα σε οποιοδήποτε έργο C# και να ξεκινήσετε αμέσως την αποκωδικοποίηση κωδικών PDF417.

## Προαπαιτούμενα

* .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
* Μια πρόσφατη έκδοση του πακέτου NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Ένα αρχείο εικόνας που περιέχει έναν κωδικό Macro PDF417 (π.χ. `ExtPDF417Meta.png`)
* Βασική εξοικείωση με εφαρμογές κονσόλας C#

Δεν απαιτούνται πρόσθετα SDK ή εξωτερικά εργαλεία.

## Πώς να αποκωδικοποιήσετε κωδικούς PDF417 – βήμα‑βήμα

Οι παρακάτω ενότητες περνούν βήμα προς βήμα από κάθε μέρος της διαδικασίας. Η κύρια λέξη-κλειδί εμφανίζεται στον τίτλο για να ικανοποιήσει το SEO, ενώ οι δευτερεύουσες λέξεις-κλειδιά ενσωματώνονται φυσικά στο κείμενο.

### Βήμα 1: Δημιουργήστε ένα `BarCodeReader` για μια εικόνα Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Γιατί αυτό το βήμα είναι σημαντικό** – Η κλάση `BarCodeReader` είναι το σημείο εισόδου για **πώς να διαβάσετε κωδικούς** δεδομένα. Με τη μεταβίβαση του `DecodeType.MacroPdf417` λέτε στη μηχανή να αναζητήσει τη μορφή PDF417 **και** τις επεκτάσεις Macro, οι οποίες μεταφέρουν μεταδεδομένα σε επίπεδο αρχείου όπως τα IDs τμημάτων και οι χρονικές σφραγίδες.

### Βήμα 2: Διαβάστε όλους τους κωδικούς που βρέθηκαν στην εικόνα

Το Macro PDF417 μπορεί να ενσωματώσει αρκετά τμήματα σε μία εικόνα, επομένως πρέπει να επαναλάβετε τα αποτελέσματα.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Πώς αυτό αντιμετωπίζει το “read multiple barcodes”** – Η μέθοδος `ReadBarCodes()` επιστρέφει μια συλλογή, όχι μόνο ένα μοναδικό αποτέλεσμα. Αυτή είναι η προτεινόμενη μέθοδος για **να διαβάζετε πολλαπλούς κωδικούς** όταν εμφανίζονται μαζί (π.χ. στοίβα κωδικών PDF417).

### Βήμα 3: Εξαγωγή βασικών πληροφοριών και μεταδεδομένων Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Εξήγηση** – Κάθε `BarCodeResult` περιέχει τα γενικά πεδία (`CodeTypeName`, `CodeText`) καθώς και ένα αντικείμενο `Extended.Pdf417` που αποθηκεύει τα μεταδεδομένα Macro PDF417. Αυτές οι ιδιότητες σας επιτρέπουν να ανασυνθέσετε το αρχικό αρχείο που χωρίστηκε σε πολλά τμήματα PDF417.

#### Αναμενόμενη έξοδος κονσόλας

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Αν η εικόνα περιέχει τρία τμήματα, ο βρόχος θα εκτυπώσει τρία παρόμοια μπλοκ, το καθένα με διαφορετικό `MacroPdf417SegmentID`.

### Βήμα 4: Διαχείριση ακραίων περιπτώσεων και κοινών παγίδων

| Κατάσταση | Τι πρέπει να προσέξετε | Συνιστώμενη διόρθωση |
|-----------|------------------------|----------------------|
| **Δεν βρέθηκε κωδικός** | Η `ReadBarCodes()` επιστρέφει μια κενή συλλογή. | Ελέγξτε `if (!barcodeReader.ReadBarCodes().Any())` και καταγράψτε ένα φιλικό μήνυμα. |
| **Κατεστραμμένο τμήμα** | Ορισμένα πεδία (π.χ. `MacroPdf417Checksum`) μπορεί να είναι `null`. | Προστατέψτε κάθε ιδιότητα με τον τελεστή συνένωσης null (`?? "N/A"`). |
| **Μεγάλες εικόνες** | Η αποκωδικοποίηση μπορεί να είναι πιο αργή σε PNG υψηλής ανάλυσης. | Αλλάξτε το μέγεθος της εικόνας σε μέγιστο πλάτος 1500 px πριν τη δώσετε στον αναγνώστη. |
| **Πολλαπλοί τύποι κωδικών** | Η εικόνα μπορεί επίσης να περιέχει QR κωδικούς. | Αρχικοποιήστε τον αναγνώστη με `DecodeType.AllSupported` και φιλτράρετε τα αποτελέσματα κατά `CodeTypeName`. |

Αυτές οι συμβουλές βελτιώνουν την αξιοπιστία όταν υλοποιείτε τη λογική **πώς να διαβάσετε κωδικούς** σε παραγωγικά συστήματα.

### Βήμα 5: Συναρμολόγηση του πλήρους προγράμματος

Παρακάτω βρίσκεται η πλήρης, αυτόνομη εφαρμογή κονσόλας. Αντιγράψτε την σε ένα νέο `.csproj` και εκτελέστε την· θα αποκωδικοποιήσει την εικόνα PDF417 και θα εκτυπώσει κάθε κομμάτι μεταδεδομένων.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Γιατί αυτή είναι η προτεινόμενη προσέγγιση** – Το πρόγραμμα ακολουθεί την ακριβή ακολουθία που απαιτείται για **πώς να αποκωδικοποιήσετε PDF417**: δημιουργήστε τον αναγνώστη, καλέστε `ReadBarCodes()`, επαναλάβετε τα αποτελέσματα και αποκτήστε με ασφάλεια πρόσβαση στα επεκταμένα πεδία. Όλες οι απαιτούμενες οδηγίες `using` είναι παρούσες και ο κώδικας μεταγλωττίζεται με μια μόνο αναφορά NuGet.

## Πώς να διαβάζετε εικόνες κωδικών αποδοτικά

Όταν χρειάζεστε μόνο την ανίχνευση ενός τύπου κωδικού, αντικαταστήστε το `DecodeType.MacroPdf417` με `DecodeType.Pdf417`. Εάν θέλετε έναν καθολικό σαρωτή που επιλέγει αυτόματα τον καλύτερο αλγόριθμο, χρησιμοποιήστε το `DecodeType.AllSupported`. Αυτή η ευελιξία σας επιτρέπει να απαντήσετε στην ευρύτερη ερώτηση **πώς να διαβάσετε κωδικούς** σε πολλές περιπτώσεις χωρίς να αλλάξετε τη βασική λογική.

## Ανάγνωση πολλαπλών κωδικών από μία εικόνα

Η μέθοδος `ReadBarCodes()` επιστρέφει ένα `BarCodeResultCollection`. Ακόμη και αν η εικόνα περιέχει μόνο ένα σύμβολο PDF417, η συλλογή λειτουργεί, πράγμα που σημαίνει ότι μπορείτε πάντα να γράψετε κώδικα που **διαβάζει πολλαπλούς κωδικούς** χωρίς επιπλέον συνθήκες. Για εικόνες που συνδυάζουν διαφορετικές συμβολές (π.χ. PDF417 + QR), ο ίδιος βρόχος θα εμφανίσει καθένα, και μπορείτε να φιλτράρετε με βάση το `result.CodeTypeName`.

### Παράδειγμα φίλτρου για

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}