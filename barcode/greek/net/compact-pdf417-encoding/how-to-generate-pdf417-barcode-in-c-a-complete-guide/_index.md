---
category: general
date: 2026-11-30
description: Μάθετε πώς να δημιουργήσετε κωδικό PDF417 σε C# και να μειώσετε το μέγεθός
  του. Αυτό το βήμα‑βήμα tutorial δείχνει πώς να ορίσετε το μέγεθος του κωδικού και
  να αποθηκεύσετε την εικόνα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: el
lastmod: 2026-11-30
og_description: Δημιουργήστε γρήγορα γραμμωτό κώδικα PDF417 σε C#. Ακολουθήστε αυτόν
  τον οδηγό για να μάθετε πώς να δημιουργήσετε εικόνα γραμμωτού κώδικα, να μειώσετε
  το μέγεθος του κώδικα και να ορίσετε το μέγεθος του κώδικα για βέλτιστα αποτελέσματα.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Δημιουργία κωδικού PDF417 σε C# – πλήρης οδηγός βήμα‑βήμα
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
title: Πώς να δημιουργήσετε γραμμωτό κώδικα PDF417 σε C# – ένας πλήρης οδηγός
url: /el/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε κώδικα QR PDF417 σε C# – ένας πλήρης οδηγός

Αν χρειάζεστε **δημιουργία κώδικα QR PDF417** για κινητό εισιτήριο, ταυτότητα ή ετικέτα αποθέματος, αυτό το tutorial σας δείχνει ακριβώς πώς να το κάνετε. Θα δείτε πώς να δημιουργήσετε μια εικόνα κώδικα, να μειώσετε το μέγεθός του και να ορίσετε τις ακριβείς διαστάσεις του κώδικα με λίγες μόνο γραμμές κώδικα C#.

Στις επόμενες ενότητες θα μάθετε πώς να ρυθμίσετε τον δημιουργό κώδικα, να προσαρμόσετε τις διαστάσεις των μονάδων, να επιλέξετε αριθμό στηλών, να ενεργοποιήσετε τη συμπαγή λειτουργία και, τέλος, να αποθηκεύσετε το αποτέλεσμα ως αρχείο PNG. Δεν απαιτούνται εξωτερικά εργαλεία — μόνο η βιβλιοθήκη Aspose.BarCode for .NET (ή οποιοδήποτε συμβατό API) και ένα περιβάλλον ανάπτυξης .NET.

---

## Τι θα χρειαστείτε

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί με .NET Core και .NET Framework)
* Αναφορά στο πακέτο NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Βασική εξοικείωση με τη σύνταξη C# και το Visual Studio (ή το προτιμώμενο IDE σας)

Αυτές οι προαπαιτήσεις εξασφαλίζουν ότι ο κώδικας θα μεταγλωττιστεί χωρίς πρόσθετες ρυθμίσεις.

---

## Δημιουργία κώδικα PDF417 με C# (πρώτο βήμα)

Το πρώτο βήμα είναι η δημιουργία ενός αντικειμένου `BarcodeGenerator` και ο καθορισμός του τύπου `EncodeTypes.Pdf417`. Αυτό ενημερώνει τη βιβλιοθήκη ποια συμβολική γραμματοσειρά θα χρησιμοποιήσει.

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

*Γιατί είναι σημαντικό*: Η δημιουργία του generator με `EncodeTypes.Pdf417` επιλέγει αυτόματα τους σωστούς κανόνες κωδικοποίησης για PDF417, έναν στοίβαγμα-γραμμικό κώδικα που μπορεί να αποθηκεύσει μεγάλες ποσότητες δεδομένων.

---

## Πώς να ορίσετε το μέγεθος του κώδικα – προσαρμογή διαστάσεων μονάδας

