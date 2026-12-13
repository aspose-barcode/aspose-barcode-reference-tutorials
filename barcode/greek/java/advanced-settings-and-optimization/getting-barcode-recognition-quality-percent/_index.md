---
date: 2026-12-13
description: Μάθετε πώς να ανακτήσετε το ποσοστό ποιότητας barcode σε Java με Aspose.Barcode.
  Οδηγός βήμα‑βήμα για την αξιολόγηση της ποιότητας ανάγνωσης barcode χρησιμοποιώντας
  Aspose.Barcode Java.
images:
- /java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/og-image.png
keywords:
- retrieve barcode quality percentage
- aspose barcode java
- barcode reading quality
lastmod: 2026-12-13
linktitle: Ανάκτηση ποσοστού ποιότητας barcode χρησιμοποιώντας Aspose.Barcode Java
og_description: Ανάκτηση ποσοστού ποιότητας barcode με Aspose.Barcode Java. Αυτός
  ο οδηγός σας δείχνει πώς να λαμβάνετε confidence scores, να ορίζετε thresholds και
  να αντιμετωπίζετε κοινά προβλήματα σε εφαρμογές Java.
og_image_alt: Guide to retrieve barcode quality percentage using Aspose.Barcode Java
og_title: Ανάκτηση ποσοστού ποιότητας barcode χρησιμοποιώντας Aspose.Barcode Java
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to retrieve barcode quality percentage in Java with Aspose.Barcode.
    Step‑by‑step guide to assess barcode reading quality using Aspose.Barcode Java.
  headline: Retrieve barcode quality percentage using Aspose.Barcode Java
  type: TechArticle
- questions:
  - answer: It’s the confidence score (0‑100 %) that the library assigns to each decoded
      barcode.
    question: What does “reading quality” mean?
  - answer: Any recent Aspose.Barcode Java release (the sample uses the latest 24.x
      series).
    question: Which library version is required?
  - answer: A temporary license works for testing; a full license is required for
      production.
    question: Do I need a license?
  - answer: Yes – the `DecodeType.ALL_SUPPORTED_TYPES` flag enables every format supported
      by Aspose.Barcode.
    question: Can I read all barcode types?
  - answer: Absolutely – the same confidence algorithm is applied across 1‑D and 2‑D
      symbologies.
    question: Is the quality value reliable for QR codes?
  type: FAQPage
second_title: Aspose.Barcode Java API
tags:
- barcode recognition
- aspose barcode
- java barcode processing
title: Ανάκτηση ποσοστού ποιότητας barcode χρησιμοποιώντας Aspose.Barcode Java
url: /el/java/advanced-settings-and-optimization/getting-barcode-recognition-quality-percent/
weight: 21
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ανάκτηση ποσοστού ποιότητας barcode με Aspose.Barcode Java

## Εισαγωγή

Αν χρειάζεστε **ανάκτηση ποσοστού ποιότητας barcode** σε μια εφαρμογή Java, το **Aspose.Barcode Java** προσφέρει μια ειδική API που επιστρέφει ένα σκορ εμπιστοσύνης για κάθε αποκωδικοποιημένο σύμβολο. Αυτό το σεμινάριο σας καθοδηγεί βήμα προς βήμα για την απόκτηση αυτού του ποσοστού, εξηγεί γιατί το μέτρο είναι σημαντικό για σάρωση επιπέδου παραγωγής και δείχνει πώς να ενσωματώσετε την κλήση στον υπάρχοντα κώδικα. Με το **Aspose.Barcode Java**, μπορείτε να λαμβάνετε αποφάσεις σε πραγματικό χρόνο σχετικά με το αν μια σάρωση είναι αρκετά αξιόπιστη για επεξεργασία downstream, μειώνοντας τις λανθασμένες αναγνώσεις και βελτιώνοντας τη συνολική ακεραιότητα των δεδομένων.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “ποιότητα ανάγνωσης”;** Είναι το σκορ εμπιστοσύνης (0‑100 %) που η βιβλιοθήκη αντιστοιχεί σε κάθε αποκωδικοποιημένο barcode.  
- **Ποια έκδοση της βιβλιοθήκης απαιτείται;** Οποιαδήποτε πρόσφατη έκδοση του Aspose.Barcode Java (το παράδειγμα χρησιμοποιεί τη νεότερη σειρά 24.x).  
- **Χρειάζομαι άδεια;** Μια προσωρινή άδεια λειτουργεί για δοκιμές· απαιτείται πλήρης άδεια για παραγωγή.  
- **Μπορώ να διαβάσω όλους τους τύπους barcode;** Ναι – η σημαία `DecodeType.ALL_SUPPORTED_TYPES` ενεργοποιεί κάθε μορφή που υποστηρίζεται από το Aspose.Barcode.  
- **Είναι αξιόπιστη η τιμή ποιότητας για QR codes;** Απόλυτα – ο ίδιος αλγόριθμος εμπιστοσύνης εφαρμόζεται σε συμβολές 1‑D και 2‑D.

