---
date: '2026-12-21'
description: Μάθετε πώς να προσθέσετε υδατογράφημα στα διαγράμματά σας χρησιμοποιώντας
  το GroupDocs.Watermark για Java. Αυτός ο οδηγός καλύπτει τη ρύθμιση, την υλοποίηση
  και τις πρακτικές εφαρμογές.
keywords:
- text watermarks in Java
- add text watermark to diagram
- GroupDocs Watermark for Java setup
- how to add watermark
- apply text watermark
lastmod: '2026-12-21'
og_description: Μάθετε πώς να προσθέσετε υδατογράφημα σε διαγράμματα χρησιμοποιώντας
  το GroupDocs.Watermark για Java. Ακολουθήστε οδηγίες βήμα‑βήμα, αποσπάσματα κώδικα
  και βέλτιστες πρακτικές.
og_image_alt: Guide showing Java code that adds a text watermark to a diagram with
  GroupDocs.Watermark
og_title: Πώς να προσθέσετε υδατογράφημα με το GroupDocs.Watermark σε Java
schemas:
- author: GroupDocs
  dateModified: '2026-12-21'
  description: Learn how to add watermark to your diagrams using GroupDocs.Watermark
    for Java. This guide covers setup, implementation, and practical applications.
  headline: How to add watermark with GroupDocs.Watermark in Java
  type: TechArticle
- description: Learn how to add watermark to your diagrams using GroupDocs.Watermark
    for Java. This guide covers setup, implementation, and practical applications.
  name: How to add watermark with GroupDocs.Watermark in Java
  steps:
  - name: load your diagram
    text: The `DiagramLoadOptions` class tells the SDK how to interpret the source
      file. It defines format‑specific settings such as page size handling and whether
      to preserve original metadata. Here, `inputFilePath` points to the diagram you
      want to protect (e.g., `/files/architecture.vdx`).
  - name: initialise the text watermark
    text: '`TextWatermark` encapsulates the visible text, font, color, and rotation
      you desire. You can also set opacity and background fill to ensure readability.
      You can change `fontFamily`, `fontSize`, `color`, and `rotationAngle` to match
      your branding guidelines.'
  - name: apply the watermark to the diagram
    text: The `Watermarker` object orchestrates the insertion. By targeting `PageBackground`,
      the watermark sits behind existing shapes, preserving readability. This call
      adds the watermark to **every page** of the diagram. To target specific pages,
      adjust the `PageNumber` collection accordingly.
  - name: save and close
    text: Persist the changes and release resources. Closing the `Watermarker` frees
      native memory and ensures the output file is written correctly. After saving,
      the output file contains the embedded text watermark and can be shared safely.
  type: HowTo
- questions:
  - answer: Yes, it supports over 70 formats, including PDF, DOCX, PPTX, and common
      image types.
    question: Can GroupDocs.Watermark handle other file types besides diagrams?
  - answer: No hard limit, but adding more than 20 watermarks may increase processing
      time proportionally.
    question: Is there a limit to the number of watermarks per document?
  - answer: Use the `Watermarker.search()` method to locate existing watermarks and
      call `remove()` on each result.
    question: How do I remove a watermark that was added programmatically?
  - answer: Absolutely—set the `pages` collection on the `WatermarkOptions` object
      to the desired page numbers.
    question: Can I apply a watermark to only selected pages?
  - answer: Verify that you targeted the correct `PageSide` (background vs. foreground)
      and that the font color contrasts with the page background.
    question: What should I do if the watermark does not appear after saving?
  type: FAQPage
tags:
- watermark diagrams
- GroupDocs.Watermark
- Java document security
title: Πώς να προσθέσετε υδατογράφημα με το GroupDocs.Watermark σε Java
type: docs
url: /el/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/
weight: 1
---

# Πώς να προσθέσετε υδατογράφημα με το GroupDocs.Watermark σε Java