Το οπτικό μέγεθος ενός κώδικα καθορίζεται από τη **διάσταση μονάδας (X)**, η οποία ορίζει το πλάτος του μικρότερου στοιχείου. Μπορείτε να το ελέγξετε σε εικονοστοιχεία (pixels):

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Ορίζοντας το `XDimension.Pixels` σε **2** παράγει έναν συμπαγή αλλά ευανάγνωστο κώδικα. Μεγαλύτερες τιμές αυξάνουν το συνολικό πλάτος, ενώ μικρότερες τιμές κάνουν τον κώδικα πιο πυκνό. Προσαρμόστε αυτήν την τιμή ώστε να ταιριάζει με το DPI του εκτυπωτή ή την ανάλυση της οθόνης.

---

## Πώς να δημιουργήσετε εικόνα κώδικα – επιλογή στηλών και μορφής

Το PDF417 σας επιτρέπει να καθορίσετε τον αριθμό των στηλών, κάτι που επηρεάζει την ισορροπία ύψους‑πλάτους του κώδικα. Λιγότερες στήλες παράγουν έναν ψηλότερο κώδικα· περισσότερες στήλες τον κάνουν πιο πλατύ.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Αφού ρυθμίσετε τις στήλες, μπορείτε να δημιουργήσετε την εικόνα σε οποιαδήποτε υποστηριζόμενη μορφή (PNG, JPEG, BMP κ.λπ.). Το PNG είναι χωρίς απώλειες και λειτουργεί καλά για τις περισσότερες UI περιπτώσεις.

---

## Πώς να μειώσετε το μέγεθος του κώδικα – ενεργοποίηση συμπαγούς λειτουργίας

Όταν χρειάζεστε μικρότερο αποτύπωμα, ενεργοποιήστε τη **συμπαγή λειτουργία** περικόπτοντας τον κώδικα. Αυτό αφαιρεί περιττά περιθώρια και μειώνει το τελικό μέγεθος της εικόνας χωρίς να επηρεάζει την ακεραιότητα των δεδομένων.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Συμβουλή*: Η συμπαγή λειτουργία είναι ιδιαίτερα χρήσιμη για κινητές εφαρμογές όπου ο χώρος της οθόνης είναι περιορισμένος.

---

## Αποθήκευση του δημιουργημένου κώδικα – τελικό βήμα

Τέλος, γράψτε τον κώδικα σε αρχείο. Η μέθοδος `Save` δέχεται διαδρομή αρχείου και έναν enum μορφής εικόνας.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Όταν εκτελέσετε το πρόγραμμα, το `CompactPdf417.png` θα περιέχει έναν καθαρό κώδικα PDF417 που σέβεται τις ρυθμίσεις μεγέθους που ορίσατε.

---

## Πλήρες, εκτελέσιμο παράδειγμα

Συνδυάζοντας όλα τα παραπάνω προκύπτει ένα αυτόνομο πρόγραμμα που μπορείτε να αντιγράψετε, να επικολλήσετε και να εκτελέσετε:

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

**Αναμενόμενη έξοδος**: Η κονσόλα εκτυπώνει τη διαδρομή του αρχείου, και η εικόνα PNG εμφανίζει έναν συμπαγή κώδικα PDF417 που κωδικοποιεί τη συμβολοσειρά `"Åspóse.Barcóde©"`.

---

## Συχνές ερωτήσεις και αντιμετώπιση ειδικών περιπτώσεων