## Τι είναι το Aspose.Barcode Java και πώς αξιολογείτε την ποιότητα ανάγνωσης barcode;
Το Aspose.Barcode Java είναι μια καθαρά‑Java βιβλιοθήκη που δημιουργεί, διαβάζει και αναλύει πάνω από 30 συμβολές barcode. Περιλαμβάνει ένα ενσωματωμένο μέτρο ποιότητας ανάγνωσης που δείχνει πόσο σίγουρα η μηχανή αποκωδικοποίησε ένα σύμβολο. Ανακτάτε αυτό το μέτρο ως ποσοστό, επιτρέποντάς σας να ορίσετε όρια αποδοχής (π.χ., απόρριψη σάρωσης κάτω από 70 %). Αυτό βοηθά σε ταμειακές συναλλαγές, αποθέματα και κινητική λήψη, όπου οι λανθασμένες αναγνώσεις προκαλούν δαπανηρά σφάλματα.

## Γιατί να χρησιμοποιήσετε το Aspose.Barcode Java για την ποιότητα ανάγνωσης barcode;
Η χρήση του Aspose.Barcode Java σας παρέχει ένα αξιόπιστο, cross‑platform μέτρο εμπιστοσύνης χωρίς εγγενείς εξαρτήσεις. Η βιβλιοθήκη επεξεργάζεται εικόνες έως **10 MB σε κάτω από 200 ms** σε έναν τυπικό διακομιστή, υποστηρίζει **30+ τύπους barcode** και επιστρέφει ένα **0‑100 % σκορ ποιότητας** για κάθε barcode. Αυτές οι ποσοτικοποιημένες δυνατότητες σας επιτρέπουν να δημιουργήσετε ντετερμινιστική λογική επικύρωσης, να καταγράψετε τις τάσεις ποιότητας για αναλύσεις και να ζητάτε αυτόματα επανασάρωση όταν η εμπιστοσύνη είναι χαμηλή.

