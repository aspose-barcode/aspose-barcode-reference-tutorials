---
category: general
date: 2026-12-30
description: Αποκωδικοποίηση του μακρο‑PDF417 barcode χρησιμοποιώντας ένα παράδειγμα
  αναγνώστη barcode σε C# που δείχνει πώς να εξάγετε όλα τα πεδία Macro PDF417 από
  μια εικόνα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: el
lastmod: 2026-12-30
og_description: Αποκωδικοποιήστε το macro PDF417 barcode με ένα παράδειγμα αναγνώστη
  barcode σε C#. Ακολουθήστε τον οδηγό βήμα‑βήμα για να διαβάσετε όλα τα μεταδεδομένα
  Macro PDF417 από μια εικόνα.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Αποκωδικοποίηση μακρο‑κώδικα PDF417 με C# – πλήρες παράδειγμα αναγνώστη
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: Αποκωδικοποίηση μακρο‑κώδικα PDF417 με παράδειγμα αναγνώστη barcode σε C#
url: /el/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Αποκωδικοποίηση macro PDF417 barcode με παράδειγμα αναγνώστη barcode σε C#

Αν χρειάζεστε να **αποκωδικοποιήσετε macro PDF417 barcode** σε μια εφαρμογή .NET, αυτό το tutorial σας παρουσιάζει ένα πλήρες, έτοιμο προς εκτέλεση παράδειγμα αναγνώστη barcode σε C#. Θα δείτε πώς να ρυθμίσετε τον αναγνώστη, να επαναλάβετε τα ανιχνευμένα σύμβολα και να εξάγετε κάθε εκτεταμένη ιδιότητα Macro PDF417 όπως το file ID, το segment ID, το checksum και το timestamp.

Η ανάγνωση δεδομένων macro‑PDF417 είναι συνηθισμένη όταν σαρώνετε ετικέτες αποστολής, κάρτες επιβίβασης ή οποιοδήποτε έγγραφο που χωρίζει ένα μεγάλο payload σε πολλαπλά σύμβολα. Αυτός ο οδηγός καλύπτει όλη τη ροή εργασίας ώστε να ενσωματώσετε τη λύση σε σύστημα point‑of‑sale, σε εφαρμογή σάρωσης για κινητά ή σε batch επεξεργαστή back‑office.

