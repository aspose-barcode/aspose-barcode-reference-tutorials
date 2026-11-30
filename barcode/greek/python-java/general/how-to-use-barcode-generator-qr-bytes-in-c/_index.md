---
category: general
date: 2026-11-30
description: Το tutorial του barcode generator QR bytes δείχνει πώς να κωδικοποιήσετε
  ακατέργαστα δεδομένα byte και να προσαρμόσετε το μέγεθος του QR code χρησιμοποιώντας
  το Aspose.BarCode σε C#. Μάθετε βήμα‑βήμα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: el
lastmod: 2026-11-30
og_description: Το tutorial του barcode generator QR bytes εξηγεί την κωδικοποίηση
  ακατέργαστων bytes και την προσαρμογή του μεγέθους του QR code με το Aspose.BarCode.
  Ακολουθήστε το πλήρες παράδειγμα C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Γεννήτρια barcode QR bytes σε C# – πλήρης οδηγός
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Πώς να χρησιμοποιήσετε τα QR bytes της γεννήτριας barcode σε C#
url: /el/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να χρησιμοποιήσετε το barcode generator QR bytes σε C#

Εάν χρειάζεται να εργαστείτε με ακατέργαστα δεδομένα byte σε έναν QR barcode, η προσέγγιση **barcode generator QR bytes** σας επιτρέπει να κωδικοποιήσετε ακριβώς ό,τι παρέχετε. Αυτό το tutorial σας καθοδηγεί στη δημιουργία ενός QR κώδικα από έναν πίνακα byte και **την προσαρμογή του μεγέθους του QR κώδικα** σε C#.

Θα μάθετε πώς να προετοιμάσετε το payload των byte, να διαμορφώσετε τον γεννήτρια, να ρυθμίσετε τις διαστάσεις των modules και να αποθηκεύσετε το αποτέλεσμα ως εικόνα. Ο οδηγός υποθέτει ότι έχετε εγκαταστήσει τη βιβλιοθήκη Aspose.BarCode for .NET και έχετε βασική κατανόηση της σύνταξης C#.

## Τι θα χρειαστείτε

- .NET 6.0 ή νεότερο (ο κώδικας λειτουργεί επίσης με .NET Framework 4.6+)
- Aspose.BarCode for .NET (πακέτο NuGet `Aspose.BarCode`)
- Οποιοδήποτε IDE που υποστηρίζει C# (Visual Studio, Rider, VS Code κ.λπ.)

Η ύπαρξη αυτών των προαπαιτήσεων εξασφαλίζει ότι το παράδειγμα θα μεταγλωττιστεί χωρίς πρόσθετη διαμόρφωση.

## Πώς να χρησιμοποιήσετε το barcode generator QR bytes σε C#

Παρακάτω υπάρχει ένα πλήρες, εκτελέσιμο πρόγραμμα που επιδεικνύει τη ροή εργασίας **barcode generator QR bytes** και δείχνει πώς να **προσαρμόσετε το μέγεθος του QR κώδικα**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Επεξήγηση κάθε βήματος

1. **Ορισμός ακατέργαστων byte** – Ο πίνακας `rawBytes` περιέχει τις ακριβείς τιμές byte που θέλετε να αντιπροσωπεύει ο QR κώδικας. Η χρήση της λειτουργίας *bytes* εξασφαλίζει ότι καμία μετατροπή χαρακτήρων δεν τροποποιεί τα δεδομένα.

2. **Μετατροπή σε string** – Η Aspose.BarCode αναμένει είσοδο τύπου `string`. Ο βρόχος `StringBuilder` μετατρέπει κάθε byte σε `char` και δημιουργεί το string χωρίς να αλλάζει τις υποκείμενες τιμές.

3. **Δημιουργία `BarcodeGenerator`** – Ο κατασκευαστής λαμβάνει `EncodeTypes.QR` για να υποδείξει QR barcode και το string `dataToEncode`.

4. **Προσαρμογή μεγέθους QR κώδικα** – Η ιδιότητα `XDimension.Pixels` ελέγχει πόσα pixel καταλαμβάνει κάθε QR module. Η αύξηση αυτής της τιμής κάνει τον QR κώδικα μεγαλύτερο και πιο εύκολο στην ανάγνωση σε οθόνες χαμηλής ανάλυσης. Η προεπιλογή είναι 2 pixel· ορίζοντας την σε 4 pixel διπλασιάζει το συνολικό μέγεθος.

5. **Ορισμός λειτουργίας κωδικοποίησης σε Bytes** – Η `QrEncodeMode.Bytes` λέει στη γεννήτρια να αντιμετωπίζει την είσοδο ως ακατέργαστα byte αντί να προσπαθεί να την ερμηνεύσει ως κείμενο ή αριθμητικά δεδομένα.

6. **Προσθήκη ετικέτας** – Η `TwoDDisplayText` τοποθετεί μια ανθρώπινα αναγνώσιμη λεζάντα κάτω από το σύμβολο QR, χρήσιμη για εντοπισμό σφαλμάτων ή διεπαφές χρήστη.