## Προαπαιτούμενα
- **Java Development Kit** – JDK 8 ή νεότερο, με το προτιμώμενο IDE σας (IntelliJ IDEA, Eclipse, VS Code κ.λπ.).  
- **Aspose.Barcode Java library** – κατεβάστε το τελευταίο JAR από την επίσημη ιστοσελίδα: [Aspose.Barcode for Java](https://releases.aspose.com/barcode/java/).  
- **Δειγματική εικόνα barcode** – το σεμινάριο χρησιμοποιεί το `code39Extended.jpg` που βρίσκεται στο φάκελο `BarcodeReader/advanced_features/`.  
- **Έγκυρη άδεια** – για δοκιμές μπορείτε να χρησιμοποιήσετε προσωρινή άδεια· η παραγωγή απαιτεί πλήρη άδεια.

Τώρα που το περιβάλλον είναι έτοιμο, ας εξερευνήσουμε τον κώδικα.

## Εισαγωγή χώρων ονομάτων
`BarCodeReader`, `BarCodeResult` και τα συναφή βοηθητικά εργαλεία βρίσκονται στο πακέτο `com.aspose.barcode`.

Η κλάση `BarCodeReader` είναι ο βασικός σαρωτής του Aspose.Barcode που διαβάζει barcodes από εικόνες. Δέχεται μια διαδρομή εικόνας και έναν τύπο αποκωδικοποίησης, και στη συνέχεια εκθέτει μια συλλογή αντικειμένων `BarCodeResult` που αντιπροσωπεύουν κάθε εντοπισμένο barcode.

## Βήμα 1: ορίστε τη διαδρομή του φακέλου πόρων
Ορίστε το φάκελο που περιέχει τη δειγματική εικόνα. Η `Utils.getDataDir` είναι μια βοηθητική μέθοδος που επιλύει την απόλυτη διαδρομή για το τρέχον έργο.

> **Συμβουλή:** Εάν προτιμάτε να μην χρησιμοποιήσετε το βοηθητικό εργαλείο, μπορείτε να το αντικαταστήσετε με ένα απλό `String imagePath = "C:/path/to/your/image.jpg";`.

## Βήμα 2: αρχικοποιήστε το αντικείμενο BarCodeReader
`BarCodeReader` δημιουργεί μια συνεδρία σάρωσης για μια δεδομένη εικόνα και ρυθμίσεις αποκωδικοποίησης.

Με τη μεταβίβαση του `DecodeType.ALL_SUPPORTED_TYPES` δίνετε στην μηχανή την εντολή να ψάξει για κάθε μορφή που γνωρίζει, εξασφαλίζοντας ότι δεν θα παραλειφθεί κανένα barcode.

## Βήμα 3: διαβάστε τα barcodes και ανακτήστε το ποσοστό ποιότητας
`BarCodeResult` περιέχει το αποκωδικοποιημένο κείμενο και τις μετρικές ποιότητας για ένα barcode.

Η μέθοδος `getReadingQuality()` επιστρέφει το σκορ εμπιστοσύνης ως ποσοστό (ένα `double` μεταξύ 0 και 100). Φορτώστε την εικόνα σας με `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, καλέστε `readBarCodes()`, και στη συνέχεια επαναλάβετε για κάθε `BarCodeResult` και καλέστε `getReadingQuality()`. Η μέθοδος επιστρέφει ένα double μεταξύ 0 και 100 που αντιπροσωπεύει την εμπιστοσύνη. Αξιολογώντας αυτήν την τιμή μπορείτε να ορίσετε όρια αποδοχής, να καταγράψετε μετρικές ή να προτρέψετε τους χρήστες να επανασκανάρουν όταν η ποιότητα είναι χαμηλή, εξασφαλίζοντας αξιόπιστη επεξεργασία δεδομένων.

**Τι συμβαίνει εδώ;**
- `readBarCodes()` επιστρέφει μια συλλογή αντικειμένων `BarCodeResult`, ένα για κάθε βρεθέν barcode.  
- `getReadingQuality()` παρέχει ένα `double` μεταξύ `0` και `100`, που αντιπροσωπεύει το επίπεδο εμπιστοσύνης.  
- Μπορείτε να χρησιμοποιήσετε αυτήν την τιμή για να αποφασίσετε αν η σάρωση είναι αποδεκτή ή αν χρειάζεται να προτρέψετε τον χρήστη για άλλη προσπάθεια.

## Τι είναι το μέτρο ποιότητας ανάγνωσης;
Το μέτρο ποιότητας ανάγνωσης είναι ένα ποσοστό εμπιστοσύνης (0‑100 %) που υπολογίζεται από τη μηχανή Aspose.Barcode βάσει της καθαρότητας της εικόνας, της αντίθεσης του barcode και της επιτυχίας αποκωδικοποίησης. Μια υψηλότερη τιμή σημαίνει ότι η μηχανή είναι πιο σίγουρη ότι τα αποκωδικοποιημένα δεδομένα ταιριάζουν με το πραγματικό σύμβολο.

## Πώς να ανακτήσετε το ποσοστό ποιότητας ανάγνωσης barcode;
Φορτώστε την εικόνα σας με `new BarCodeReader(imagePath, DecodeType.ALL_SUPPORTED_TYPES)`, καλέστε `readBarCodes()`, και στη συνέχεια επαναλάβετε για κάθε `BarCodeResult` και καλέστε `getReadingQuality()`. Η μέθοδος επιστρέφει ένα double μεταξύ 0 και 100 που αντιπροσωπεύει την εμπιστοσύνη. Αξιολογώντας αυτήν την τιμή μπορείτε να ορίσετε όρια αποδοχής, να καταγράψετε μετρικές ή να προτρέψετε τους χρήστες να επανασκανάρουν όταν η ποιότητα είναι χαμηλή, εξασφαλίζοντας αξιόπιστη επεξεργασία δεδομένων.

## Πραγματικές περιπτώσεις χρήσης
- **Συστήματα λιανικής πώλησης (POS)** – απόρριψη σάρωσης εάν η ποιότητα είναι κάτω από 80 % για αποφυγή σφαλμάτων αναζήτησης τιμής.  
- **Αυτοματοποίηση αποθήκης** – καταγραφή σκορ ποιότητας για κάθε ετικέτα παλέτας· χαμηλά σκορ ενεργοποιούν διαδικασία χειροκίνητης επαλήθευσης.  
- **Κινητική λήψη δεδομένων** – εμφάνιση πράσινου τικ για σάρωσες πάνω από 90 % και κόκκινης προειδοποίησης για σάρωσες κάτω από 60 %, βελτιώνοντας την εμπειρία χρήστη.  
- **Αρχειοθέτηση εγγράφων** – αποθήκευση του σκορ ποιότητας μαζί με τα εξαγόμενα δεδομένα για δυνατότητα μελλοντικών ελέγχων.

## Σκέψεις απόδοσης
Το Aspose.Barcode Java επεξεργάζεται εικόνες με τρόπο ροής, πράγμα που σημαίνει ότι **δεν** φορτώνει ολόκληρο το αρχείο στη μνήμη για τις περισσότερες μορφές. Αυτό επιτρέπει τη διαχείριση εικόνων πολλαπλών megabyte σε μέτριο υλικό. Τα εμπειρικά benchmarks δείχνουν:

- 5 MB PNG εικόνα → 120 ms μέσος χρόνος αποκωδικοποίησης.  
- 10 MB JPEG εικόνα → 185 ms μέσος χρόνος αποκωδικοποίησης.  
- 30 MB TIFF εικόνα (πολλών σελίδων) → 540 ms μέσος χρόνος αποκωδικοποίησης ανά σελίδα.

Εάν χρειάζεται να επεξεργαστείτε ροές υψηλού όγκου, σκεφτείτε την επαναχρησιμοποίηση ενός μοναδικού αντικειμένου `BarCodeReader` σε πολλαπλές εικόνες για μείωση του κόστους δημιουργίας αντικειμένων.

## Συνηθισμένα προβλήματα και λύσεις

| Πρόβλημα | Αιτία | Διόρθωση |
|----------|-------|----------|
| **Η ποιότητα είναι πάντα 0** | Η εικόνα είναι χαμηλής ανάλυσης ή πολύ θολή. | Χρησιμοποιήστε πηγή υψηλότερης ανάλυσης ή εφαρμόστε προεπεξεργασία εικόνας (π.χ., ενίσχυση ευκρίνειας). |
| **Δεν εντοπίστηκαν barcodes** | Λάθος σημαία `DecodeType`. | Βεβαιωθείτε ότι χρησιμοποιείτε `DecodeType.ALL_SUPPORTED_TYPES` ή καθορίστε τον ακριβή τύπο που αναμένετε. |
| **Εξαίρεση στο `Utils.getDataDir`** | Η δομή του έργου διαφέρει από το παράδειγμα. | Αντικαταστήστε την κλήση του βοηθητικού με μια σκληρά κωδικοποιημένη απόλυτη διαδρομή ή μια σχετική διαδρομή που ταιριάζει με τη διάταξή σας. |
| **Απροσδόκητη χαμηλή εμπιστοσύνη για QR codes** | Ο QR code είναι τυπωμένος σε γυαλιστό χαρτί που προκαλεί αντανακλάσεις. | Καταγράψτε την εικόνα με διαχυτικό φωτισμό ή εφαρμόστε φίλτρο ενίσχυσης αντίθεσης πριν την αποκωδικοποίηση. |
| **Σφάλματα έλλειψης μνήμης σε τεράστιες TIFF** | Η βιβλιοθήκη προσπαθεί να φορτώσει όλες τις σελίδες ταυτόχρονα. | Ενεργοποιήστε `BarCodeReader.setReadMultipleBarcodes(true)` και επεξεργαστείτε τις σελίδες διαδοχικά. |

## Συχνές ερωτήσεις

**Ε1: Είναι το Aspose.Barcode συμβατό με όλους τους τύπους barcode;**  
Α1: Το Aspose.Barcode υποστηρίζει μια ευρεία γκάμα συμβολών barcode, συμπεριλαμβανομένων των 1‑D (Code‑39, Code‑128, UPC) και 2‑D (QR, DataMatrix, PDF417) προτύπων.

**Ε2: Μπορώ να χρησιμοποιήσω το Aspose.Barcode για εμπορικούς σκοπούς;**  
Α2: Ναι, μπορείτε να χρησιμοποιήσετε το Aspose.Barcode τόσο σε προσωπικά όσο και σε εμπορικά έργα. Οι λεπτομέρειες αδειοδότησης είναι διαθέσιμες [εδώ](https://purchase.aspose.com/buy).

**Ε3: Πώς μπορώ να αποκτήσω προσωρινή άδεια για δοκιμαστικούς σκοπούς;**  
Α3: Αποκτήστε μια προσωρινή άδεια από το portal Aspose [εδώ](https://purchase.aspose.com/temporary-license/).

**Ε4: Πού μπορώ να βρω πρόσθετη υποστήριξη και συζητήσεις της κοινότητας;**  
Α4: Επισκεφθείτε το [φόρουμ Aspose.Barcode](https://forum.aspose.com/c/barcode/13) για υποστήριξη από την κοινότητα και επίσημη βοήθεια.

**Ε5: Υπάρχουν παραδείγματα κώδικα διαθέσιμα στην τεκμηρίωση;**  
Α5: Ναι, εκτενή παραδείγματα κώδικα παρέχονται στην επίσημη τεκμηρίωση [εδώ](https://reference.aspose.com/barcode/java/).

## Συμπέρασμα

Με τη χρήση του **Aspose.Barcode Java**, μπορείτε εύκολα να ανακτήσετε το **ποσοστό ποιότητας ανάγνωσης barcode** για οποιοδήποτε σκαναρισμένο σύμβολο. Αυτό το μέτρο σας δίνει τη δυνατότητα να δημιουργήσετε πιο έξυπνη λογική επικύρωσης, να βελτιώσετε την εμπειρία χρήστη και να διατηρήσετε υψηλή ακεραιότητα δεδομένων στις εφαρμογές Java. Πειραματιστείτε με διαφορετικά όρια ποιότητας, καταγράψτε τα σκορ για αναλύσεις και ενσωματώστε το API στις υπάρχουσες γραμμές σάρωσης για να επιτύχετε αξιόπιστη, έτοιμη για παραγωγή επεξεργασία barcode.

---

**Last Updated:** 2026-12-13  
**Tested With:** Aspose.Barcode Java 24.11  
**Author:** Aspose  

## Σχετικά σεμινάρια

- [Ανάγνωση Barcode από Εικόνα – Κατακτώντας την Εξαγωγή Περιοχής Barcode σε Java με Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/extracting-barcode-region-information/)
- [Ανίχνευση Προσανατολισμού Barcode σε Java με Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/configuring-barcode-orientation/)
- [Πώς να διαβάσετε 1D barcodes σε Java χρησιμοποιώντας το Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/getting-all-possible-1d-barcodes-image/)

```java
import com.aspose.barcode.barcoderecognition.BarCodeReader;
import com.aspose.barcode.barcoderecognition.BarCodeResult;
```

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GetBarCodeRecognitionQualityInPercent.class)
        + "BarcodeReader/advanced_features/";
```

```java
// Initialize the BarCodeReader object
BarCodeReader reader = new BarCodeReader(dataDir + "code39Extended.jpg",
        com.aspose.barcode.barcoderecognition.DecodeType.ALL_SUPPORTED_TYPES);
```

```java
// Call the read method
for (BarCodeResult result : reader.readBarCodes()) {
    System.out.println(result.getCodeText() + " Type: " + result.getCodeType());
    double percent = result.getReadingQuality();
    System.out.println("Percent: " + percent);
}
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}