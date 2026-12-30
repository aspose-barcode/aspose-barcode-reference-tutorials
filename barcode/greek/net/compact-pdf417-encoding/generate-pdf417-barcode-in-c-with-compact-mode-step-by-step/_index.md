---
category: barcode
date: 2026-12-30
description: Δημιουργήστε γρήγορα γραμμωτό κώδικα PDF417 σε C#. Μάθετε πώς να ενεργοποιήσετε
  τη συμπαγή λειτουργία, να ορίσετε τον αριθμό των στηλών και να αποθηκεύσετε το αποτέλεσμα
  ως εικόνα PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: el
lastmod: 2026-12-30
og_description: Δημιουργήστε γραμμωτό κώδικα PDF417 σε C# χρησιμοποιώντας το Aspose.BarCode.
  Αυτός ο οδηγός δείχνει πώς να ενεργοποιήσετε τη συμπαγή λειτουργία, να ορίσετε στήλες
  και να παράγετε εικόνα PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Δημιουργία γραμμωτού κώδικα PDF417 σε C# – οδηγός για τη συμπαγή λειτουργία
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Δημιουργία barcode PDF417 σε C# με συμπαγή λειτουργία – βήμα‑βήμα οδηγός
url: /el/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Δημιουργία barcode PDF417 σε C# με συμπαγή λειτουργία – οδηγός βήμα‑βήμα

Αν χρειάζεστε **να δημιουργήσετε barcode PDF417 σε C#**, αυτός ο οδηγός σας καθοδηγεί βήμα‑βήμα μέσα από μια πλήρη, έτοιμη προς εκτέλεση λύση. Θα δείτε πώς η βιβλιοθήκη Aspose.BarCode δημιουργεί ένα συμπαγές σύμβολο PDF417, προσαρμόζει το μέγεθος της μονάδας (module) και αποθηκεύει το αποτέλεσμα ως αρχείο PNG.

Η δημιουργία barcode PDF417 είναι συνηθισμένη όταν πρέπει να κωδικοποιήσετε μεγάλες ποσότητες δεδομένων για εισιτήρια, κάρτες επιβίβασης ή ετικέτες αποθέματος. Στο τέλος αυτού του σεμιναρίου θα έχετε ένα αυτόνομο πρόγραμμα κονσόλας που παράγει μια εικόνα barcode PDF417 σε συμπαγή μορφή με λίγες μόνο γραμμές κώδικα.

## Τι καλύπτει αυτό το tutorial

* Εγκατάσταση του πακέτου **Aspose.BarCode** μέσω NuGet.  
* Διαμόρφωση της διάστασης X (μέγεθος μονάδας) και του αριθμού στηλών.  
* Ενεργοποίηση της συμπαγούς λειτουργίας με περικοπή του συμβόλου.  
* Αποθήκευση του barcode ως εικόνα PNG και επαλήθευση του αποτελέσματος.  

**Προαπαιτούμενα**: .NET 6+ SDK, IDE συμβατό με C# (Visual Studio, VS Code, Rider) και σύνδεση στο Internet για την εγκατάσταση του πακέτου NuGet. Δεν απαιτείται προηγούμενη εμπειρία με barcodes.

## Βήμα 1: Εγκατάσταση της βιβλιοθήκης Aspose.BarCode

Ανοίξτε ένα τερματικό στον φάκελο του έργου σας και εκτελέστε:

```bash
dotnet add package Aspose.BarCode
```

Το πακέτο `Aspose.BarCode` παρέχει τις κλάσεις `BarcodeGenerator`, `EncodeTypes` και τον απαραίτητο enum `BarCodeImageFormat` που χρησιμοποιείται στο παράδειγμα.

## Βήμα 2: Δημιουργία σκελετού εφαρμογής κονσόλας

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Γιατί είναι σημαντική κάθε γραμμή

* **Αρχικοποίηση του γεννήτρια** – `EncodeTypes.Pdf417` επιλέγει τη συμβολική γραμματοσειρά PDF417. Το δείγμα κειμένου δείχνει υποστήριξη Unicode· το PDF417 μπορεί να κωδικοποιήσει οποιοδήποτε σύνολο χαρακτήρων 8‑bit.  
* **Διάσταση X** – Ελέγχει το φυσικό μέγεθος κάθε μονάδας (το μικρότερο μαύρο ή λευκό τετράγωνο). Μια τιμή `2` pixel παράγει καθαρή εικόνα κατάλληλη για τις περισσότερες οθόνες.  
* **Στήλες** – Ρυθμίζει το πλάτος του barcode. Λιγότερες στήλες κάνουν το σύμβολο πιο στενό, αλλά αυξάνουν τον αριθμό των σειρών.  
* **Συμπαγής λειτουργία** – Ορίζοντας `Truncate = true` αφαιρεί τις περιττές σειρές γεμίσματος, δημιουργώντας πιο πυκνό σύμβολο.  
* **Αποθήκευση** – Η μέθοδος `Save` γράφει την εικόνα στο δίσκο. `BarCodeImageFormat.Png` παρέχει συμπίεση χωρίς απώλειες, ιδανική για περαιτέρω επεξεργασία ή εκτύπωση.