Σε σύγχρονα λογισμικά έργα, η προστασία της πνευματικής ιδιοκτησίας είναι κορυφαία προτεραιότητα. **Πώς να προσθέσετε υδατογράφημα** σε διαγράμματα εξασφαλίζει ότι τα σχέδιά σας παραμένουν αναγνωρίσιμα, αποθαρρύνει την μη εξουσιοδοτημένη επαναχρήση και ενισχύει την παρουσία της μάρκας. Αυτό το σεμινάριο σας καθοδηγεί μέσα από τη διαδικασία – από τη ρύθμιση του περιβάλλοντος έως την εφαρμογή ενός προσαρμόσιμου κειμενικού υδατογραφήματος – χρησιμοποιώντας το GroupDocs.Watermark για Java.

## Σύντομες απαντήσεις
- **Ποιο είναι το πρώτο βήμα;** Προσθέστε το GroupDocs.Watermark στο Maven project σας.  
- **Ποια κλάση φορτώνει ένα διάγραμμα;** `DiagramLoadOptions`.  
- **Πόσες γραμμές κώδικα απαιτούνται για την εφαρμογή υδατογραφήματος;** Μόνο τρεις σύντομες δηλώσεις μετά τη φόρτωση του αρχείου.  
- **Μπορώ να ελέγξω το χρώμα και την περιστροφή;** Ναι, το API `TextWatermark` σας επιτρέπει να ορίσετε τη γραμματοσειρά, το χρώμα, την αδιαφάνεια και τη γωνία.  
- **Απαιτείται άδεια για παραγωγή;** Συνιστάται μόνιμη άδεια· μια προσωρινή δοκιμή λειτουργεί για αξιολόγηση.

## Τι είναι η προσθήκη υδατογραφήματος;
*How to add watermark* αναφέρεται στη προγραμματιστική διαδικασία ενσωμάτωσης ορατού κειμένου σε μια σελίδα εγγράφου ώστε η σήμανση να παραμένει σε αντίγραφα και εκτυπώσεις. Χρησιμοποιώντας το GroupDocs.Watermark, μπορείτε να το κάνετε αυτό σε Java με λίγες κλήσεις API. Το υδατογράφημα γίνεται μέρος της δομής του αρχείου, καθιστώντας δύσκολη την αφαίρεσή του χωρίς να αφήνει υπολείμματα, και παραμένει ορατό τόσο σε ψηφιακές όσο και σε εκτυπωμένες εκδόσεις.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Watermark για Java;
Το GroupDocs.Watermark υποστηρίζει **πάνω από 70 μορφές εισόδου και εξόδου**, συμπεριλαμβανομένων των VDX, VSDX, SVG και δημοφιλών τύπων εικόνων. Μπορεί να επεξεργαστεί διαγράμματα πολλών εκατοντάδων σελίδων χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, παρέχοντας **ταχύτητα έως 30 % πιο γρήγορη** σε σύγκριση με τις χειροκίνητες τεχνικές επικάλυψης εικόνας. Επιπλέον, η βιβλιοθήκη προσφέρει λεπτομερή έλεγχο της εμφάνισης του υδατογραφήματος, επεξεργασία σε παρτίδες και διαλειτουργικότητα μεταξύ πλατφορμών, καθιστώντας την ιδανική για έργα επιχειρηματικού μεγέθους.

## Προαπαιτούμενα
- Java Development Kit (JDK) 8 ή νεότερο.  
- Ένα IDE όπως το IntelliJ IDEA ή το Eclipse.  
- Βασική εξοικείωση με τη σύνταξη Java και τη διαχείριση εξαρτήσεων Maven.

### Απαιτούμενες βιβλιοθήκες και εξαρτήσεις
Προσθέστε το Maven artifact του GroupDocs.Watermark στο `pom.xml` σας:

```xml
<repositories>
   <repository>
      <id>repository.groupdocs.com</id>
      <name>GroupDocs Repository</name>
      <url>https://releases.groupdocs.com/watermark/java/</url>
   </repository>
</repositories>

<dependencies>
   <dependency>
      <groupId>com.groupdocs</groupId>
      <artifactId>groupdocs-watermark</artifactId>
      <version>24.11</version>
   </dependency>
</dependencies>
```

Αν προτιμάτε χειροκίνητη λήψη, κατεβάστε τα δυαδικά αρχεία από τη σελίδα επίσημης έκδοσης [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/) και προσθέστε τα στο classpath του έργου σας.

### Απόκτηση άδειας
Ξεκινήστε με μια δωρεάν δοκιμή κατεβάζοντας ένα προσωρινό κλειδί από [GroupDocs.Trial Licensing](https://purchase.groupdocs.com/temporary-license/). Για χρήση σε παραγωγή, αγοράστε πλήρη άδεια και φορτώστε την όπως φαίνεται παρακάτω:

```java
License license = new License();
license.setLicense("path/to/license/file");
```

## Πώς να προσθέσετε υδατογράφημα σε σελίδες διαγράμματος;
Φορτώστε το διάγραμμα σας, δημιουργήστε ένα κειμενικό υδατογράφημα και εφαρμόστε το—όλα σε τρία απλά βήματα. Αυτή η συνοπτική ροή εργασίας σας επιτρέπει να προστατεύσετε ένα μόνο αρχείο ή να ενσωματώσετε την προσθήκη υδατογραφήματος σε αυτοματοποιημένες γραμμές παραγωγής που διαχειρίζονται δεκάδες ή εκατοντάδες διαγράμματα καθημερινά.

### Βήμα 1: φορτώστε το διάγραμμα σας
Η κλάση `DiagramLoadOptions` ενημερώνει το SDK πώς να ερμηνεύσει το αρχείο προέλευσης. Ορίζει ρυθμίσεις ειδικές για τη μορφή, όπως η διαχείριση του μεγέθους σελίδας και αν θα διατηρηθούν τα αρχικά μεταδεδομένα.

```java
String inputFilePath = "YOUR_DOCUMENT_DIRECTORY/diagram.vsdx";
Watermarker watermarker = new Watermarker(inputFilePath, new DiagramLoadOptions());
```

Εδώ, το `inputFilePath` δείχνει στο διάγραμμα που θέλετε να προστατεύσετε (π.χ., `/files/architecture.vdx`).

### Βήμα 2: αρχικοποιήστε το κειμενικό υδατογράφημα
Το `TextWatermark` περιλαμβάνει το ορατό κείμενο, τη γραμματοσειρά, το χρώμα και την περιστροφή που επιθυμείτε. Μπορείτε επίσης να ορίσετε την αδιαφάνεια και το γέμισμα του φόντου για να εξασφαλίσετε την αναγνωσιμότητα.

```java
TextWatermark textWatermark = new TextWatermark("Test watermark", new Font("Arial", 36));
textWatermark.setColor(Color.getBlue());
textWatermark.setBackground(false);
textWatermark.setRotationAngle(-45);
```

Μπορείτε να αλλάξετε τα `fontFamily`, `fontSize`, `color` και `rotationAngle` ώστε να ταιριάζουν με τις οδηγίες της εταιρικής σας ταυτότητας.

### Βήμα 3: εφαρμόστε το υδατογράφημα στο διάγραμμα
Το αντικείμενο `Watermarker` οργανώνει την εισαγωγή. Στοχεύοντας στο `PageBackground`, το υδατογράφημα τοποθετείται πίσω από τα υπάρχοντα σχήματα, διατηρώντας την αναγνωσιμότητα.

```java
DiagramShapeWatermarkOptions options = new DiagramShapeWatermarkOptions();
options.setPlacement(DiagramWatermarkPlacementType.Background);
watermarker.add(textWatermark, options);
```

Αυτή η κλήση προσθέτει το υδατογράφημα σε **κάθε σελίδα** του διαγράμματος. Για να στοχεύσετε συγκεκριμένες σελίδες, προσαρμόστε τη συλλογή `PageNumber` αναλόγως.

### Βήμα 4: αποθηκεύστε και κλείστε
Διατηρήστε τις αλλαγές και ελευθερώστε τους πόρους. Το κλείσιμο του `Watermarker` ελευθερώνει τη φυσική μνήμη και εξασφαλίζει ότι το αρχείο εξόδου γράφεται σωστά.

```java
String outputFilePath = "YOUR_OUTPUT_DIRECTORY/watermarked_diagram.vsdx";
watermarker.save(outputFilePath);
watermarker.close();
```

Μετά την αποθήκευση, το αρχείο εξόδου περιέχει το ενσωματωμένο κειμενικό υδατογράφημα και μπορεί να κοινοποιηθεί με ασφάλεια.

## Συνηθισμένα προβλήματα και αντιμετώπιση
- **Σφάλματα διαδρομής αρχείου** – Επαληθεύστε ότι η διαδρομή είναι απόλυτη ή σωστά σχετική με τον τρέχοντα φάκελο εργασίας.  
- **Ασυμφωνίες έκδοσης** – Βεβαιωθείτε ότι χρησιμοποιείτε το GroupDocs.Watermark 24.5 ή νεότερο· παλαιότερες εκδόσεις μπορεί να μην περιέχουν το `DiagramLoadOptions`.  
- **Η αδιαφάνεια δεν είναι ορατή** – Αυξήστε την τιμή `opacity` (εύρος 0‑1) εάν το υδατογράφημα ενσωματώνεται πολύ με ανοιχτά φόντα.

## Πρακτικές εφαρμογές
1. **Ασφαλή περιουσιακά στοιχεία σχεδίασης** – Αποτρέψτε τους ανταγωνιστές από την επαναχρησιμοποίηση ιδιόκτητων διαγραμμάτων ροής.  
2. **Ενίσχυση της μάρκας** – Ενσωματώστε το όνομα ή το λογότυπο της εταιρείας σε όλα τα εξαγόμενα διαγράμματα.  
3. **Παρακολούθηση συνεργασίας** – Προσθέστε τα αρχικά του χρήστη ή χρονικές σημάνσεις για να υποδείξετε ποιος επεξεργάστηκε κάθε έκδοση.

## Σκέψεις απόδοσης
- Απελευθερώστε άμεσα το αντικείμενο `Watermarker` για να ελευθερώσετε φυσικούς πόρους.  
- Κρατήστε το κείμενο του υδατογραφήματος σύντομο· μεγάλες συμβολοσειρές αυξάνουν τον χρόνο απόδοσης έως 15 %.  
- Δοκιμάστε σε αντιπροσωπευτικό δείγμα πριν επεξεργαστείτε χιλιάδες αρχεία σε παρτίδες.

## Πόροι
- **Τεκμηρίωση** – Αναλυτικοί οδηγοί χρήσης και λεπτομέρειες API διατίθενται στην επίσημη [Documentation](https://docs.groupdocs.com/watermark/java/).  
- **Αναφορά API** – Περιηγηθείτε στην πλήρη λίστα μεθόδων και στην ιεραρχία κλάσεων στο [API Reference](https://reference.groupdocs.com/watermark/java).  
- **Λήψη της τελευταίας έκδοσης** – Κατεβάστε την πιο πρόσφατη έκδοση της βιβλιοθήκης από τη σελίδα [Download Latest Version](https://releases.groupdocs.com/watermark/java/).  
- **Αποθετήριο GitHub** – Δείτε τον πηγαίο κώδικα, αναφέρετε προβλήματα και συνεισφέρετε μέσω του [GitHub Repository](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java).  
- **Δωρεάν Φόρουμ Υποστήριξης** – Κάντε ερωτήσεις και μοιραστείτε λύσεις στο [Free Support Forum](https://forum.groupdocs.com/c/watermark/10).

## Συμπέρασμα
Τώρα γνωρίζετε **πώς να προσθέσετε υδατογράφημα** σε σελίδες διαγράμματος χρησιμοποιώντας το GroupDocs.Watermark για Java. Αυτή η προσέγγιση σας παρέχει λεπτομερή έλεγχο της εμφάνισης, υποστηρίζει ευρύ φάσμα μορφών διαγράμματος και κλιμακώνεται αποδοτικά για μεγάλα φορτία εργασίας.

### Επόμενα βήματα
- Εξερευνήστε υδατογραφήματα βασισμένα σε εικόνες για οπτική ενίσχυση της μάρκας.  
- Συνδυάστε κειμενικά και εικόνα υδατογραφήματα για πολυεπίπεδη ασφάλεια.  
- Ενσωματώστε τη ροή εργασίας σε pipelines CI/CD για αυτόματη προστασία των παραγόμενων διαγραμμάτων.

## Συχνές ερωτήσεις

**Ε: Μπορεί το GroupDocs.Watermark να διαχειριστεί άλλους τύπους αρχείων εκτός από διαγράμματα;**  
Α: Ναι, υποστηρίζει πάνω από 70 μορφές, συμπεριλαμβανομένων PDF, DOCX, PPTX και κοινών τύπων εικόνων.

**Ε: Υπάρχει όριο στον αριθμό των υδατογραφημάτων ανά έγγραφο;**  
Α: Δεν υπάρχει σκληρό όριο, αλλά η προσθήκη περισσότερων από 20 υδατογραφήματα μπορεί να αυξήσει τον χρόνο επεξεργασίας αναλογικά.

**Ε: Πώς αφαιρώ ένα υδατογράφημα που προστέθηκε προγραμματιστικά;**  
Α: Χρησιμοποιήστε τη μέθοδο `Watermarker.search()` για να εντοπίσετε υπάρχοντα υδατογραφήματα και καλέστε `remove()` σε κάθε αποτέλεσμα.

**Ε: Μπορώ να εφαρμόσω υδατογράφημα μόνο σε επιλεγμένες σελίδες;**  
Α: Απόλυτα—ορίστε τη συλλογή `pages` στο αντικείμενο `WatermarkOptions` με τους επιθυμητούς αριθμούς σελίδων.

**Ε: Τι πρέπει να κάνω αν το υδατογράφημα δεν εμφανίζεται μετά την αποθήκευση;**  
Α: Επαληθεύστε ότι στοχεύσατε στο σωστό `PageSide` (παρασκήνιο vs. προσκήνιο) και ότι το χρώμα της γραμματοσειράς αντιτίθεται στο φόντο της σελίδας.

---

**Τελευταία ενημέρωση:** 2026-12-21  
**Δοκιμάστηκε με:** GroupDocs.Watermark 24.5 for Java  
**Συγγραφέας:** GroupDocs

## Σχετικά Μαθήματα

- [Οδηγός προσθήκης υδατογραφημάτων σε διαγράμματα με χρήση GroupDocs.Watermark για Java](/watermark/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/)
- [Πώς να προσθέσετε κειμενικό υδατογράφημα σε PDF χρησιμοποιώντας GroupDocs.Watermark για Java&#58; Οδηγός βήμα προς βήμα](/watermark/java/pdf-document-watermarking/add-text-watermark-pdf-groupdocs-java/)
- [Προσθήκη και κλείδωμα κειμενικών υδατογραφημάτων σε έγγραφα Word χρησιμοποιώντας Java&#58; Αναλυτικός οδηγός με GroupDocs.Watermark](/watermark/java/word-processing-document-watermarking/add-lock-text-watermark-word-java-groupdocs/)