---
category: general
date: 2026-12-22
description: Μάθετε πώς να διαβάζετε γραμμικούς κώδικες από εικόνα σε C# χρησιμοποιώντας
  ένα πλήρες παράδειγμα αναγνώστη γραμμικού κώδικα που διαχειρίζεται πεδία Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: el
lastmod: 2026-12-22
og_description: Διαβάστε γραμμικούς κώδικες από εικόνα με C# χρησιμοποιώντας ένα πλήρες
  παράδειγμα αναγνώστη γραμμικού κώδικα. Ακολουθήστε τον οδηγό βήμα‑προς‑βήμα για
  την αποκωδικοποίηση Macro PDF417 και την πρόσβαση σε επεκτατικά πεδία.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Ανάγνωση γραμμωτών κωδίκων από εικόνα σε C# – πλήρες παράδειγμα αναγνώστη
  γραμμωτών κωδίκων
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Πώς να διαβάσετε γραμμικούς κώδικες από εικόνα με παράδειγμα αναγνώστη γραμμικού
  κώδικα σε C#
url: /el/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να διαβάσετε γραμμωτούς κώδικες από εικόνα με παράδειγμα αναγνώστη γραμμωτού κώδικα C#  

Αν χρειάζεστε **ανάγνωση γραμμωτών κωδίκων από εικόνα** σε μια εφαρμογή .NET, αυτός ο οδηγός σας παρουσιάζει ένα έτοιμο παράδειγμα αναγνώστη γραμμωτού κώδικα C#. Στο τέλος του tutorial θα έχετε ένα πρόγραμμα κονσόλας που αποκωδικοποιεί έναν γραμμωτό κώδικα Macro PDF417, εκτυπώνει τα βασικά δεδομένα και εξάγει τα εκτεταμένα πεδία Macro PDF417.

Η ανάγνωση γραμμωτών κωδίκων από εικόνα είναι κοινή απαίτηση για συστήματα απογραφής, ψηφιοποίηση εγγράφων και εφαρμογές σάρωσης σε κινητά. Η προσέγγιση που παρουσιάζεται εδώ λειτουργεί με οποιοδήποτε αρχείο εικόνας που υποστηρίζεται από τη βιβλιοθήκη γραμμωτού κώδικα και μπορεί να προσαρμοστεί σε άλλες συμβολές.

## Προαπαιτούμενα

* .NET 6 SDK ή νεότερο εγκατεστημένο (ο κώδικας επίσης μεταγλωττίζεται με .NET Framework 4.7.2+)
* Ένα περιβάλλον ανάπτυξης C# όπως το Visual Studio 2022, Visual Studio Code ή Rider
* Το πακέτο NuGet **Aspose.BarCode for .NET** (παρέχει τις κλάσεις `BarCodeReader`, `DecodeType` και `BarCodeResult`)
* Ένα αρχείο εικόνας που περιέχει έναν γραμμωτό κώδικα Macro PDF417 (π.χ., `MacroPdf417.png`)

Προσθέστε τη βιβλιοθήκη στο έργο σας με την ακόλουθη εντολή:

```bash
dotnet add package Aspose.BarCode
```

## Ανάγνωση γραμμωτών κωδίκων από εικόνα – ρύθμιση του αναγνώστη

Δημιουργήστε ένα νέο έργο κονσόλας και αναφέρετε τη βιβλιοθήκη γραμμωτού κώδικα.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Ανοίξτε το `Program.cs` και προσθέστε τις απαιτούμενες οδηγίες `using`:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Αυτοί οι χώροι ονομάτων εκθέτουν τις κλάσεις `BarCodeReader`, `DecodeType` και τις κλάσεις αποτελεσμάτων που θα χρησιμοποιήσετε.

## Βήμα 1: Αρχικοποίηση του αναγνώστη γραμμωτού κώδικα C# για εικόνα Macro PDF417

Δημιουργήστε ένα αντικείμενο `BarCodeReader` που δείχνει στο αρχείο εικόνας και ενημερώνει τη βιβλιοθήκη ποια συμβολική μορφή να αναζητήσει.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Γιατί είναι σημαντικό*: Η καθορισμένη τιμή `DecodeType.MacroPdf417` περιορίζει τη σάρωση στη μορφή Macro PDF417, βελτιώνοντας την απόδοση και αποφεύγοντας ψευδείς θετικές από άλλους τύπους γραμμωτών κωδίκων.

## Βήμα 2: Αποκωδικοποίηση όλων των γραμμωτών κωδίκων που υπάρχουν στην εικόνα

Μια μόνο εικόνα μπορεί να περιέχει πολλαπλά σύμβολα Macro PDF417. Επαναλάβετε τη συλλογή που επιστρέφει η μέθοδος `ReadBarCodes()` για να επεξεργαστείτε καθένα.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` επιστρέφει ένα `IEnumerable<BarCodeResult>` που μπορείτε να διατρέξετε με ασφάλεια μέσα στο μπλοκ `using`.

## Βήμα 3: Εξαγωγή βασικών πληροφοριών γραμμωτού κώδικα

Μέσα στον βρόχο, εκτυπώστε τα πιο συνηθισμένα πεδία: το όνομα τύπου και το αποκωδικοποιημένο κείμενο.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` σας δείχνει τη συγκεκριμένη συμβολική μορφή (π.χ., “MacroPdf417”), ενώ `CodeText` περιέχει τα ακατέργαστα δεδομένα που κωδικοποιούνται στον γραμμωτό κώδικα.

## Βήμα 4: Πρόσβαση στα ειδικά εκτεταμένα πεδία Macro PDF417

Το Macro PDF417 προσθέτει μεταδεδομένα που βοηθούν στην ανασύνθεση εγγράφων πολλαπλών τμημάτων. Το Aspose.BarCode SDK εκθέτει αυτά τα πεδία μέσω της ιδιότητας `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Γιατί αυτά τα πεδία είναι χρήσιμα*  

* **MacroPdf417FileID** αναγνωρίζει μοναδικά το λογικό αρχείο σε όλα τα τμήματα.  
* **MacroPdf417SegmentID** υποδεικνύει τον αριθμό σειράς του τρέχοντος τμήματος.  
* **MacroPdf417SegmentCount** αποκαλύπτει πόσα τμήματα ανήκουν στο αρχείο.  
* **MacroPdf417FileName** αποθηκεύει το αρχικό όνομα αρχείου, το οποίο μπορεί να χρησιμοποιηθεί για την ανασύνθεση.

## Πλήρες εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται το πλήρες αρχείο `Program.cs` που συνδυάζει όλα τα βήματα. Αντικαταστήστε το `YOUR_DIRECTORY` με την πραγματική διαδρομή προς την εικόνα σας.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Τι θα πρέπει να μάθετε στη συνέχεια;

Οι παρακάτω οδηγίες καλύπτουν στενά σχετικούς τομείς που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [c# tutorial αναγνώστη γραμμωτού κώδικα – ανάγνωση γραμμωτών κωδίκων Macro PDF417 βήμα προς βήμα χρησιμοποιώντας GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Πώς να διαβάσετε γραμμωτό κώδικα macro PDF417 σε C# με Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Πώς να αποκωδικοποιήσετε γραμμωτούς κώδικες PDF417 σε C# και να διαβάσετε εικόνα γραμμωτού κώδικα C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}