| Ερώτηση | Απάντηση |
|----------|--------|
| *Τι γίνεται αν τα δεδομένα περιέχουν περισσότερους χαρακτήρες από ό,τι μπορεί να χωρέσει ένας μόνο σύμβολο PDF417;* | Το PDF417 χωρίζει αυτόματα τα δεδομένα σε πολλές γραμμές. Μπορείτε να αυξήσετε το `Columns` ή να αφήσετε τη βιβλιοθήκη να διαχειριστεί την υπερχείλιση γραμμών. |
| *Μπορώ να αλλάξω το επίπεδο διόρθωσης σφαλμάτων;* | Ναι. Χρησιμοποιήστε `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Τα υψηλότερα επίπεδα αυξάνουν την πλεονασμό αλλά και το μέγεθος. |
| *Πώς δημιουργώ κώδικα με διαφάνεια στο φόντο;* | Ορίστε `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` πριν καλέσετε το `Save`. |
| *Υποστηρίζεται το Unicode;* | Απόλυτα. Το παράδειγμα χρησιμοποιεί χαρακτήρες όπως `Å` και `©`. Η βιβλιοθήκη τους κωδικοποιεί εσωτερικά ως UTF‑8. |
| *Τι κάνω αν χρειάζομαι JPEG αντί για PNG;* | Αντικαταστήστε το `BarCodeImageFormat.Png` με `BarCodeImageFormat.Jpeg`. Ρυθμίστε την ποιότητα μέσω `barcodeGenerator.Parameters.Image.JpegQuality`. |

Αυτές οι απαντήσεις προβλέπουν τα σενάρια “τι θα γίνει αν…”, που συχνά αντιμετωπίζουν οι προγραμματιστές κατά τη δημιουργία κώδικα.

---

## Καλές πρακτικές και συμβουλές απόδοσης

* **Επαναχρησιμοποιήστε το generator** εάν πρέπει να δημιουργήσετε πολλούς κώδικες σε βρόχο — αλλάξτε μόνο την ιδιότητα `CodeText` αντί να δημιουργείτε νέο αντικείμενο.
* **Αποθηκεύστε τις τιμές XDimension** όταν δημιουργείτε κώδικες για τον ίδιο εκτυπωτή DPI, ώστε να αποφύγετε επαναϋπολογισμούς μεγέθους.
* **Επικυρώστε τα δεδομένα εισόδου** πριν την κωδικοποίηση· το PDF417 ρίχνει εξαίρεση για null ή κενές συμβολοσειρές.
* **Αποδεσμεύστε αντικείμενα** όταν τελειώσετε (π.χ., τυλίξτε το generator σε `using` block) για άμεση απελευθέρωση των εγγενών πόρων.

---

## Επόμενα βήματα

Τώρα που γνωρίζετε **πώς να δημιουργήσετε εικόνα κώδικα**, **πώς να μειώσετε το μέγεθος του κώδικα** και **πώς να ορίσετε το μέγεθος του κώδικα**, μπορείτε να εξερευνήσετε συναφή θέματα:

* **Ενσωμάτωση του κώδικα σε PDF** – χρησιμοποιήστε Aspose.PDF για να τοποθετήσετε το PNG απευθείας σε μια σελίδα εγγράφου.
* **Σάρωση κώδικα PDF417** – ενσωματώστε το `BarcodeReader` του Aspose.BarCode για να αποκωδικοποιήσετε την εικόνα που μόλις δημιουργήσατε.
* **Δυναμική δημιουργία κώδικα σε ASP.NET Core** – επιστρέψτε το PNG ως HTTP response για άμεση απόδοση «on‑the‑fly».

Κάθε μία από αυτές τις επεκτάσεις βασίζεται στις έννοιες που καλύφθηκαν σε αυτόν τον οδηγό και επεκτείνει τη χρηστικότητα της ροής εργασίας σας με κώδικες.

---

## Συμπέρασμα

Έχετε πλέον μια πλήρη, έτοιμη για παραγωγή μέθοδο **δημιουργίας κώδικα PDF417 σε C#**. Με τη ρύθμιση των διαστάσεων μονάδας, του αριθμού στηλών και της συμπαγούς λειτουργίας ελέγχετε **πώς να ορίσετε το μέγεθος του κώδικα** και **πώς να μειώσετε το μέγεθος του κώδικα**, ενώ η κλήση `Save` δείχνει **πώς να δημιουργήσετε εικόνα κώδικα** σε μορφή PNG. Πειραματιστείτε με διαφορετικές ρυθμίσεις, ενσωματώστε τον κώδικα στις δικές σας υπηρεσίες και απολαύστε αξιόπιστη δημιουργία κώδικα χωρίς εξωτερικά εργαλεία.

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας έργα.

- [How to generate PDF417 barcode in C# and set barcode size](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [How to generate PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [How to generate micro PDF417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}