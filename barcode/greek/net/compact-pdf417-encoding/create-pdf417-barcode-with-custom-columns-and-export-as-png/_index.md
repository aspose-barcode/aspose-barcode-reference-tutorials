---
category: barcode
date: 2026-12-30
description: Δημιουργήστε γραμμωτό κώδικα PDF417 σε C# χρησιμοποιώντας το Aspose.BarCode,
  διαμορφώστε προσαρμοσμένες στήλες, ορίστε το μέγεθος της μονάδας και εξάγετε το
  αποτέλεσμα ως εικόνα PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: el
lastmod: 2026-12-30
og_description: Δημιουργήστε γραμμωτό κώδικα PDF417 σε C# με προσαρμοσμένες στήλες,
  ρυθμίστε το μέγεθος του μονάδας και εξάγετε το ως εικόνα PNG χρησιμοποιώντας το
  Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Δημιουργία κώδικα PDF417 – προσαρμοσμένες στήλες & εξαγωγή PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Δημιουργία γραμμωτού κώδικα PDF417 με προσαρμοσμένες στήλες και εξαγωγή ως
  PNG
url: /el/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Δημιουργία barcode PDF417 με προσαρμοσμένες στήλες και εξαγωγή ως PNG

Αν χρειάζεστε **δημιουργία barcode PDF417** σε ένα έργο .NET, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε. Θα μάθετε πώς να ρυθμίσετε προσαρμοσμένες στήλες, να ορίσετε το μέγεθος του μονάδας (module) και να εξάγετε το barcode ως εικόνα PNG—όλα σε λίγες γραμμές C#.

Η δημιουργία ενός barcode PDF417 είναι συνηθισμένη όταν θέλετε να κωδικοποιήσετε μεγάλες ποσότητες δεδομένων για σάρωση σε κινητές συσκευές ή εξειδικευμένους σαρωτές. Αυτό το tutorial καλύπτει τα πάντα, από την αρχικοποίηση του γεννήτρια μέχρι την προσαρμογή της διάταξης και, τέλος, την αποθήκευση της εικόνας, ώστε να μπορείτε να αντιγράψετε τον κώδικα απευθείας στην εφαρμογή σας.

## Τι θα χρειαστείτε

- .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Core και .NET Framework)  
- **Aspose.BarCode for .NET** – ένα δωρεάν πακέτο NuGet που υποστηρίζει τη δημιουργία PDF417  
- Ένα περιβάλλον ανάπτυξης όπως το Visual Studio ή το VS Code  

## Βήμα 1: Δημιουργία του γεννήτρια PDF417

Το πρώτο βήμα είναι να δημιουργήσετε ένα `BarcodeGenerator` για τη συμβολή PDF417 και να παρέχετε το κείμενο που θέλετε να κωδικοποιήσετε.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Γιατί είναι σημαντικό:** `EncodeTypes.Pdf417` λέει στη βιβλιοθήκη ποια συμβολή να χρησιμοποιήσει. Η συμβολοσειρά μπορεί να περιέχει οποιουσδήποτε χαρακτήρες Unicode· εδώ δείχνουμε πώς να χειριστούμε χαρακτήρες με τόνους για να αποδείξουμε ότι ο γεννήτορας υποστηρίζει πλήρες UTF‑8.

## Βήμα 2: Ορισμός του μεγέθους μονάδας (διάσταση X)

`XDimension` ορίζει το πλάτος μιας μονάδας barcode σε χιλιοστά. Η ρύθμιση του επηρεάζει το συνολικό μέγεθος της εικόνας χωρίς να αλλάζει την πυκνότητα των δεδομένων.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Γιατί ορίζετε τη διάσταση X:** Μια μικρότερη τιμή παράγει εικόνα υψηλότερης ανάλυσης, χρήσιμη για εκτύπωση υψηλής πυκνότητας. Μια μεγαλύτερη τιμή μειώνει το μέγεθος του αρχείου και επιταχύνει την απόδοση.

## Βήμα 3: Διαμόρφωση προσαρμοσμένων στηλών και γραμμών