![Διαδικασία αποκωδικοποίησης macro PDF417 barcode σε C#](placeholder.png "Διαδικασία αποκωδικοποίησης macro PDF417 barcode σε C#")

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 SDK ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
* Ένα IDE C# (Visual Studio, Rider ή VS Code με την επέκταση C#)
* Το πακέτο NuGet **GroupDocs.Barcode**, το οποίο παρέχει `BarCodeReader`, `DecodeType` και την ομάδα ιδιοτήτων `Extended.Pdf417`
* Ένα αρχείο εικόνας που περιέχει ένα Macro PDF417 barcode (το παράδειγμα χρησιμοποιεί το `ExtPDF417Meta.png`)

> **Συμβουλή:** Αν δεν έχετε δείγμα εικόνας, δημιουργήστε μία με έναν δωρεάν online δημιουργό Macro PDF417 και αποθηκεύστε την ως PNG.

## Βήμα 1: Εγκατάσταση της βιβλιοθήκης barcode

Ανοίξτε ένα τερματικό στον φάκελο του έργου και εκτελέστε:

```bash
dotnet add package GroupDocs.Barcode
```

Το πακέτο προσθέτει την κλάση `BarCodeReader`, την απαρίθμηση `DecodeType` και το αντικείμενο `BarCodeResult` που εκθέτει τα πεδία macro `Extended.Pdf417`.

## Βήμα 2: Δημιουργία νέου έργου console

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Αυτό δημιουργεί ένα αρχείο `Program.cs` όπου θα τοποθετήσετε τον κώδικα επίδειξης.

## Βήμα 3: Προσθήκη διαδρομής εικόνας και αρχικοποίηση του αναγνώστη

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### Γιατί λειτουργεί αυτό

* **`DecodeType.MacroPdf417`** λέει στη βιβλιοθήκη να ψάξει για την παραλλαγή macro, η οποία περιέχει επιπλέον μεταδεδομένα πέρα από το κανονικό payload PDF417.  
* **`result.Extended.Pdf417`** εκθέτει τα πρόσθετα πεδία που ορίζονται από το πρότυπο ISO/IEC 15438 για σύμβολα macro. Η άμεση πρόσβαση σε αυτά εξαλείφει την ανάγκη για χειροκίνητη ανάλυση.

## Βήμα 4: Κατασκευή και εκτέλεση του παραδείγματος

```bash
dotnet run
```

Θα πρέπει να δείτε έξοδο παρόμοια με την παρακάτω (τις τιμές καθορίζει η πηγαία εικόνα):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

Η κονσόλα εκτυπώνει τόσο το ανθρώπινα αναγνώσιμο payload (`CodeText`) όσο και κάθε **εκτεταμένη ιδιότητα Macro PDF417**. Τώρα μπορείτε να αποθηκεύσετε αυτές τις τιμές σε βάση δεδομένων, να επαληθεύσετε το checksum ή να επανασυνθέσετε τα χωριστά αρχεία.

## Παράδειγμα αναγνώστη barcode σε C#: διαχείριση πολλαπλών συμβόλων

Σε πραγματικές συνθήκες, μια εικόνα μπορεί να περιέχει αρκετά Macro PDF417 σύμβολα (π.χ., ένα πολύπλευρο έγγραφο). Ο ίδιος βρόχος `foreach` επεξεργάζεται ήδη κάθε σύμβολο, αλλά ίσως θέλετε να τα ομαδοποιήσετε κατά `MacroPdf417FileId` για να επανασυνθέσετε τα αρχικά δεδομένα.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**Επεξήγηση**

* Το λεξικό χρησιμοποιεί το segment ID ως κλειδί, εξασφαλίζοντας σωστή σειρά.  
* Η μέθοδος `OrderBy` διασφαλίζει ότι τα τμήματα συνενώνονται με τη σειρά που ορίζει το πρότυπο barcode.  
* Αυτό το μοτίβο είναι η προτεινόμενη μέθοδος για την επαναδημιουργία ενός μεγάλου μηνύματος που έχει χωριστεί σε πολλαπλά Macro PDF417 σύμβολα.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| **Δεν επιστρέφονται αποτελέσματα** | Η εικόνα είναι πολύ θολή ή το `DecodeType` είναι ορισμένο σε `Pdf417` αντί για `MacroPdf417`. | Βεβαιωθείτε ότι περνάτε `DecodeType.MacroPdf417` και παρέχετε εικόνα υψηλής ανάλυσης (≥300 dpi). |
| **Οι εκτεταμένες ιδιότητες είναι null** | Η έκδοση της βιβλιοθήκης είναι παλαιότερη από τις macro‑συγκεκριμένες επεκτάσεις. | Αναβαθμίστε στο πιο πρόσφατο πακέτο GroupDocs.Barcode. |
| **Λανθασμένη σειρά τμημάτων** | Εξαρτάστε από τη σειρά του `ReadBarCodes()` αντί από το segment ID. | Χρησιμοποιήστε το segment ID (`MacroPdf417SegmentId`) για ταξινόμηση, όπως φαίνεται παραπάνω. |
| **Ασυμφωνία checksum** | Κατεστραμμένο barcode ή λανθασμένο επίπεδο διόρθωσης σφαλμάτων. | Επαληθεύστε το `MacroPdf417Checksum` έναντι ενός υπολογισμένου checksum· αν αποτύχει, ζητήστε νέα σάρωση της εικόνας. |

## Επέκταση του παραδείγματος

Μπορείτε να συνδυάσετε τον macro reader με άλλους τύπους αποκωδικοποίησης σε μία κλήση:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Αυτό είναι χρήσιμο όταν μια ετικέτα συνδυάζει έναν QR code για γρήγορη πρόσβαση URL και ένα Macro PDF417 block για μαζικά δεδομένα. Επίσης δείχνει πώς μπορείτε να **διαβάσετε barcode σε C#** μέσω πολλαπλών συμβολισμών χωρίς να δημιουργήσετε ξεχωριστούς αναγνώστες.

## Συμπέρασμα

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [c# tutorial αναγνώστη barcode – ανάγνωση Macro PDF417 barcode βήμα προς βήμα χρησιμοποιώντας GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Δημιουργία barcode C# με Macro PDF417 – πλήρες παράδειγμα](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Πώς να διαβάσετε macro PDF417 barcode σε C# με Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)