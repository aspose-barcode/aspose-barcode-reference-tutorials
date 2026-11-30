---
category: general
date: 2026-11-30
description: Αποθήκευση εικόνας QR σε C# ορίζοντας τη λειτουργία QR, προσαρμόζοντας
  το barcode και δημιουργώντας έναν επεκταμένο κώδικα QR με κείμενο UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: el
lastmod: 2026-11-30
og_description: Αποθήκευση εικόνας QR σε C# ορίζοντας τη λειτουργία QR, προσαρμόζοντας
  το barcode και προσθέτοντας κείμενο UTF‑8 για τη δημιουργία ενός επεκταμένου QR
  κώδικα.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Αποθήκευση εικόνας QR με προσαρμοσμένη λειτουργία σε C#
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
title: Αποθήκευση εικόνας QR με προσαρμοσμένη λειτουργία και εκτεταμένο κείμενο σε
  C#
url: /el/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Αποθήκευση εικόνας QR με προσαρμοσμένη λειτουργία και εκτεταμένο κείμενο σε C#

Αν χρειάζεστε **αποθήκευση εικόνας QR** ενώ ελέγχετε τη λειτουργία κωδικοποίησης, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε. Θα μάθετε πώς να ορίσετε τη λειτουργία QR, να προσαρμόσετε την εμφάνιση του barcode και να δημιουργήσετε ένα εκτεταμένο QR code που συνδυάζει πολλαπλά σύνολα χαρακτήρων — συμπεριλαμβανομένου του κειμένου UTF‑8.

Η δημιουργία ενός QR code που περιέχει διαφορετικές κωδικοποιήσεις είναι χρήσιμη όταν θέλετε να ενσωματώσετε πολυγλωσσικά δεδομένα σε ένα μόνο σύμβολο. Το παρακάτω παράδειγμα χρησιμοποιεί τη βιβλιοθήκη Aspose.BarCode for .NET, αλλά οι έννοιες ισχύουν για οποιοδήποτε API δημιουργίας QR που υποστηρίζει εκτεταμένο κείμενο.

## Αποθήκευση εικόνας QR – βήμα‑βήμα οδηγός

Οι παρακάτω ενότητες σας καθοδηγούν μέσα από κάθε απαιτούμενη ενέργεια. Κάθε απόσπασμα κώδικα είναι πλήρες και έτοιμο για εκτέλεση.

### Προαπαιτούμενα

- .NET 6.0 ή νεότερο (το δείγμα στοχεύει στο .NET 6)
- Πακέτο NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- Ένα IDE ή επεξεργαστή της επιλογής σας (Visual Studio, VS Code, Rider, κ.λπ.)

### Πλήρης πηγαίος κώδικας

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

**Τι κάνει το πρόγραμμα**

1. **Δημιουργεί έναν builder για εκτεταμένο κείμενο QR** – το `QrExtCodetextBuilder` σας επιτρέπει να συνενώσετε πολλαπλά τμήματα ECI (Extended Channel Interpretations).
2. **Προσθέτει ECIs** για Windows‑1251, UTF‑8 και UTF‑16BE, δείχνοντας ακριβώς **πώς να προσθέσετε κείμενο UTF8** μαζί με άλλες κωδικοποιήσεις.
3. **Προσθέτει απλό κείμενο** (`"!!!"`) που δεν χρειάζεται δείκτη ECI.
4. **Δημιουργεί το `BarcodeGenerator`** με `EncodeTypes.QR` και το συνδυασμένο κείμενο.
5. **Ορίζει τη λειτουργία κωδικοποίησης QR** σε `ExtendedCodetext`, απαντώντας **πώς να ορίσετε τη λειτουργία QR**.
6. **Προσαρμόζει το barcode** – το μέγεθος pixel και το κείμενο εμφάνισης για ανθρώπινη ανάγνωση δείχνουν **πώς να προσαρμόσετε το QR**.
7. **Αποθηκεύει την εικόνα QR** ως αρχείο PNG, εκπληρώνοντας τον κύριο στόχο του **αποθήκευσης εικόνας QR**.

### Πώς να ορίσετε τη λειτουργία QR για εκτεταμένο κείμενο

Η προδιαγραφή QR ορίζει πολλές λειτουργίες κωδικοποίησης (Numeric, Alphanumeric, Byte, Kanji). Όταν χρειάζεται να συνδυάσετε σύνολα χαρακτήρων, πρέπει να ενεργοποιήσετε τη λειτουργία **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Ορίζοντας αυτήν την ιδιότητα λέτε στον δημιουργό να σέβεται τα σήματα ECI που προσθέσατε με το `QrExtCodetextBuilder`. Χωρίς αυτή τη λειτουργία, η βιβλιοθήκη θα θεωρούσε ολόκληρη τη συμβολοσειρά ως μία ενιαία ακολουθία byte, χάνοντας τη σχεδιασμένη πολυγλωσσική διάταξη.

### Πώς να προσαρμόσετε την εμφάνιση του QR

Η προσαρμογή ενός QR code είναι περισσότερο από η αλλαγή του μεγέθους του. Μπορείτε να ελέγξετε:

| Ιδιότητα                              | Επίδραση |
|---------------------------------------|----------|
| `XDimension.Pixels`                   | Πλάτος μιας μονάδας QR (pixel) |
| `CodeTextParameters.TwoDDisplayText` | Κείμενο που εμφανίζεται κάτω από το σύμβολο QR |
| `BarCodeColor` (optional)            | Χρώμα προσκηνίου των γραμμών |
| `BackgroundColor` (optional)         | Χρώμα γεμίσματος φόντου |

Παράδειγμα από τον κώδικα:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Αυτές οι ρυθμίσεις σας δίνουν ένα QR code που είναι τόσο αναγνώσιμο όσο και αισθητικά εναρμονισμένο με το UI σας.

### Δημιουργία εκτεταμένου QR code με πολλαπλές κωδικοποιήσεις

Το `QrExtCodetextBuilder` αφαιρεί την πολυπλοκότητα της χαμηλού επιπέδου σύνταξης ECI. Κάθε κλήση στο `AddECICodetext` δημιουργεί ένα τμήμα:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – χρήσιμο για κυριλλικά σενάρια.
- **UTF‑8** – καλύπτει τις περισσότερες σύγχρονες γλώσσες, γι' αυτό συχνά ρωτάτε **πώς να προσθέσετε UTF8**.
- **UTF‑16BE** – απαιτείται για ορισμένους χαρακτήρες Ανατολικής Ασίας.

Όταν κληθεί το `GetExtendedCodetext()`, ο builder επιστρέφει μία συμβολοσειρά που περιέχει τα κατάλληλα σήματα ECI. Ο δημιουργός QR ενσωματώνει κάθε τμήμα ακριβώς όπως το ορίσατε.

### Πώς να προσθέσετε κείμενο UTF‑8 σε QR code

Η προσθήκη UTF‑8 είναι μια γραμμή:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Επειδή ο δημιουργός QR βρίσκεται ήδη σε λειτουργία **ExtendedCodetext**, το τμήμα UTF‑8 κωδικοποιείται με το σωστό αναγνωριστικό ECI (26). Αυτό εξασφαλίζει ότι οι σαρωτές που κατανοούν ECIs θα αποκωδικοποιήσουν το κείμενο σωστά.

### Επαλήθευση ότι η εικόνα αποθηκεύτηκε

Μετά την εκτέλεση του προγράμματος, θα πρέπει να δείτε ένα αρχείο με όνομα `QrEncodeModeExtendedCodetext.png` στον φάκελο εκτέλεσης. Ανοίγοντας το αρχείο θα δείτε ένα σύμβολο QR με τρία διακριτά τμήματα κειμένου κωδικοποιημένα μέσα του. Σαρώνοντας τον κώδικα με έναν σύγχρονο QR reader εμφανίζεται:

```
Aspose
常に先
を行く!!!
```

Αν το αρχείο λείπει, ελέγξτε ξανά ότι η εφαρμογή έχει δικαιώματα εγγραφής στον προορισμό.

## Συνηθισμένα προβλήματα και επαγγελματικές συμβουλές

- **Μην ξεχάσετε να ορίσετε το `QrEncodeMode`** – χωρίς αυτό, τα σήματα ECI αγνοούνται και το QR γίνεται απλή ροή byte.
- **Το μέγεθος pixel μετρά** – μια τιμή μικρότερη από 2 px μπορεί να κάνει το σύμβολο μη αναγνώσιμο σε οθόνες χαμηλής ανάλυσης.
- **UTF‑8 vs UTF‑16** – επιλέξτε UTF‑8 εκτός αν έχετε συγκεκριμένη απαίτηση για UTF‑16, επειδή το UTF‑8 παράγει μικρότερο σύμβολο QR.
- **Δοκιμές** – δοκιμάζετε πάντα το παραγόμενο QR code με τουλάχιστον δύο διαφορετικές εφαρμογές σάρωσης (π.χ., Android Camera, ZXing) για να βεβαιωθείτε ότι όλα τα τμήματα ECI ερμηνεύονται σωστά.

## Συμπέρασμα

Τώρα ξέρετε πώς να **αποθηκεύσετε εικόνα QR** ενώ ελέγχετε τη λειτουργία QR, προσαρμόζετε τις οπτικές ιδιότητες και δημιουργείτε ένα **εκτεταμένο QR code** που συνδυάζει πολλές κωδικοποιήσεις χαρακτήρων — συμπεριλαμβανομένου του **πώς να προσθέσετε UTF8** κείμενο. Το πλήρες παράδειγμα δείχνει κάθε βήμα, από τη δημιουργία του εκτεταμένου κειμένου μέχρι την αποθήκευση του τελικού αρχείου PNG.

Από εδώ μπορείτε να εξερευνήσετε:

- Προσθήκη επιπέδων διόρθωσης σφαλμάτων (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Ενσωμάτωση λογοτύπων ή εικόνων μέσα στο σύμβολο QR
- Δημιουργία άλλων 2‑Δ barcode (DataMatrix, Aztec) με παρόμοιες τεχνικές εκτεταμένου κειμένου

Πειραματιστείτε με διαφορετικά ECIs, μεγέθη μονάδων και χρώματα για να ταιριάζουν με το branding της εφαρμογής σας. Καλό coding!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να κατακτήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις στα δικά σας projects.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}