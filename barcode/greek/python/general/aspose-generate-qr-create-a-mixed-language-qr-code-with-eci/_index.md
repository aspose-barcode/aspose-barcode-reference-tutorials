---
category: general
date: 2026-12-03
description: Η Aspose δημιουργεί κώδικα QR με υποστήριξη ECI σε Python – μάθετε πώς
  να προσθέσετε ECI και να δημιουργήσετε έναν QR barcode από συμβολοσειρά που περιέχει
  κείμενο πολλαπλών γλωσσών.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: el
lastmod: 2026-12-03
og_description: Η Aspose δημιουργεί κώδικα QR με ECI σε Python. Αυτός ο οδηγός δείχνει
  πώς να προσθέσετε ECI, να δημιουργήσετε ένα QR barcode από συμβολοσειρά και να διαχειριστείτε
  δεδομένα μικτής γλώσσας.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose δημιουργεί QR – QR μικτής γλώσσας με ECI σε Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose generate QR: δημιουργία QR κώδικα μικτής γλώσσας με ECI σε Python'
url: /el/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: δημιουργία κώδικα QR μικτής γλώσσας με ECI σε Python

Αν χρειάζεστε **aspose generate qr** εικόνες που περιέχουν περισσότερες από μία γλώσσες, αυτός ο οδηγός σας δείχνει πώς να το κάνετε με λίγες γραμμές κώδικα Python. Θα μάθετε πώς να προσθέτετε τμήματα ECI (Extended Channel Identifier), να συνδυάζετε απλό και κωδικοποιημένο κείμενο, και τελικά να παράγετε ένα QR barcode από συμβολοσειρά που εμφανίζει τόσο αγγλικούς όσο και ρωσικούς χαρακτήρες.

Η δημιουργία QR code με δεδομένα μικτής γλώσσας είναι συχνή απαίτηση για διεθνείς ετικέτες αποστολής, πολυγλωσσικό υλικό μάρκετινγκ ή οποιαδήποτε εφαρμογή που πρέπει να ενσωματώσει κείμενο Unicode σε ένα μόνο σύμβολο. Στο τέλος αυτού του tutorial θα έχετε ένα πλήρως λειτουργικό script που δημιουργεί QR code με υποστήριξη ECI, και θα κατανοήσετε γιατί κάθε βήμα είναι σημαντικό.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- Python 3.8 ή νεότερη έκδοση εγκατεστημένη.
- Ένα ενεργό **Aspose.BarCode for Python via .NET** license (η δωρεάν αξιολόγηση λειτουργεί για εκμάθηση).
- `pip install aspose.barcode` να εκτελεστεί στο εικονικό σας περιβάλλον.
- Βασική εξοικείωση με τα πρότυπα QR code (προαιρετικό αλλά χρήσιμο).

> **Συμβουλή επαγγελματία:** Διατηρήστε την έκδοση Aspose ενημερωμένη· η τελευταία έκδοση (από Δεκέμβριο 2026) περιλαμβάνει διορθώσεις σφαλμάτων για τη διαχείριση ECI.

## Βήμα 1: Εισαγωγή των απαιτούμενων namespaces της Aspose