## Πρόσθετες ρυθμίσεις PDF417 που μπορεί να βρείτε χρήσιμες

| Ρύθμιση | Περιγραφή | Τυπική τιμή |
|---------|-----------|-------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Μέγιστος αριθμός σειρών· `0` αφήνει τη βιβλιοθήκη να υπολογίσει αυτόματα. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Επίπεδο διόρθωσης σφαλμάτων (0‑8). Υψηλότερες τιμές αυξάνουν την πλεονασμό. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Αριθμός λέξεων κώδικα διόρθωσης σφαλμάτων. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Λευκό περιθώριο γύρω από το barcode (pixel). | `10` |

Δοκιμάστε αυτές τις τιμές για να καλύψετε συγκεκριμένες απαιτήσεις σαρωτών ή οπτικούς περιορισμούς.

## Πώς λειτουργεί η συμπαγής λειτουργία – πιο βαθιά ανάλυση

Η συμπαγής λειτουργία λειτουργεί **κοπώντας** το σύμβολο μετά την τελευταία σειρά δεδομένων. Η βιβλιοθήκη καθορίζει τον ελάχιστο αριθμό σειρών που απαιτούνται για την αποθήκευση του payload σας και απορρίπτει τυχόν κενές σειρές γεμίσματος. Αυτό μειώνει το συνολικό ύψος, κάτι που είναι ιδιαίτερα χρήσιμο για κινητές εφαρμογές εισιτηρίων όπου ο χώρος στην οθόνη είναι περιορισμένος.

> **Pro tip:** Όταν ενεργοποιείτε το `Truncate`, δοκιμάζετε πάντα το barcode με τον στόχο σαρωτή σας. Ορισμένοι παλαιοί σαρωτές αναμένουν το πλήρες σύμβολο και μπορεί να απορρίψουν τις περικομμένες εκδόσεις. Οι σύγχρονοι σαρωτές, ωστόσο, διαχειρίζονται το συμπαγές PDF417 χωρίς προβλήματα.

## Δυναμικός υπολογισμός αριθμού στηλών

Αν χρειάζεστε ένα barcode που να χωράει σε συγκεκριμένο πλάτος, υπολογίστε τον αριθμό στηλών βάσει του επιθυμητού μεγέθους μονάδας:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Η προσαρμογή του αριθμού στηλών κατά την εκτέλεση σας επιτρέπει να δημιουργείτε barcodes που προσαρμόζονται σε διαφορετικά μεγέθη ετικετών ή UI στοιχείων.

## Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος δημιουργεί ένα αρχείο με όνομα **CompactPdf417.png** στον φάκελο του έργου. Η εικόνα μοιάζει με την παρακάτω εικονογράφηση:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

Το barcode περιέχει το Unicode string `"Åspóse.Barcóde©"` και εμφανίζεται σε συμπαγή λειτουργία, έτσι καταλαμβάνει λιγότερες σειρές από ένα τυπικό σύμβολο PDF417.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

1. **Μη εμφάνιση χαρακτήρων Unicode** – Βεβαιωθείτε ότι η πηγή του κειμένου είναι κωδικοποιημένη ως UTF‑8. Ο κατασκευαστής `BarcodeGenerator` το διαχειρίζεται αυτόματα, αλλά αν διαβάζετε το κείμενο από αρχείο, ανοίξτε το με `Encoding.UTF8`.  
2. **Πολύ μικρή διάσταση X** – Τιμές κάτω από `1` pixel μπορούν να παράγουν θολή έξοδο σε εκτυπωτές υψηλής ανάλυσης. Κρατήστε τουλάχιστον `1` px ή περισσότερο.  
3. **Ασυμβατότητα σαρωτή με τη συμπαγή λειτουργία** – Δοκιμάστε με το πραγματικό υλικό. Αν ένας σαρωτής αποτύχει, ορίστε `Truncate = false` ως εναλλακτική λύση.  
4. **Προβλήματα διαδρομής αρχείου** – Χρησιμοποιήστε απόλυτη διαδρομή ή `Path.Combine(Environment.CurrentDirectory, "output.png")` για να αποφύγετε σφάλματα δικαιωμάτων.

## Πλήρης επανάληψη κώδικα



## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στην δική σας υλοποίηση.

- [Δημιουργία PDF417 Barcodes με Aspose.BarCode για .NET – Συμπαγής κωδικοποίηση PDF417](/barcode/english/net/compact-pdf417-encoding/)
- [Δημιουργία PDF417 barcode ως PNG σε C# – οδηγός βήμα‑βήμα](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Πώς να δημιουργήσετε micro pdf417 barcode σε C# – οδηγός βήμα‑βήμα](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)