7. **Αποθήκευση ως PNG** – Η μέθοδος `Save` γράφει τον QR κώδικα σε αρχείο. Μπορείτε να αλλάξετε τη μορφή σε `Jpeg`, `Bmp` ή `Svg` χρησιμοποιώντας διαφορετική τιμή του `BarCodeImageFormat`.

#### Αναμενόμενο αποτέλεσμα

Η εκτέλεση του προγράμματος δημιουργεί ένα αρχείο με όνομα **QrEncodeModeBytes.png** στον φάκελο εξόδου του έργου. Η εικόνα περιέχει έναν QR κώδικα που, όταν σαρωθεί, επιστρέφει την αρχική ακολουθία byte. Η λεζάντα “Bytes mode” εμφανίζεται κάτω από το σύμβολο.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="παράδειγμα barcode generator QR bytes"}

## Προσαρμογή μεγέθους QR κώδικα με XDimension

Το μέγεθος ενός QR κώδικα καθορίζεται από δύο παράγοντες:

| Παράγοντας                     | Πώς να το ρυθμίσετε                                                                 |
|-------------------------------|--------------------------------------------------------------------------------------|
| **Μέγεθος pixel module**      | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>`                        |
| **Συνολικές διαστάσεις εικόνας** | Χρησιμοποιήστε `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (προαιρετικό) |

Η αύξηση του `Pixels` από την προεπιλογή **2** σε **4** (όπως φαίνεται στο παράδειγμα) διπλασιάζει το πλάτος και το ύψος του QR matrix. Εάν χρειάζεστε QR κώδικα που να ταιριάζει σε συγκεκριμένη περιοχή εκτύπωσης, πειραματιστείτε με τιμές μεταξύ **2** και **10**. Μεγαλύτερες τιμές βελτιώνουν την αναγνωσιμότητα σε οθόνες αλλά αυξάνουν το μέγεθος του αρχείου.

**Pro tip:** Όταν σκοπεύετε να ενσωματώσετε τον QR κώδικα σε PDF ή να τον εκτυπώσετε σε ετικέτα, ορίστε το `Pixels` σε τιμή που ταιριάζει με το στοχευμένο DPI. Για εκτύπωση 300 DPI, μέγεθος pixel **6** ή **8** συνήθως δίνει καθαρά αποτελέσματα.

## Διαχείριση ακραίων περιπτώσεων και συχνές ερωτήσεις

- **Τι γίνεται αν ο πίνακας byte είναι κενός;**  
  Η γεννήτρια θα δημιουργήσει έναν QR κώδικα που κωδικοποιεί μια κενή συμβολοσειρά. Οι σαρωτές δεν επιστρέφουν δεδομένα, κάτι που είναι έγκυρο αποτέλεσμα. Ίσως θελήσετε να επικυρώσετε την είσοδο πριν δημιουργήσετε το barcode.

- **Μπορώ να συνδυάσω byte με κείμενο;**  
  Οι QR κώδικες υποστηρίζουν μεικτές λειτουργίες, αλλά όταν ορίσετε `QrEncodeMode.Bytes`, η βιβλιοθήκη αντιμετωπίζει ολόκληρο το payload ως ακατέργαστα byte. Για ανάμειξη, κρατήστε τη λειτουργία σε `Auto` και αφήστε τη βιβλιοθήκη να αποφασίσει.

- **Πώς αλλάζω το επίπεδο διόρθωσης σφαλμάτων;**  
  Χρησιμοποιήστε `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (ή `Medium`, `Quartile`, `Low`). Τα υψηλότερα επίπεδα διόρθωσης αυξάνουν την ανθεκτικότητα σε φθορές αλλά μειώνουν τη χωρητικότητα δεδομένων.

- **Είναι υποχρεωτική η μορφή PNG;**  
  Όχι. Αντικαταστήστε το `BarCodeImageFormat.Png` με `Jpeg`, `Bmp` ή `Svg` ανάλογα με τις απαιτήσεις σας.

## Πλήρης λίστα κώδικα

Για ευκολία, εδώ είναι ολόκληρο το πρόγραμμα σε ένα μπλοκ. Αντιγράψτε το σε ένα νέο έργο console, προσθέστε το πακέτο NuGet Aspose.BarCode και τρέξτε.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Συμπέρασμα

Τώρα διαθέτετε μια πλήρη λύση **barcode generator QR bytes** που κωδικοποιεί ακατέργαστα δεδομένα byte και σας επιτρέπει να **προσαρμόσετε το μέγεθος του QR κώδικα** μέσω της ιδιότητας `XDimension.Pixels`. Ρυθμίζοντας το μέγεθος pixel και προαιρετικά το επίπεδο διόρθωσης σφαλμάτων, μπορείτε να δημιουργήσετε QR κώδικες που ικανοποιούν τις οπτικές και

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συνδεδεμένα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}