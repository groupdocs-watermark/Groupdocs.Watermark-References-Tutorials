---
date: '2026-12-27'
description: Μάθετε πώς να watermark συγκεκριμένη σελίδα διαγράμματος με το GroupDocs.Watermark
  for Java. Οδηγός βήμα‑βήμα για την προσθήκη text και image watermarks σε diagrams.
keywords:
- watermark specific diagram page
- add watermark to diagram
- GroupDocs Watermark Java
- adding watermarks diagrams
- Java diagram document watermarking
lastmod: '2026-12-27'
og_description: Watermark συγκεκριμένη σελίδα διαγράμματος χρησιμοποιώντας το GroupDocs.Watermark
  for Java. Αυτός ο οδηγός σας δείχνει πώς να προσθέσετε text και image watermarks
  σε diagrams γρήγορα και με ασφάλεια.
og_image_alt: Developer guide illustrating watermarking of diagram pages in Java
og_title: Watermark συγκεκριμένη σελίδα διαγράμματος με το GroupDocs.Watermark for
  Java
schemas:
- author: GroupDocs
  dateModified: '2026-12-27'
  description: Learn how to watermark specific diagram page with GroupDocs.Watermark
    for Java. Step‑by‑step guide to add text and image watermarks to diagrams.
  headline: How to watermark specific diagram page using GroupDocs.Watermark for Java
  type: TechArticle
