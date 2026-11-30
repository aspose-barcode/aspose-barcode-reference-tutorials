---
category: general
date: 2026-11-30
description: Δημιουργήστε κωδικό QR σε C# και αποθηκεύστε τον ως εικόνα PNG. Μάθετε
  πώς να δημιουργείτε QR, μικρό QR και να δημιουργείτε εικόνα QR με το Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: el
lastmod: 2026-11-30
og_description: Δημιουργήστε κωδικό QR σε C# και αποθηκεύστε τον ως εικόνα PNG. Ακολουθήστε
  αυτόν τον οδηγό βήμα‑βήμα για να μάθετε πώς να δημιουργείτε QR, μικρό QR και να
  δημιουργείτε εικόνα QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Πώς να δημιουργήσετε κωδικό QR και να τον εξάγετε ως εικόνα PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Πώς να δημιουργήσετε κωδικό QR και να τον εξάγετε ως εικόνα PNG
url: /el/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε QR barcode και να το εξάγετε ως εικόνα PNG

Αν χρειάζεστε **να δημιουργήσετε QR barcode** σε μια εφαρμογή .NET, αυτός ο οδηγός σας δείχνει ακριβώς **πώς να δημιουργήσετε QR** κώδικες, να ρυθμίσετε μια **Micro QR** έκδοση, και **να δημιουργήσετε αρχεία QR image** που μπορούν να χρησιμοποιηθούν σε αναφορές, κινητές εφαρμογές ή έντυπο υλικό. Η λύση λειτουργεί με την πιο πρόσφατη έκδοση του Aspose.BarCode για .NET (v23.9) και απαιτεί μόνο λίγες γραμμές κώδικα C#.

Θα ολοκληρώσετε αυτό το tutorial με ένα έτοιμο PNG αρχείο που περιέχει ένα Micro QR (M4) που κωδικοποιεί το κείμενο “ASPOSE”. Η ίδια προσέγγιση λειτουργεί για οποιοδήποτε κείμενο, οποιαδήποτε έκδοση QR, και οποιαδήποτε υποστηριζόμενη μορφή εικόνας.

## Προαπαιτούμενα

Πριν γράψετε κώδικα, βεβαιωθείτε ότι έχετε:

| Απαίτηση | Αιτία |
|----------|-------|
| .NET 6.0 SDK ή νεότερο | Παρέχει το runtime για έργα C#. |
| Visual Studio 2022 (ή οποιοδήποτε IDE που υποστηρίζει .NET) | Διευκολύνει τη δημιουργία έργων και τον εντοπισμό σφαλμάτων. |
| Aspose.BarCode for .NET NuGet package | Παρέχει την κλάση `BarcodeGenerator` που χρησιμοποιείται στο παράδειγμα. |
| Δικαίωμα εγγραφής στον προορισμό | Απαιτείται για την επιτυχία του `qrGenerator.Save(...)`. |

Μπορείτε να προσθέσετε το πακέτο NuGet με την ακόλουθη εντολή CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Συμβουλή:** Εάν εργάζεστε σε CI/CD pipeline, κλειδώστε την έκδοση του πακέτου για να αποφύγετε απρόσμενες αλλαγές που σπάζουν τη λειτουργία.

## Βήμα 1: Αρχικοποίηση του QR barcode generator

