---
category: general
date: 2026-11-30
description: Μάθετε πώς να δημιουργείτε QR barcode, να δημιουργείτε εικόνα QR code
  και να ενεργοποιείτε την κωδικοποίηση ECI σε C#. Οδηγός βήμα‑προς‑βήμα με πλήρες
  κώδικα πηγής.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: el
lastmod: 2026-11-30
og_description: Δημιουργήστε QR barcode σε C# με αυτό το πλήρες tutorial. Μάθετε πώς
  να δημιουργήσετε εικόνα QR code, να ενεργοποιήσετε την κωδικοποίηση ECI και να εξάγετε
  το αποτέλεσμα.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Δημιουργία QR barcode σε C# – πλήρης οδηγός για τη δημιουργία και εξαγωγή
  εικόνων
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Πώς να δημιουργήσετε QR κωδικό και να τον εξάγετε ως εικόνα σε C#
url: /el/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε QR barcode και να το εξάγετε ως εικόνα σε C#

Αν χρειάζεστε **να δημιουργήσετε QR barcode** για μια καμπάνια μάρκετινγκ, σύστημα αποθεμάτων ή ροή πιστοποίησης, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε. Θα περάσουμε από τη δημιουργία μιας εικόνας QR code, την ενεργοποίηση του ECI για χαρακτήρες UTF‑8 και την εξαγωγή του αποτελέσματος σε αρχείο PNG — όλα με την κλάση **BarcodeGenerator** από τη βιβλιοθήκη Aspose.BarCode.

Θα ολοκληρώσετε το tutorial με ένα έτοιμο προς εκτέλεση πρόγραμμα C# που παράγει μια καθαρή εικόνα QR που μπορείτε να ενσωματώσετε σε ιστοσελίδα, να εκτυπώσετε σε ετικέτα ή να στείλετε μέσω email. Τα βήματα καλύπτουν επίσης **πώς να ενεργοποιήσετε ECI**, μια κοινή απαίτηση όταν το QR payload περιέχει μη‑ASCII κείμενο.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.7+)
* Visual Studio 2022 ή οποιοδήποτε IDE για C#
* Το **Aspose.BarCode for .NET** NuGet package (`Install-Package Aspose.BarCode`)

Δεν απαιτείται πρόσθετη ρύθμιση· η βιβλιοθήκη διαχειρίζεται την κωδικοποίηση QR αυτόματα.

## Βήμα 1: Δημιουργία QR barcode generator – ο πυρήνας του **create qr barcode**

Η πρώτη ενέργεια είναι η δημιουργία ενός αντικειμένου `BarcodeGenerator` με τύπο `EncodeTypes.QR` και το κείμενο που θέλετε να κωδικοποιήσετε.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Γιατί αυτό το βήμα;*  
`BarcodeGenerator` είναι το σημείο εισόδου για όλες τις εργασίες δημιουργίας barcode. Με το `EncodeTypes.QR` λέτε στη βιβλιοθήκη να δημιουργήσει ένα QR matrix, και το δεύτερο όρισμα παρέχει το payload. Αυτό είναι το ουσιώδες μέρος του **create QR barcode**.

## Βήμα 2: Ορίστε το μέγεθος του μονάδας – βελτιώνει την αναγνωσιμότητα όταν **generate QR code image**

Ένα QR code αποτελείται από μικρά τετράγωνα που ονομάζονται μονάδες. Η ρύθμιση της διάστασης pixel (`XDimension.Pixels`) ελέγχει πόσο μεγάλα εμφανίζονται τα τετράγωνα στην τελική εικόνα.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Μια τιμή `4` pixel ανά μονάδα δίνει μια εικόνα 200 × 200 pixel για ένα τυπικό σύντομο payload, που ισορροπεί το μέγεθος αρχείου και την αξιοπιστία σάρωσης. Μπορείτε να αυξήσετε την τιμή για μεγαλύτερες εκτυπώσεις ή να τη μειώσετε για πιο συμπαγή εμφάνιση στην οθόνη.

## Βήμα 3: Ενεργοποίηση κωδικοποίησης ECI – η απάντηση στο **how to enable eci**

Η ECI (Extended Channel Interpretation) ενημερώνει τον QR scanner ότι τα δεδομένα χρησιμοποιούν συγκεκριμένο σύνολο χαρακτήρων, όπως UTF‑8. Αυτό είναι κρίσιμο όταν το payload περιλαμβάνει τόνους, emoji ή οποιαδήποτε σύμβολα μη‑ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Γιατί να ενεργοποιήσετε ECI;*  
Χωρίς ECI, ο QR reader υποθέτει ISO‑8859‑1, κάτι που μπορεί να καταστρέψει το πολυγλωσσικό κείμενο. Ορίζοντας `QrEncodeMode` σε `ECIEncoding` και επιλέγοντας `UTF8` εξασφαλίζετε ότι τα κωδικοποιημένα bytes ταιριάζουν με το αρχικό string.