Το πρώτο που κάνετε όταν **aspose generate qr** είναι να εισάγετε τις κλάσεις δημιουργίας barcode. Η εισαγωγή μόνο των απαραίτητων κρατά το script ελαφρύ.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` παρέχει την κλάση `BarcodeGenerator` που πραγματικά αποδίδει το σύμβολο.
- `ExtCodetextBuilder` σας επιτρέπει να δημιουργήσετε τμήματα **qr code with eci**, που είναι απαραίτητα για δεδομένα μικτής γλώσσας.

## Βήμα 2: Δημιουργία του επεκταμένου codetext

Ένα **qr barcode from string** μπορεί να περιέχει απλό κείμενο, κείμενο κωδικοποιημένο με ECI ή συνδυασμό και των δύο. Η `ExtCodetextBuilder` αφαιρεί την πολύπλοκη σύνταξη που απαιτεί το πρότυπο QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Γιατί να χρησιμοποιήσετε `add_eci_codetext`;

Το βήμα **how to add eci** είναι κρίσιμο επειδή τα QR code προεπιλεγμένα χρησιμοποιούν κωδικοποίηση ISO‑8859‑1. Καθορίζοντας ECI 26 λέτε στον αποκωδικοποιητή ότι τα επόμενα bytes είναι UTF‑8, επιτρέποντας την σωστή ερμηνεία χαρακτήρων όπως “Привет”. Η παράλειψη αυτού του βήματος θα είχε ως αποτέλεσμα κατεστραμμένο κείμενο στα περισσότερα scanners.

## Βήμα 3: Ανάκτηση του συνδυασμένου επεκταμένου codetext

Μόλις ο builder έχει και τα απλά και τα ECI τμήματα, εξάγετε μια ενιαία συμβολοσειρά που μπορεί να καταναλώσει ο γεννήτορας.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Η εκτυπωμένη τιμή μοιάζει με:

```
Extended codetext: HELLO[ECI26] – Привет
```

Το τμήμα σε αγκύλες είναι η εσωτερική αναπαράσταση του τμήματος ECI· δεν χρειάζεται ποτέ ξανά να το χειριστείτε χειροκίνητα.

## Βήμα 4: Δημιουργία του QR barcode χρησιμοποιώντας Aspose

Τώρα που έχετε το **qr barcode from string**, περάστε το στο `BarcodeGenerator`. Καθορίζετε επίσης τον τύπο κωδικοποίησης (`QR`) και προαιρετικά τις διαστάσεις εικόνας ή το επίπεδο διόρθωσης σφαλμάτων.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Τι κάνει ο κώδικας

- `EncodeTypes.QR` λέει στην Aspose να χρησιμοποιήσει τη συμβολική QR.
- `error_correction = H` μεγιστοποιεί την εφεδρεία, κάτι που είναι χρήσιμο όταν το QR περιέχει πολυγλωσσικά δεδομένα.
- Η μέθοδος `save` γράφει ένα αρχείο PNG που μπορείτε να ανοίξετε με οποιονδήποτε προβολέα εικόνων.

## Βήμα 5: Επαλήθευση του αποτελέσματος

Ανοίξτε το `qr_extended.png` με έναν σαρωτή smartphone ή έναν online QR decoder που υποστηρίζει ECI (π.χ., η online demo του ZXing). Θα πρέπει να δείτε:

```
HELLO – Привет
```

Τanto η αγγλική λέξη **HELLO** όσο και η ρωσική χαιρετισμός **Привет** εμφανίζονται σωστά, επιβεβαιώνοντας ότι το **qr code with eci** δημιουργήθηκε επιτυχώς.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

| Πρόβλημα | Αιτία | Διόρθωση |
|----------|-------|----------|
| Κατεστραμμένο ρωσικό κείμενο | Λείπει ή είναι λανθασμένη τιμή ECI | Χρησιμοποιήστε `add_eci_codetext(26, ...)` για UTF‑8 |
| Ο σαρωτής δεν μπορεί να διαβάσει τον κώδικα | Χαμηλό επίπεδο διόρθωσης σφαλμάτων | Ορίστε `error_correction` σε `Q` ή `H` |
| Το αρχείο δεν αποθηκεύτηκε | Ο φάκελος δεν υπάρχει | Δημιουργήστε τον προορισμό (`os.makedirs("output", exist_ok=True)`) πριν αποθηκεύσετε |
| Σφάλμα εισαγωγής Aspose | Λανθασμένη έκδοση πακέτου | Αναβαθμίστε με `pip install --upgrade aspose.barcode` |

## Επέκταση του παραδείγματος

Μπορείτε να προσθέσετε περισσότερα τμήματα γλώσσας καλώντας επανειλημμένα το `add_eci_codetext`:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Κάθε κλήση προσθέτει ένα ακόμη τμήμα ECI, επιτρέποντάς σας να δημιουργήσετε ένα πραγματικά **mixed language qr** που περιέχει αγγλικά, ρωσικά, ιαπωνικά και κινέζικα σε ένα μόνο σύμβολο.

## Πλήρες script για γρήγορη αντιγραφή‑επικόλληση

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Εκτελέστε το script με `python generate_qr.py`. Η εικόνα εξόδου θα βρίσκεται στον φάκελο `output`.

## Συμπέρασμα

Τώρα ξέρετε πώς να **aspose generate qr** κώδικες που συνδυάζουν απλά και ECI‑κωδικοποιημένα τμήματα, επιτρέποντας ένα **qr barcode from string** που περιέχει περιεχόμενο μικτής γλώσσας. Χρησιμοποιώντας το `ExtCodetextBuilder` και τη μέθοδο `add_eci_codetext`, μπορείτε αξιόπιστα να δημιουργήσετε ένα **qr code with eci** για οποιοδήποτε κείμενο Unicode χρειάζεστε.

Στη συνέχεια, εξερευνήστε άλλες δυνατότητες της Aspose όπως προσαρμοσμένα χρώματα, ενσωμάτωση λογότυπου ή μαζική δημιουργία QR code από δεδομένα CSV. Αυτά τα θέματα επεκτείνουν φυσικά τις έννοιες που καλύφθηκαν εδώ και σας επιτρέπουν να χτίσετε αξιόπιστες, πολυγλωσσικές λύσεις barcode για παραγωγικά περιβάλλοντα.

---


## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικούς τομείς που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να δημιουργήσετε εικόνα QR Code σε Python με Aspose.Barcode – Πλήρης Οδηγός](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [χρήση extcodetextbuilder aspose: Δημιουργία QR Codes με Μικτό κείμενο ECI](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Πώς να δημιουργήσετε barcode με ECI χρησιμοποιώντας Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}