- questions:
  - answer: Yes, invoke `watermarker.add()` multiple times with different watermark
      objects; each will be layered in the order added.
    question: Can I add multiple watermarks to a single diagram page?
  - answer: It supports over 70 formats, including Visio (`.vsdx`), SVG, PDF, and
      common image types. See the [API documentation](https://reference.groupdocs.com/watermark/java)
      for the full list.
    question: What file formats are supported by GroupDocs.Watermark for Java?
  - answer: Activate a temporary license from the vendor’s portal; for production,
      purchase a full license to unlock all features and remove watermarks inserted
      by the trial.
    question: How do I handle licensing issues when using a trial version?
  - answer: Double‑check the page index, ensure file paths are correct, and verify
      that the watermark opacity is not set to `0.0`.
    question: What are some common troubleshooting tips if watermarks don’t appear
      as expected?
  - answer: Adjust font size, color, rotation, and positioning via the `TextWatermark`
      or `ImageWatermark` APIs. You can also use `WatermarkOptions` to set margins
      and alignment.
    question: How can I customize watermark appearance further?
  type: FAQPage
tags:
- watermark specific diagram page
- add watermark to diagram
- GroupDocs.Watermark
- Java diagram processing
- document security
title: Πώς να watermark συγκεκριμένη σελίδα διαγράμματος χρησιμοποιώντας το GroupDocs.Watermark
  for Java
type: docs
url: /el/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/
weight: 1
---

# Οδηγός προσθήκης υδατογραφιών σε διαγράμματα χρησιμοποιώντας το GroupDocs.Watermark για Java

Σε αυτό το σεμινάριο θα μάθετε πώς να **προσθέτετε υδατογραφήματα σε συγκεκριμένες σελίδες διαγράμματος** με το GroupDocs.Watermark για Java. Στο τέλος του οδηγού θα μπορείτε να προσθέτετε τόσο κείμενο όσο και εικόνα ως υδατογραφήματα σε επιλεγμένες σελίδες, να ελέγχετε την εμφάνισή τους και να διασφαλίζετε την πνευματική σας ιδιοκτησία.

## Γρήγορες απαντήσεις
- **Μπορώ να στοχεύσω μία μόνο σελίδα;** Ναι – χρησιμοποιήστε `DiagramPageWatermarkOptions` για να καθορίσετε τον ακριβή δείκτη σελίδας.  
- **Ποιοι μορφότυποι υποστηρίζονται;** Πάνω από 70 μορφές εισόδου και εξόδου, συμπεριλαμβανομένων των Visio, SVG και PDF.  
- **Χρειάζομαι άδεια για δοκιμές;** Μια προσωρινή δοκιμαστική άδεια λειτουργεί για ανάπτυξη· απαιτείται πλήρης άδεια για παραγωγή.  
- **Ανησυχείτε για τη χρήση μνήμης;** Η βιβλιοθήκη μεταδίδει τις σελίδες, έτσι ακόμη και διαγράμματα 500 σελίδων παραμένουν κάτω από 200 MB RAM.  
- **Μπορώ να συνδυάσω κείμενο και εικόνα ως υδατογραφήματα;** Απόλυτα – καλέστε `watermarker.add()` πολλές φορές με διαφορετικά αντικείμενα υδατογραφήματος.

## Τι είναι η υδατογραφία συγκεκριμένης σελίδας διαγράμματος;
`watermark specific diagram page` αναφέρεται στην ικανότητα να τοποθετείτε ένα υδατογράφημα μόνο στις επιλεγμένες σελίδες ενός εγγράφου διαγράμματος, αφήνοντας το υπόλοιπο αρχείο αμετάβλητο. Αυτός ο λεπτομερής έλεγχος είναι απαραίτητος όταν χρειάζεται να προστατεύσετε εμπιστευτικές ενότητες χωρίς να επηρεάσετε ολόκληρο το έγγραφο.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Watermark για Java;
Το GroupDocs.Watermark υποστηρίζει **πάνω από 70 μορφές αρχείων** και μπορεί να επεξεργαστεί διαγράμματα έως **500 σελίδες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, χάρη στη αποδοτική μηχανή ροής του. Το API λειτουργεί σε Java 8+ και ενσωματώνεται άψογα σε κατασκευές Maven ή Gradle, καθιστώντας το αξιόπιστη επιλογή για προστασία εγγράφων επιχειρηματικού επιπέδου.

## Προαπαιτούμενα
- Το GroupDocs.Watermark για Java **24.11** ή νεότερο εγκατεστημένο.  
- Maven ή άμεση λήψη JAR έτοιμη στο περιβάλλον ανάπτυξής σας.  
- Βασικές γνώσεις Java (αρχείο I/O, αντικειμενοστραφής προγραμματισμός).  

## Ρύθμιση του GroupDocs.Watermark για Java

### Χρήση Maven
Προσθέστε την εξάρτηση στο `pom.xml` σας:

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

### Άμεση λήψη
Αν προτιμάτε χειροκίνητη εγκατάσταση, αποκτήστε το τελευταίο JAR από τη σελίδα επίσημης κυκλοφορίας:

[GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/)

### Απόκτηση άδειας
Ξεκινήστε με μια δωρεάν προσωρινή άδεια για αξιολόγηση. Για παραγωγική χρήση, αγοράστε πλήρη άδεια από τον ιστότοπο του προμηθευτή.

### Βασική αρχικοποίηση και ρύθμιση
`Watermarker` είναι το σημείο εισόδου για όλες τις λειτουργίες υδατογράφησης. Φορτώνει το πηγαίο διάγραμμα και προετοιμάζει τη ροή εξόδου.

```java
Watermarker watermarker = new Watermarker("input.diagram", LoadOptions.getDefaultInstance());
```

## Οδηγός υλοποίησης

### Πώς να προσθέσετε υδατογράφημα σε συγκεκριμένη σελίδα διαγράμματος;
Φορτώστε το διάγραμμα, διαμορφώστε το υδατογράφημα, καθορίστε τη σελίδα-στόχο και, στη συνέχεια, αποθηκεύστε. Αυτή η ολοκληρωμένη ροή απαιτεί μόνο λίγες γραμμές κώδικα και συνήθως ολοκληρώνεται μέσα σε λίγα δευτερόλεπτα για διαγράμματα τυπικού μεγέθους, εξασφαλίζοντας ελάχιστη επίπτωση στον χρόνο ανάπτυξης.

#### Δημιουργία κειμενικού υδατογραφήματος
`TextWatermark` ορίζει το οπτικό κείμενο, τη γραμματοσειρά, το μέγεθος, το χρώμα και την αδιαφάνεια του υδατογραφήματος.

```java
TextWatermark textWatermark = new TextWatermark("Confidential", new Font("Arial", 36));
textWatermark.setOpacity(0.5);
```

#### Ορισμός δείκτη σελίδας για το υδατογράφημα
`DiagramPageWatermarkOptions` ενημερώνει τη μηχανή σε ποια σελίδα πρέπει να εμφανιστεί το υδατογράφημα.

```java
DiagramPageWatermarkOptions options = new DiagramPageWatermarkOptions();
options.setPageIndex(2); // zero‑based index, so this targets page 3
```

#### Προσθήκη του κειμενικού υδατογραφήματος
Η μέθοδος `add` συνδέει το υδατογράφημα στο διάγραμμα χρησιμοποιώντας τις προηγουμένως ορισμένες επιλογές.

```java
watermarker.add(textWatermark, options);
```

### Πώς να προσθέσετε εικόνα ως υδατογράφημα σε συγκεκριμένη σελίδα διαγράμματος;
Μπορείτε να επικάψετε ένα λογότυπο ή οποιαδήποτε εικόνα PNG/JPEG σε μια επιλεγμένη σελίδα χρησιμοποιώντας την κλάση `ImageWatermark`. Αυτή η προσέγγιση σας επιτρέπει να χρωματίζετε τα διαγράμματα ή να προσθέτετε προστατευτικές σφραγίδες, και η λειτουργία ολοκληρώνεται γρήγορα, ακόμη και για αρχεία πολλαπλών σελίδων, χωρίς να αυξάνει σημαντικά το χρόνο επεξεργασίας.

#### Δημιουργία εικόνας υδατογραφήματος
`ImageWatermark` περιέχει τη διαδρομή του αρχείου εικόνας και σας επιτρέπει να ελέγχετε την κλίμακα και την περιστροφή.

```java
ImageWatermark imageWatermark = new ImageWatermark("logo.png");
imageWatermark.setOpacity(0.3);
```

#### Ορισμός δείκτη σελίδας για το υδατογράφημα
Επαναχρησιμοποιήστε το `DiagramPageWatermarkOptions` για να δείξετε στην επιθυμητή σελίδα.

```java
DiagramPageWatermarkOptions imgOptions = new DiagramPageWatermarkOptions();
imgOptions.setPageIndex(0); // first page
```

#### Προσθήκη της εικόνας υδατογραφήματος
Καλέστε `add` με το υδατογράφημα εικόνας και τις επιλογές του.

```java
watermarker.add(imageWatermark, imgOptions);
```

### Αποθήκευση και κλείσιμο πόρων
Αφού εφαρμοστούν όλα τα υδατογραφήματα, αποθηκεύστε τις αλλαγές και απελευθερώστε τους πόρους για να αποφύγετε διαρροές μνήμης.

```java
watermarker.save("output.diagram");
watermarker.close();
```

## Πρακτικές εφαρμογές
- **Ασφάλεια εγγράφων** – προστατεύστε εμπιστευτικά σχέδια μηχανικής πριν τα μοιραστείτε με συνεργάτες.  
- **Branding** – ενσωματώστε λογότυπα εταιρείας σε διαγράμματα μάρκετινγκ για ενίσχυση της ταυτότητας του brand.  
- **Προστασία πνευματικών δικαιωμάτων** – εμφανίστε ειδοποιήσεις πνευματικών δικαιωμάτων σε συγκεκριμένες σελίδες που περιέχουν ιδιόκτητο περιεχόμενο.

## Σκέψεις απόδοσης
- **Διαχείριση μνήμης** – η βιβλιοθήκη μεταδίδει (stream) τις σελίδες, έτσι μπορείτε να υδατογραφείτε μεγάλα διαγράμματα (έως 500 σελίδες) με χρήση μνήμης μικρότερη από 200 MB RAM.  
- **Βελτιστοποίηση εικόνας** – χρησιμοποιήστε PNG με κατάλληλη συμπίεση για να διατηρήσετε τον χρόνο επεξεργασίας κάτω από 2 δευτερόλεπτα ανά σελίδα.  
- **Garbage collection** – πάντα καλέστε `close()` στο αντικείμενο `Watermarker` για να ελευθερώσετε άμεσα τους εγγενείς πόρους.

## Συνηθισμένα προβλήματα και λύσεις
- **Το υδατογράφημα δεν εμφανίζεται** – βεβαιωθείτε ότι ο δείκτης σελίδας ταιριάζει με τη σελίδα-στόχο (μηδενική βάση).  
- **Λανθασμένη αδιαφάνεια** – βεβαιωθείτε ότι έχετε ορίσει αδιαφάνεια μεταξύ `0.0` (διαφανές) και `1.0` (αδιαφανές).  
- **Σφάλματα άδειας** – μια δοκιμαστική άδεια λήγει μετά από 30 ημέρες· αντικαταστήστε την με πλήρη άδεια για να αφαιρέσετε τους περιορισμούς αξιολόγησης.

## Συχνές ερωτήσεις

**Ε: Μπορώ να προσθέσω πολλαπλά υδατογραφήματα σε μία σελίδα διαγράμματος;**  
Α: Ναι, καλέστε `watermarker.add()` πολλές φορές με διαφορετικά αντικείμενα υδατογραφήματος· το καθένα θα τοποθετηθεί σε στρώση με τη σειρά που προστέθηκε.

**Ε: Ποιοι μορφότυποι αρχείων υποστηρίζονται από το GroupDocs.Watermark για Java;**  
Α: Υποστηρίζει πάνω από 70 μορφές, συμπεριλαμβανομένων των Visio (`.vsdx`), SVG, PDF και κοινών τύπων εικόνας. Δείτε την [τεκμηρίωση API](https://reference.groupdocs.com/watermark/java) για την πλήρη λίστα.

**Ε: Πώς να αντιμετωπίσω προβλήματα άδειας όταν χρησιμοποιώ δοκιμαστική έκδοση;**  
Α: Ενεργοποιήστε μια προσωρινή άδεια από το portal του προμηθευτή· για παραγωγή, αγοράστε πλήρη άδεια για να ξεκλειδώσετε όλες τις λειτουργίες και να αφαιρέσετε τα υδατογραφήματα που εισήχθησαν από τη δοκιμή.

**Ε: Ποια είναι μερικά κοινά συμβουλευτικά βήματα εάν τα υδατογραφήματα δεν εμφανίζονται όπως αναμένεται;**  
Α: Ελέγξτε ξανά τον δείκτη σελίδας, βεβαιωθείτε ότι οι διαδρομές αρχείων είναι σωστές και επιβεβαιώστε ότι η αδιαφάνεια του υδατογραφήματος δεν είναι ορισμένη σε `0.0`.

**Ε: Πώς μπορώ να προσαρμόσω περαιτέρω την εμφάνιση του υδατογραφήματος;**  
Α: Ρυθμίστε το μέγεθος γραμματοσειράς, το χρώμα, την περιστροφή και τη θέση μέσω των API `TextWatermark` ή `ImageWatermark`. Μπορείτε επίσης να χρησιμοποιήσετε το `WatermarkOptions` για να ορίσετε περιθώρια και στοίχιση.

## Πόροι
- [Τεκμηρίωση GroupDocs.Watermark](https://docs.groupdocs.com/watermark/java/)
- [Οδηγός Αναφοράς API](https://reference.groupdocs.com/watermark/java)
- [Λήψη Βιβλιοθήκης](https://releases.groupdocs.com/watermark/java/)
- [Αποθετήριο GitHub](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java)
- [Δωρεάν Φόρουμ Υποστήριξης](https://forum.groupdocs.com/c/watermark/10)
- [Πληροφορίες Προσωρινής Άδειας](https://purchase.groupdocs.com/temporary-license/)

Εξερευνήστε αυτούς τους πόρους για να εμβαθύνετε την κατανόηση και τις δυνατότητές σας με το GroupDocs.Watermark για Java. Καλή υδατογράφημα!

**Τελευταία ενημέρωση:** 2026-12-27  
**Δοκιμάστηκε με:** GroupDocs.Watermark 24.11 for Java  
**Συγγραφέας:** GroupDocs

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

```java
DiagramLoadOptions loadOptions = new DiagramLoadOptions();
Watermarker watermarker = new Watermarker("YOUR_DOCUMENT_DIRECTORY/diagram.vsdx", loadOptions);
```

```java
TextWatermark textWatermark = new TextWatermark("Confidential", new Font("Arial", 18));
textWatermark.setForegroundColor(Color.BLUE);
textWatermark.setOpacity(0.5f);
```

```java
DiagramPageWatermarkOptions textWatermarkOptions = new DiagramPageWatermarkOptions();
textWatermarkOptions.setPageIndex(0); // First page (index 0)
```

```java
watermarker.add(textWatermark, textWatermarkOptions);
```

```java
ImageWatermark imageWatermark = new ImageWatermark("YOUR_DOCUMENT_DIRECTORY/logo.png");
imageWatermark.setOpacity(0.7f);
```

```java
DiagramPageWatermarkOptions imageWatermarkOptions = new DiagramPageWatermarkOptions();
imageWatermarkOptions.setPageIndex(1); // Second page (index 1)
```

```java
watermarker.add(imageWatermark, imageWatermarkOptions);
```

```java
watermarker.save("YOUR_OUTPUT_DIRECTORY/output_diagram.vsdx");
watermarker.close();
textWatermark.close();
imageWatermark.close();
```

## Σχετικά Σεμινάρια

- [Πώς να προσθέσετε κειμενικά υδατογραφήματα σε διαγράμματα χρησιμοποιώντας το GroupDocs.Watermark σε Java](/watermark/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/)
- [Πώς να προσθέσετε κείμενο και εικόνα ως υδατογραφήματα σε συγκεκριμένες σελίδες PDF χρησιμοποιώντας το GroupDocs.Watermark για Java](/watermark/java/pdf-document-watermarking/add-watermarks-pdf-pages-groupdocs-java/)
- [Πώς να προσθέσετε εικόνα ως υδατογράφημα σε Java χρησιμοποιώντας το GroupDocs.Watermark: Οδηγός βήμα προς βήμα](/watermark/java/image-watermarks/add-image-watermark-java-groupdocs/)