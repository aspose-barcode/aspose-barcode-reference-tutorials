---
date: 2026-12-19
description: Μάθετε πώς να δημιουργήσετε QR code java και να δημιουργήσετε πολλαπλά
  barcode σε μία εικόνα χρησιμοποιώντας το Aspose.BarCode for Java. Περιλαμβάνει ρύθμιση,
  κώδικα και αντιμετώπιση προβλημάτων.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Δημιουργία πολλαπλών barcode σε μία εικόνα
og_description: Δημιουργήστε QR code java και συνδυάστε πολλούς τύπους barcode σε
  μία εικόνα χρησιμοποιώντας το Aspose.BarCode for Java. Αυτός ο οδηγός βήμα‑βήμα
  παρουσιάζει αποσπάσματα κώδικα, συμβουλές ρύθμισης και οδηγίες αντιμετώπισης προβλημάτων
  για αξιόπιστη δημιουργία barcode.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Δημιουργία QR code java – δημιουργία πολλαπλών barcode σε εικόνα
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: Δημιουργία QR code java – δημιουργία πολλαπλών barcode σε μία εικόνα
url: /el/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία QR code java – δημιουργία πολλαπλών barcode σε μία εικόνα

## Εισαγωγή

Στο παρόν tutorial θα μάθετε **how to create QR code java** και θα συγχωνεύσετε διάφορους τύπους barcode σε έναν ενιαίο καμβά χρησιμοποιώντας **Aspose.BarCode for Java**. Είτε χρειάζεστε μια συμπαγή ετικέτα QR, ένα barcode προϊόντος, ή ένα μείγμα 2‑Δ και γραμμικών συμβολισμών, αυτός ο οδηγός σας καθοδηγεί βήμα προς βήμα—από τη ρύθμιση του έργου μέχρι την αποθήκευση της τελικής συνδυασμένης εικόνας—ώστε να ξεκινήσετε άμεσα την ενσωμάτωση της δημιουργίας barcode στις εφαρμογές Java σας. Η προσέγγιση λειτουργεί σε Java 8 και νεότερες εκδόσεις, και ο ίδιος κώδικας μπορεί να επαναχρησιμοποιηθεί σε επιτραπέζιες, διακομιστικές ή Android περιβάλλοντα.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη πρέπει να χρησιμοποιήσω?** Το Aspose.BarCode for Java παρέχει το πιο πλήρες σύνολο συμβολισμών.  
- **Μπορώ να δημιουργήσω διαφορετικούς τύπους barcode μαζί;** Ναι, μπορείτε να συνδυάσετε CODE_39, QR, AZTEC και άλλα σε έναν ενιαίο καμβά.  
- **Χρειάζομαι άδεια για ανάπτυξη;** Μια δωρεάν δοκιμή λειτουργεί για δοκιμές· απαιτείται εμπορική άδεια για παραγωγή.  
- **Ποια έκδοση της Java υποστηρίζεται;** Η Java 8 και νεότερες είναι πλήρως συμβατές.  
- **Μπορεί να ρυθμιστεί η μορφή εξόδου;** Μπορείτε να εξάγετε την συνδυασμένη εικόνα ως PNG, JPEG, BMP ή TIFF.

## Τι είναι το create QR code java;

`create QR code java` είναι η διαδικασία μετατροπής μιας αλφαριθμητικής συμβολοσειράς σε έναν δισδιάστατο πίνακα που μπορούν να διαβάσουν τα smartphones ή οι σαρωτές barcode. Στην Java, αυτός ο πίνακας αποδίδεται ως αρχείο εικόνας που μπορεί να εμφανιστεί, εκτυπωθεί ή ενσωματωθεί σε άλλα έγγραφα. Το Aspose.BarCode for Java διαχειρίζεται την κωδικοποίηση, το επίπεδο διόρθωσης σφαλμάτων και την απόδοση εικονοστοιχείων, ώστε να μην χρειάζεται να διαχειρίζεστε χειροκίνητα την επεξεργασία εικόνας χαμηλού επιπέδου.

## Γιατί να χρησιμοποιήσετε το Aspose.BarCode Java για τη δημιουργία barcode java;

Το Aspose.BarCode υποστηρίζει πάνω από 50 symbologies—συμπεριλαμβανομένων QR, Data Matrix, Code 128, AZTEC και παραδοσιακών γραμμικών κωδίκων—κάνοντας το μια ευέλικτη βιβλιοθήκη barcode για Java. Δημιουργεί anti‑aliased εικόνες έως 1200 dpi και μπορεί να παράγει raster αρχεία έως 2000 × 2000 pixel. Το pure‑Java API λειτουργεί σε οποιοδήποτε JVM, από τοπικούς διακομιστές μέχρι cloud containers.  
Επιπλέον πλεονεκτήματα περιλαμβάνουν έξοδο υψηλής ανάλυσης, εκτενείς επιλογές προσαρμογής και ένα απλό API που λειτουργεί σε όλες τις κύριες πλατφόρμες.

## Προαπαιτούμενα