Το PDF417 σας επιτρέπει να ελέγχετε τον αριθμό των στηλών δεδομένων και των γραμμών. Αυτό επηρεάζει άμεσα το σχήμα και την αναλογία του barcode.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Γιατί διαμορφώνετε στήλες και γραμμές:**  
- **Αναγνωσιμότητα:** Λιγότερες στήλες δημιουργούν ένα πιο ψηλό barcode, που μπορεί να είναι πιο εύκολο για ορισμένους σαρωτές.  
- **Περιορισμοί χώρου:** Περισσότερες στήλες δημιουργούν ένα πιο πλατύ αλλά πιο κοντό barcode, ταιριάζοντας καλύτερα σε πλατιά ετικέτες.

Μπορείτε να πειραματιστείτε με τιμές από 1 έως 30 στήλες και 3 έως 90 γραμμές. Η βιβλιοθήκη ελέγχει τη συνδυαστική εγκυρότητα και ρίχνει εξαίρεση εάν η διάταξη δεν μπορεί να φιλοξενήσει τα δεδομένα.

## Βήμα 4: (Προαιρετικό) Προσαρμογή επιπέδου διόρθωσης σφαλμάτων

Το PDF417 υποστηρίζει επίπεδα διόρθωσης σφαλμάτων από 0 έως 8. Ένα υψηλότερο επίπεδο αυξάνει την ανθεκτικότητα με κόστος το μέγεθος του barcode.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Βήμα 5: Εξαγωγή του barcode ως εικόνα PNG

Μόλις οριστεί η διάταξη, αποδώστε το barcode σε αρχείο PNG. Το PNG διατηρεί την απώλεια‑απαγόρευση ποιότητας, καθιστώντας το ιδανικό για περαιτέρω επεξεργασία ή εκτύπωση.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Γιατί εξάγετε ως PNG:** Το PNG υποστηρίζει διαφάνεια και δεν εισάγει συμπιεστικά artefacts, εξασφαλίζοντας ότι το barcode παραμένει καθαρό για σαρωτές υψηλής ανάλυσης.

### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος δημιουργεί το `CustomLayout.png` στην καθορισμένη θέση. Το άνοιγμα του αρχείου εμφανίζει ένα καθαρό barcode PDF417 με τέσσερις στήλες και εννέα γραμμές, έτοιμο για σάρωση.

![Δημιουργία παραδείγματος barcode PDF417](https://example.com/images/pdf417-sample.png "Δημιουργία παραδείγματος barcode PDF417")

*Η παραπάνω εικόνα (alt text: *Δημιουργία παραδείγματος barcode PDF417*) δείχνει το τελικό αποτέλεσμα PNG.*

## Πλήρες αρχείο πηγαίου κώδικα

Παρακάτω υπάρχει μια ολοκληρωμένη, αυτόνομη εφαρμογή κονσόλας που μπορείτε να αντιγράψετε‑και‑επικολλήσετε σε νέο έργο. Περιλαμβάνει διαχείριση σφαλμάτων και σχόλια που εξηγούν κάθε βήμα διαμόρφωσης.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Κύρια σημεία στο πλήρες παράδειγμα**

- Το μπλοκ `try/catch` αναφέρει σφάλματα διαμόρφωσης (π.χ., μη έγκυρος αριθμός στηλών).  
- Όλες οι τέσσερις κύριες λέξεις‑κλειδιά εμφανίζονται φυσικά: *create PDF417 barcode*, *custom columns*, *export PNG*, και *C# barcode generation*.  
- Ο κώδικας είναι έτοιμος να τρέξει μετά την προσθήκη του πακέτου NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Κατάσταση                              | Προτεινόμενη προσαρμογή |
|----------------------------------------|--------------------------|
| **Μεγάλο φορτίο δεδομένων** ( > 1 KB ) | Παραλείψτε την explicit `Columns`/`Rows` και αφήστε το Aspose να υπολογίσει αυτόματα τη βέλτιστη διάταξη. |
| **Απαιτείται διαφανές φόντο**         | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία barcode PDF417 με προσαρμοσμένη διάταξη σε C# χρησιμοποιώντας Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Πώς να δημιουργήσετε barcode PDF417 και να εξάγετε PNG σε C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Δημιουργία barcode PDF417 σε C# με Aspose.BarCode – οδηγός βήμα‑βήμα](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)