## Βήμα 4: Αποθήκευση της εικόνας QR code – το τελικό κομμάτι για **how to export qr**

Αφού διαμορφώσετε το generator, απλώς καλείτε `Save`. Η μέθοδος δέχεται διαδρομή αρχείου και enum μορφής εικόνας.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Η μορφή PNG διατηρεί τις αιχμηρές άκρες, που προτιμούν οι σαρωτές. Το αρχείο `QrEncodeModeECIEncoding.png` θα εμφανιστεί στο φάκελο εξόδου του έργου (συνήθως `bin\Debug\net6.0`).

## Πλήρες παράδειγμα – από **create qr barcode** σε μια έτοιμη προς χρήση εικόνα

Συνδυάζοντας όλα τα παραπάνω, εδώ είναι το πλήρες, αυτόνομο πρόγραμμα:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος δημιουργεί το `UnicodeQr.png`. Ανοίγοντας το αρχείο εμφανίζεται ένα τυπικό QR matrix που, όταν σαρωθεί με smartphone, αποκωδικοποιείται σε:

```
Пример текста с Unicode 🚀
```

Επειδή **enabled ECI**, ο σαρωτής εμφανίζει σωστά τους κυριλλικούς χαρακτήρες και το emoji του πυραύλου.

## Πώς να δημιουργήσετε QR code image σε διαφορετικές μορφές

Αν χρειάζεστε JPEG, BMP ή SVG αντί για PNG, απλώς αλλάξτε το όρισμα `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Όλες οι μορφές διατηρούν τις ίδιες ρυθμίσεις κωδικοποίησης, έτσι το **how to generate QR** παραμένει συνεπές μεταξύ των τύπων εικόνας.

## Πώς να εξάγετε QR για web εφαρμογές

Τα Web API συχνά επιστρέφουν την εικόνα QR ως πίνακα byte. Μπορείτε να προσαρμόσετε τον προηγούμενο κώδικα ως εξής:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Αυτό το snippet απαντά στο **how to export QR** από ένα server‑side endpoint χωρίς να αγγίξει το σύστημα αρχείων.

## Συνηθισμένα προβλήματα και βέλτιστες πρακτικές

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| Οι σαρωτές επιστρέφουν ακατάληπτο κείμενο | Η ECI δεν είναι ενεργοποιημένη όταν το payload περιέχει Unicode | Ορίστε `QrEncodeMode = ECIEncoding` και `QrECIEncoding = UTF8` |
| Η εικόνα εμφανίζεται θολή μετά την κλιμάκωση | Χαμηλή τιμή `XDimension.Pixels` | Αυξήστε τη διάσταση pixel (π.χ., `6` ή `8`) πριν την αποθήκευση |
| Η διαδρομή αρχείου προκαλεί `UnauthorizedAccessException` | Προσπάθεια εγγραφής εκτός του εγγράψιμου καταλόγου της εφαρμογής | Χρησιμοποιήστε σχετική διαδρομή ή το φάκελο `%TEMP%` |
| Το μέγεθος αρχείου PNG είναι μεγάλο | Μεγάλο μέγεθος μονάδας + χωρίς συμπίεση | Χρησιμοποιήστε `BarCodeImageFormat.Jpeg` για απώλεια συμπίεση, ή μειώστε το `XDimension` |

### Συμβουλή επαγγελματία

Όταν **create QR barcode** για εκτύπωση σε φυσικά μέσα, δημιουργήστε μια διανυσματική μορφή (`Svg`) και αφήστε τον εκτυπωτή να κάνει rasterization. Οι διανυσματικές εικόνες κλιμακώνονται χωρίς να χάνουν την ευκρίνεια, διασφαλίζοντας ότι το QR παραμένει σαρώσιμο σε οποιοδήποτε μέγεθος.

## Επόμενα βήματα

* **Generate QR code image** με προσαρμοσμένα χρώματα (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Προσθέστε ένα λογότυπο στο κέντρο του QR χρησιμοποιώντας `generator.Parameters.Barcode.QR.QrLogo`.
* Εξερευνήστε άλλους τύπους barcode (DataMatrix, PDF417) χρησιμοποιώντας την ίδια κλάση `BarcodeGenerator`.

Με την εξοικείωση με **create QR barcode**, **generate QR code image**, **how to enable ECI**, και **how to export QR**, μπορείτε να ενσωματώσετε ισχυρούς, πολυγλωσσικούς QR κώδικες σε οποιαδήποτε εφαρμογή .NET.

---


## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετα χαρακτηριστικά του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας projects.

- [Πώς να δημιουργήσετε QR Code Image σε Python με Aspose.Barcode – Πλήρης Οδηγός](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Πώς να δημιουργήσετε QR code java χρησιμοποιώντας τη βιβλιοθήκη Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Πώς να δημιουργήσετε εικόνα barcode PDF417 σε C# – πλήρης οδηγός](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}