- Μια σταθερή κατανόηση των βασικών της Java.  
- JDK 8 ή νεότερο εγκατεστημένο και ρυθμισμένο στο `PATH` σας.  
- Το JAR του Aspose.BarCode for Java (κατεβάστε από την επίσημη σελίδα λήψης του Aspose.BarCode for Java).  
- Ένα IDE όπως IntelliJ IDEA ή Eclipse για επεξεργασία και εκτέλεση του παραδείγματος.  
- (Προαιρετικό) Ένα αρχείο άδειας δοκιμής εάν θέλετε να αξιολογήσετε το πλήρες σύνολο λειτουργιών χωρίς περιορισμούς.

## Εισαγωγή namespaces

Οι δηλώσεις import φέρνουν τις κλάσεις του Aspose.BarCode στο πεδίο ορατότητας, επιτρέποντάς σας να τις αναφέρετε χωρίς πλήρως-καθορισμένα ονόματα.

- `BarcodeGenerator` είναι η βασική κλάση που δημιουργεί εικόνες barcode από αλφαριθμητικά δεδομένα.  
- `EncodeTypes` είναι ένα enum που καθορίζει ποια symbology barcode θα παραχθεί.  
- `BarCodeImageFormat` ορίζει τη μορφή εξόδου της εικόνας για το παραγόμενο barcode.

## Βήμα 1: ορίστε τον φάκελο πόρων

Ο **φάκελος πόρων** είναι ο φάκελος στο σύστημα αρχείων σας όπου θα γραφτούν όλες οι παραγόμενες εικόνες barcode. Ορίζοντάς τον μία φορά διατηρεί το έργο σας οργανωμένο και διευκολύνει τον καθαρισμό των παλιών αρχείων.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Βήμα 2: δημιουργήστε μια συλλογή barcode

Ένα `HashMap<String, EncodeTypes>` αποθηκεύει τη συμβολοσειρά δεδομένων κάθε barcode μαζί με τη symbology που θέλετε να χρησιμοποιήσετε. Το `HashMap` είναι μια συλλογή Java που αντιστοιχίζει κλειδιά σε τιμές. Αυτή η συλλογή καθοδηγεί τον βρόχο δημιουργίας που ακολουθεί.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Βήμα 3: δημιουργήστε εικόνες barcode

Ο βρόχος δημιουργίας επαναλαμβάνεται πάνω στο `HashMap`, δημιουργεί ένα `BarcodeGenerator` για κάθε καταχώρηση και καλεί το `generateBarCodeImage()` για να λάβει ένα `BufferedImage`.

`BarcodeGenerator` είναι η βασική κλάση στο Aspose.BarCode for Java που δημιουργεί εικόνες barcode από αλφαριθμητικά δεδομένα.

`BufferedImage` είναι μια κλάση Java που αντιπροσωπεύει μια εικόνα στη μνήμη, την οποία μπορείτε αργότερα να σχεδιάσετε σε άλλο καμβά. Όλες οι εικόνες προστίθενται σε ένα `ArrayList<BufferedImage>` για μετέπειτα σύνθεση. Το `ArrayList` είναι μια υλοποίηση λίστας με δυνατότητα αλλαγής μεγέθους στη Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Βήμα 4: δημιουργήστε μια συνδυασμένη εικόνα

Αρχικά, ο αλγόριθμος υπολογίζει το **μέγιστο πλάτος** μεταξύ όλων των εικόνων barcode και το **συνολικό ύψος** που απαιτείται για την κατακόρυφη στοίβαξή τους με προαιρετικό διάστημα. Στη συνέχεια δημιουργεί ένα `BufferedImage` αυτού του μεγέθους και σχεδιάζει κάθε barcode στον καμβά χρησιμοποιώντας ένα αντικείμενο `Graphics2D`.

`Graphics2D` είναι μια κλάση Java που παρέχει δυνατότητες 2D απόδοσης για σχεδίαση σχημάτων και εικόνων. Επαναχρησιμοποιώντας ένα μόνο αντικείμενο `Graphics2D` μειώνετε το κόστος κατανομής αντικειμένων και βελτιώνετε την απόδοση κατά την επεξεργασία δεκάδων barcode.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Βήμα 5: αποθηκεύστε το αποτέλεσμα

Τέλος, η σύνθετη εικόνα γράφεται στο δίσκο με `ImageIO.write`, χρησιμοποιώντας τη μορφή που καθορίσατε (PNG, JPEG, BMP ή TIFF). Το `ImageIO.write` γράφει ένα `BufferedImage` σε αρχείο στην επιλεγμένη μορφή. Η διαδρομή του αρχείου είναι σχετική με τον φάκελο πόρων που ορίστηκε προηγουμένως, καθιστώντας εύκολη την εύρεση του αποτελέσματος από το περιβάλλον ανάπτυξής σας.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Κοινές περιπτώσεις χρήσης για τη δημιουργία πολλαπλών barcode