Η πρώτη γραμμή δημιουργεί μια παρουσία της κλάσης `BarcodeGenerator` που γνωρίζει ότι πρέπει να παραγάγει έναν QR κώδικα (`EncodeTypes.QR`) και ότι το κωδικοποιημένο payload είναι η συμβολοσειρά `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Γιατί είναι σημαντικό:**  
`EncodeTypes.QR` ενημερώνει τη βιβλιοθήκη να χρησιμοποιήσει τη συμβολική QR. Εάν παραλείψετε αυτό το όρισμα, ο δημιουργός θα επιστρέψει στην προεπιλογή (Code128) και η παραγόμενη εικόνα δεν θα μπορεί να σαρωθεί ως QR κώδικας.

## Βήμα 2: Ορισμός του μεγέθους του module (διάσταση pixel)

Ένας QR κώδικας αποτελείται από τετράγωνα modules. Η ιδιότητα `XDimension` ελέγχει πόσα pixel καταλαμβάνει κάθε module. Ορίζοντας την τιμή `4` δημιουργείται ένα module 4 × 4 pixel, το οποίο εξισορροπεί την αναγνωσιμότητα στην οθόνη και το μέγεθος του αρχείου.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Γιατί είναι σημαντικό:**  
Εάν το μέγεθος του module είναι πολύ μικρό (π.χ., 1 pixel), ο κώδικας μπορεί να γίνει μη αναγνώσιμος σε οθόνες χαμηλής ανάλυσης. Αντίθετα, ένα πολύ μεγάλο module (π.χ., 10 pixels) αυξάνει το μέγεθος της εικόνας χωρίς πρακτικό όφελος.

## Βήμα 3: Επιλέξτε την έκδοση Micro QR που χρειάζεστε

Οι κώδικες Micro QR υπάρχουν σε τέσσερις εκδόσεις (M1‑M4). Η έκδοση M4 μπορεί να αποθηκεύσει έως 35 αριθμητικούς χαρακτήρες ή 21 αλφαριθμητικούς χαρακτήρες, καθιστώντας την ιδανική για σύντομους ταυτοποιητές. Η παρακάτω γραμμή εξαναγκάζει τον δημιουργό να χρησιμοποιήσει **Micro QR version M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Γιατί είναι σημαντικό:**  
Χωρίς ρητή ρύθμιση της έκδοσης, η βιβλιοθήκη επιλέγει τη μικρότερη έκδοση που χωράει τα δεδομένα. Για καθορισμένες διατάξεις—ιδιαίτερα όταν χρειάζεστε γνωστό αριθμό modules για ευθυγράμμιση με άλλα γραφικά—η καθορισμένη `VersionM4` εγγυάται τις ίδιες διαστάσεις κάθε φορά.

## Βήμα 4: Αποθήκευση του barcode ως εικόνα PNG

Το τελευταίο βήμα γράφει τον παραγόμενο QR κώδικα στο δίσκο. Το PNG είναι loss‑less, διατηρώντας τις καθαρές άκρες που απαιτούνται για αξιόπιστη σάρωση.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Σημαντικό:** Αντικαταστήστε το `YOUR_DIRECTORY` με μια απόλυτη ή σχετική διαδρομή που υπάρχει στο μηχάνημα που εκτελεί τον κώδικα. Η μέθοδος `Save` θα ρίξει `DirectoryNotFoundException` εάν ο φάκελος δεν υπάρχει.

### Αναμενόμενο αποτέλεσμα

Μετά την εκτέλεση του προγράμματος, θα βρείτε ένα αρχείο με όνομα **QRVersionM4.png** στον προορισμό. Το άνοιγμα του σε οποιονδήποτε προβολέα εικόνας εμφανίζει ένα καθαρό Micro QR (M4) που κωδικοποιεί τη λέξη “ASPOSE”. Η σάρωση της εικόνας με έναν QR reader σε smartphone επιστρέφει το ίδιο κείμενο.

![QR code που δημιουργήθηκε από το Aspose.BarCode και εμφανίζει το κείμενο “ASPOSE”. Η εικόνα αποθηκεύεται ως αρχείο PNG.](/images/qr-version-m4.png){: .center width="250"}

*Κείμενο alt εικόνας (για SEO & προσβασιμότητα):* **QR barcode που δημιουργήθηκε με το Aspose.BarCode και δείχνει πώς να δημιουργήσετε QR barcode και να το αποθηκεύσετε ως εικόνα PNG**.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει μια αυτόνομη εφαρμογή κονσόλας που συνδυάζει και τα τέσσερα βήματα. Αντιγράψτε τον κώδικα σε ένα νέο αρχείο `Program.cs`, επαναφέρετε τα πακέτα NuGet και τρέξτε το.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Επεξήγηση του πλήρους παραδείγματος**

* Οι δηλώσεις `using` εισάγουν το namespace Aspose.BarCode.
* Όλη η διαμόρφωση γίνεται μέσω της ιδιότητας `Parameters`, η οποία ομαδοποιεί τις ρυθμίσεις ειδικές για barcode.
* Η μέθοδος `Save` λαμβάνει δύο ορίσματα: το όνομα αρχείου (συμπεριλαμβανομένης της διαδρομής) και την επιθυμητή μορφή εικόνας (`BarCodeImageFormat.Png`).

Η εκτέλεση του προγράμματος εκτυπώνει:

```
QR barcode saved to QRVersionM4.png
```

και δημιουργεί το αρχείο εικόνας στον ίδιο φάκελο με το εκτελέσιμο.

## Διαχείριση κοινών παραλλαγών

| Κατάσταση | Τι να αλλάξετε | Αιτία |
|-----------|----------------|-------|
| **Διαφορετικό payload** | Αντικαταστήστε το `"ASPOSE"` με οποιαδήποτε συμβολοσειρά UTF‑8 (π.χ., `"https://example.com"`). | Οι QR κώδικες μπορούν να κωδικοποιήσουν URLs, στοιχεία επαφής ή οποιοδήποτε σύντομο κείμενο. |
| **Μεγαλύτερη έκδοση QR** | Ορίστε `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (ή οποιαδήποτε μη‑Micro έκδοση). | Απαιτείται όταν τα δεδομένα υπερβαίνουν τη χωρητικότητα του Micro QR. |
| **Υψηλότερη ανάλυση** | Αυξήστε το `XDimension.Pixels` σε `6` ή `8`. | Χρήσιμο για εκτύπωση σε μεγάλες επιφάνειες όπου κάθε module πρέπει να είναι σαφώς ορατό. |
| **Διαφορετική μορφή εικόνας** | Χρησιμοποιήστε `BarCodeImageFormat.Jpeg` ή `BarCodeImageFormat.Bmp`. | Το JPEG μειώνει το μέγεθος αρχείου για χρήση στο web, το BMP μπορεί να απαιτείται από παλαιά συστήματα. |
| **Διαφανές φόντο** | Ορίστε `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Επιτρέπει την τοποθέτηση του QR κώδικα πάνω σε χρωματιστά UI στοιχεία χωρίς λευκό πλαίσιο. |

### Σκέψεις για ειδικές περιπτώσεις

* **Δικαιώματα φακέλου:** Εάν η εφαρμογή εκτελείται υπό λογαριασμό υπηρεσίας με περιορισμένα δικαιώματα, βεβαιωθείτε ότι ο προορισμός παρέχει δικαίωμα εγγραφής.
* **Unicode χαρακτήρες:** Το Aspose.BarCode υποστηρίζει UTF‑8, αλλά ορισμένα παλαιότερα scanners μπορεί να μην διαχειρίζονται ορισμένα scripts. Δοκιμάστε με το επιλεγμένο scanner hardware.
* **Αυτόματη επιλογή έκδοσης:** Όταν παραλείψετε τη ρύθμιση `QrVersion`, η βιβλιοθήκη επιλέγει τη μικρότερη κατάλληλη έκδοση. Αυτό είναι βολικό για δυναμικά δεδομένα αλλά κάνει το τελικό μέγεθος εικόνας απρόβλεπτο.

## Καλές πρακτικές για κώδικα παραγωγής

1. **Επικυρώστε το μήκος της εισόδου** πριν το αναθέσετε στον δημιουργό. Εάν η συμβολοσειρά υπερβαίνει τη χωρητικότητα της επιλεγμένης έκδοσης, η βιβλιοθήκη ρίχνει εξαίρεση.
2. **Τυλίξτε τη δημιουργία σε μπλοκ `try/catch`** για να εμφανίσετε κατανοητά σφάλματα (π.χ., έλλειψη μνήμης, μη έγκυρη διαδρομή).
3. **Κάντε cache τον δημιουργό** εάν χρειάζεται να παράγετε πολλούς QR κώδικες με τις ίδιες ρυθμίσεις· μόνο η συμβολοσειρά payload χρειάζεται να αλλάξει.
4. **Αποδεσμεύστε τον δημιουργό** όταν τελειώσετε (υλοποιεί το `IDisposable`) για να ελευθερώσετε φυσικούς πόρους:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Συμπέρασμα

Τώρα ξέρετε πώς να **δημιουργήσετε QR barcode**, να ελέγξετε το μέγεθός του, να επιλέξετε μια **Micro QR** έκδοση και να **δημιουργήσετε αρχεία QR image** σε C#. Ακολουθώντας τα τέσσερα βήματα—αρχικοποίηση, ορισμός μεγέθους module, επιλογή έκδοσης και αποθήκευση—μπορείτε να ενσωματώσετε QR κώδικες οπουδήποτε χρειάζεται η εφαρμογή σας, από συνημμένα email μέχρι επικάλυψη στην οθόνη.

Στη συνέχεια, εξερευνήστε συναφή θέματα όπως **πώς να δημιουργήσετε QR** κώδικες με διαφορετικά επίπεδα διόρθωσης σφαλμάτων, ενσωμάτωση λογοτύπων μέσα σε σύμβολα QR, ή μαζική δημιουργία QR εικόνων από λίστα CSV. Κάθε ένα από αυτά βασίζεται στα θεμέλια που καλύφθηκαν εδώ και μπορεί να υλοποιηθεί με το ίδιο API του Aspose.BarCode.

Μη διστάσετε να πειραματιστείτε με μεγαλύτερα modules, εναλλακτικές μορφές ή δυναμικές πηγές δεδομένων. Εάν αντιμετωπίσετε ερωτήσεις, η τεκμηρίωση του Aspose.BarCode και τα φόρουμ της κοινότητας παρέχουν λεπτομερή παραδείγματα και συμβουλές αντιμετώπισης προβλημάτων. Καλή προγραμματιστική!

## Τι Θα Πρέπει Να Μάθετε Στη Σύντομη Μελλοντική

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να δημιουργήσετε εικόνα barcode με Aspose.Barcode – οδηγός βήμα‑βήμα](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Δημιουργία εικόνας barcode και αποθήκευση σε μορφή PNG σε C# με Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Πώς να δημιουργήσετε micro pdf417 barcode και να δημιουργήσετε PNG σε C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}