- **Packaging labels** – συνδυάστε κωδικούς προϊόντος, παρτίδας και αποστολής σε μία ετικέτα για μείωση του κόστους εκτύπωσης.  
- **Event tickets** – ενσωματώστε QR, Data Matrix και αναγνωριστικά Code 128 για διαφορετικούς σταθμούς σάρωσης σε έναν χώρο.  
- **Inventory management** – εμφανίστε SKU, δεδομένα ετικέτας RFID και σειριακούς αριθμούς μαζί για γρήγορο έλεγχο και ιχνηλασιμότητα.  
- **Retail price tags** – δείξτε ένα UPC barcode μαζί με QR code που συνδέεται με online λεπτομέρειες προϊόντος, όλα σε ένα εκτυπώσιμο φύλλο.

## Επίλυση προβλημάτων & συμβουλές

- **Image size issues** – προσαρμόστε τη μεταβλητή `offset` για να αυξήσετε ή να μειώσετε το διάστημα μεταξύ των barcode.  
- **Unsupported symbology** – επαληθεύστε ότι η έκδοση του Aspose.BarCode υποστηρίζει τον επιθυμητό τύπο barcode· νεότερες εκδόσεις προσθέτουν επιπλέον 2‑Δ κώδικες.  
- **Performance** – επαναχρησιμοποιήστε ένα μόνο αντικείμενο `Graphics2D` όταν δημιουργείτε πολλές εικόνες σε βρόχο για να μειώσετε το κόστος κατανομής αντικειμένων.  
- **Memory consumption** – για πολύ μεγάλες παρτίδες, σκεφτείτε να γράψετε κάθε barcode σε προσωρινό αρχείο και να κάνετε σύνθεση χρησιμοποιώντας streaming APIs ώστε να αποφύγετε τη διατήρηση όλων των αντικειμένων `BufferedImage` στη μνήμη ταυτόχρονα.

## Συχνές ερωτήσεις

**Q: Μπορώ να προσαρμόσω την εμφάνιση των μεμονωμένων barcode στην παραγόμενη εικόνα;**  
A: Ναι. Χρησιμοποιήστε τις ιδιότητες του `BarcodeGenerator` όπως `setBarColor`, `setBackgroundColor` και `setXDimension` για να μορφοποιήσετε κάθε barcode ανεξάρτητα πριν το προσθέσετε στον καμβά.

**Q: Είναι το Aspose.BarCode συμβατό με διαφορετικές symbologies barcode;**  
A: Απόλυτα. Η βιβλιοθήκη υποστηρίζει πάνω από 50 symbologies, συμπεριλαμβανομένων CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 και AZTEC, όπως φαίνεται σε αυτό το tutorial.

**Q: Πώς ενσωματώνω το Aspose.BarCode στο Java project μου;**  
A: Κατεβάστε το JAR από τη σελίδα λήψης της βιβλιοθήκης Aspose.BarCode for Java, προσθέστε το στο classpath του έργου σας και εισάγετε τα απαιτούμενα namespaces όπως φαίνεται στην ενότητα “Import namespaces”.

**Q: Μπορώ να χρησιμοποιήσω το Aspose.BarCode για εμπορικές εφαρμογές;**  
A: Ναι. Αγοράστε άδεια από τη σελίδα αγοράς άδειας Aspose.BarCode για να αφαιρέσετε τους περιορισμούς της δοκιμής και να λάβετε πλήρη υποστήριξη παραγωγής.

**Q: Υπάρχουν διαθέσιμες επιλογές δοκιμής για το Aspose.BarCode;**  
A: Φυσικά. Μια δωρεάν άδεια δοκιμής είναι διαθέσιμη από τη σελίδα λήψης δωρεάν δοκιμής του Aspose.BarCode, παρέχοντάς σας πλήρη πρόσβαση στο API για αξιολόγηση.

**Q: Πώς δημιουργώ ένα QR code υψηλής ανάλυσης για εκτύπωση;**  
A: Ορίστε την ιδιότητα `setResolutionDpi` στο `BarcodeGenerator` πριν καλέσετε το `generateBarCodeImage()`, στη συνέχεια αποθηκεύστε το αποτέλεσμα σε μορφή χωρίς απώλειες όπως PNG.

**Q: Τι πρέπει να κάνω αν η συνδυασμένη εικόνα εμφανίζεται αποκομμένη;**  
A: Επαληθεύστε ότι οι υπολογισμοί `offset` και του μεγέθους του καμβά λαμβάνουν σωστά υπόψη όλα τα ύψη των barcode· η αύξηση του ύψους του καμβά ή η μείωση των μεμονωμένων μεγεθών barcode λύνει τα περισσότερα προβλήματα αποκοπής.

## Σχετικά άρθρα

- [Πώς να δημιουργήσετε εικόνα Barcode Java – Προσθήκη περιγράμματος με Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Πώς να δημιουργήσετε Barcode Java: Αποθήκευση σε ροές με Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Πώς να δημιουργήσετε Barcode Java και να εκτυπώσετε Barcode με Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Τελευταία ενημέρωση:** 2026-12-19  
**Δοκιμή με:** Aspose.BarCode for Java 24.11  
**Συγγραφέας:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}