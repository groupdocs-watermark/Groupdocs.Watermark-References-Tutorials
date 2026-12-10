---
date: '2026-12-10'
description: Μάθετε πώς να προεπισκοπήσετε ένα έγγραφο χρησιμοποιώντας τη βιβλιοθήκη
  GroupDocs.Watermark Java, διαχειριζόμενοι μεγάλες αρχεία αποδοτικά και απελευθερώνοντας
  τους πόρους σωστά.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Ανακαλύψτε πώς να προεπισκοπήσετε ένα έγγραφο χρησιμοποιώντας τη βιβλιοθήκη
  GroupDocs.Watermark Java, δημιουργώντας αποδοτικά προεπισκοπήσεις για μεγάλα έγγραφα
  και διαχειριζόμενοι τους πόρους.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Πώς να προεπισκοπήσετε ένα έγγραφο με το GroupDocs.Watermark σε Java
schemas:
- author: GroupDocs
  dateModified: '2026-12-10'
  description: Learn how to preview document using GroupDocs.Watermark Java library,
    handling large files efficiently and releasing resources properly.
  headline: How to preview document with GroupDocs.Watermark in Java
  type: TechArticle
- questions:
  - answer: Yes. Load the document with `new Watermarker(filePath, new LoadOptions(password))`
      and the preview process works the same way.
    question: Can I preview password‑protected PDFs?
  - answer: GroupDocs.Watermark can render SVG pages to raster images for preview
      purposes, but the native preview output is limited to PNG, JPEG, and PDF.
    question: Does the library support vector formats like SVG?
  - answer: Set `previewOptions.setDpi(300)` (or any integer) before calling `generatePreview()`
      to increase image resolution.
    question: How do I control the DPI of the generated images?
  - answer: There is no hard limit; the library streams pages, so you can process
      documents with thousands of pages, limited only by disk space for the output
      files.
    question: Is there a limit to the number of pages I can preview in one call?
  - answer: The `Watermarker` constructor throws a `DocumentCorruptedException`. Catch
      this exception and log the file name for later analysis.
    question: What happens if the source document is corrupted?
  type: FAQPage
tags:
- preview document
- GroupDocs.Watermark
- Java watermark library
- document preview
- release resources java
title: Πώς να προεπισκοπήσετε ένα έγγραφο με το GroupDocs.Watermark σε Java
type: docs
url: /el/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Πώς να προεπισκοπήσετε έγγραφο με το GroupDocs.Watermark σε Java

Η δημιουργία ενός **preview document** επιτρέπει στους χρήστες να ρίξουν μια ματιά στο περιεχόμενο ενός αρχείου χωρίς να φορτώσουν ολόκληρο το έγγραφο, κάτι που επιταχύνει την περιήγηση και μειώνει το εύρος ζώνης. Με τη βιβλιοθήκη Java **GroupDocs.Watermark** μπορείτε να δημιουργήσετε μικρογραφίες σελίδα‑με‑σελίδα, να επεξεργαστείτε PDFs, αρχεία Word, διαγράμματα Visio και άλλα—όλα ενώ διατηρείτε τη χρήση μνήμης χαμηλή. Αυτός ο οδηγός σας καθοδηγεί μέσα από τη πλήρη ροή εργασίας, από τη ρύθμιση του περιβάλλοντος μέχρι την ασφαλή απελευθέρωση των πόρων.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη δημιουργεί προεπισκοπήσεις;** GroupDocs.Watermark for Java.  
- **Μπορεί να χειριστεί PDFs 500 σελίδων;** Ναι, μεταδίδει τις σελίδες ώστε ολόκληρο το αρχείο να μην φορτώνεται ποτέ στη μνήμη.  
- **Χρειάζομαι άδεια για παραγωγή;** Απαιτείται πλήρης άδεια· μια δοκιμαστική λειτουργεί για αξιολόγηση.  
- **Ποια έκδοση Java υποστηρίζεται;** Java 8 μέχρι Java 21 (LTS).  
- **Είναι η εκκαθάριση πόρων αυτόματη;** Πρέπει να απελευθερώσετε ρητά τις ροές για να αποφύγετε διαρροές.

## Τι είναι το έγγραφο προεπισκόπησης;
Ένα preview document είναι μια ελαφριά εικόνα ή σελίδα PDF που αντιπροσωπεύει τη οπτική διάταξη ενός αρχικού αρχείου, επιτρέποντας γρήγορη οπτική επιθεώρηση χωρίς το άνοιγμα του αρχικού αρχείου. Συνήθως περιέχει μια μειωμένη έκδοση κάθε σελίδας και αποθηκεύεται ως PNG, JPEG ή PDF, καθιστώντας το αρκετά μικρό για γρήγορη μετάδοση.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Watermark για δημιουργία προεπισκόπησης εγγράφου;
Το GroupDocs.Watermark υποστηρίζει **30+ μορφές αρχείων** και μπορεί να δημιουργήσει προεπισκοπήσεις για έγγραφα έως **500 σελίδες** ενώ χρησιμοποιεί λιγότερο από **50 MB** RAM σε έναν τυπικό διακομιστή. Η βιβλιοθήκη μεταδίδει (streams) κάθε σελίδα σε ένα προσωρινό αρχείο, εξαλείφοντας την ανάγκη φόρτωσης ολόκληρου του πηγαίου αρχείου στη μνήμη, κάτι που είναι ιδανικό για επεξεργασία μεγάλου όγκου σε παρτίδες.

## Προαπαιτούμενα
- **GroupDocs.Watermark Java** έκδοση 24.11 (η τελευταία σταθερή έκδοση).  
- Java Development Kit (JDK) 8 ή νεότερο εγκατεστημένο στον υπολογιστή σας.  
- Ένα IDE όπως IntelliJ IDEA ή Eclipse για τη μεταγλώττιση και εκτέλεση του παραδείγματος.  
- Βασικές γνώσεις Java I/O και αντικειμενοστραφούς προγραμματισμού.  

### Εξάρτηση Maven
Προσθέστε τις παρακάτω συντεταγμένες Maven στο `pom.xml` σας (διατηρήστε την έκδοση σε συγχρονισμό με τη βιβλιοθήκη που κατεβάσατε):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Σημείωση:** Μπορείτε επίσης να αποκτήσετε το JAR απευθείας από τη σελίδα επίσημης κυκλοφορίας: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## Πώς να προεπισκοπήσετε έγγραφο χρησιμοποιώντας το GroupDocs.Watermark σε Java;

Φορτώστε το πηγαίο αρχείο με μια παρουσία `Watermarker`, παρέχετε έναν προσαρμοσμένο δημιουργό ροής που γράφει κάθε σελίδα σε ξεχωριστό αρχείο, και τέλος καλέστε `generatePreview()` με τις επιθυμητές επιλογές. Η βιβλιοθήκη γράφει κάθε προεπισκόπηση ως PNG εξ ορισμού, αλλά μπορείτε να μεταβείτε σε JPEG ή PDF προσαρμόζοντας το `PreviewOptions`. Μετά το τέλος της λειτουργίας, κλείστε τις ροές για να ελευθερώσετε τους εγγενείς χειριστές.

### Αρχικοποίηση του αντικειμένου Watermarker
Η κλάση `Watermarker` είναι το σημείο εισόδου για όλες τις λειτουργίες στο GroupDocs.Watermark. Αντιπροσωπεύει ένα μοναδικό έγγραφο που έχει φορτωθεί στη μνήμη και παρέχει μεθόδους για υδατογράφημα, δημιουργία προεπισκόπησης και εξαγωγή μεταδεδομένων.

- **Βήμα 1:** Παρέχετε την απόλυτη διαδρομή προς το πηγαίο αρχείο (π.χ., `C:/docs/contract.pdf`).  
- **Βήμα 2:** Δημιουργήστε μια νέα παρουσία `Watermarker` χρησιμοποιώντας αυτή τη διαδρομή.  
- **Βήμα 3:** Προαιρετικά ορίστε ένα αρχείο άδειας εάν εκτελείτε σε λειτουργία παραγωγής.

### Δημιουργία ροής σελίδας για δημιουργία προεπισκόπησης
`ICreatePageStream` ορίζει ένα συμβόλαιο για τη δημιουργία ροής εξόδου για κάθε παραγόμενη σελίδα. Η υλοποίηση `FeatureCreatePageStream` δημιουργεί ένα όνομα αρχείου από ένα πρότυπο (`preview_page_{0}.png`) και ανοίγει ένα `FileOutputStream` για αυτό το αρχείο.

- **Ορισμός:** `FeatureCreatePageStream` υλοποιεί τη διεπαφή `ICreatePageStream` για να παρέχει μια νέα ροή εξόδου ανά σελίδα.  
- **Κύρια ιδιότητα:** `fileNameTemplate` σας επιτρέπει να ενσωματώσετε τον δείκτη σελίδας (`{0}`) στο όνομα του αρχείου, διασφαλίζοντας ότι κάθε προεπισκόπηση αποθηκεύεται μοναδικά.

### Απελευθέρωση ροής σελίδας μετά τη δημιουργία προεπισκόπησης
`IReleasePageStream` είναι υπεύθυνο για το κλείσιμο της ροής μόλις η προεπισκόπηση μιας σελίδας έχει γραφτεί. Η υλοποίηση `FeatureReleasePageStream` απλώς καλεί `close()` στην παρεχόμενη `OutputStream`.

- **Ορισμός:** `FeatureReleasePageStream` υλοποιεί το `IReleasePageStream` για να εγγυηθεί ότι κάθε ανοιχτή ροή κλείνει σωστά, αποτρέποντας διαρροές χειριστών αρχείων.  
- **Γιατί είναι σημαντικό:** Η σωστή απελευθέρωση πόρων είναι κρίσιμη σε υπηρεσίες μακράς διάρκειας που επεξεργάζονται εκατοντάδες έγγραφα ανά ώρα.

### Δημιουργία της προεπισκόπησης του εγγράφου
Η μέθοδος `generatePreview()` οργανώνει όλη τη διαδικασία: επαναλαμβάνει κάθε σελίδα, ζητά από την υλοποίηση `ICreatePageStream` μια ροή εξόδου, γράφει την εικόνα προεπισκόπησης και τέλος ειδοποιεί την υλοποίηση `IReleasePageStream` να κλείσει τη ροή.

- **Άμεση απάντηση:** Καλέστε `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` – αυτή η μοναδική γραμμή δημιουργεί PNG προεπισκοπήσεις για κάθε σελίδα, τις αποθηκεύει χρησιμοποιώντας το πρότυπο ονομασίας και διασφαλίζει ότι όλες οι ροές κλείνουν μετά.  
- **Εξήγηση:** Το `previewOptions` σας επιτρέπει να καθορίσετε μορφή εικόνας, DPI και εύρος σελίδων. Η μέθοδος επιστρέφει μια συλλογή διαδρομών αρχείων, τις οποίες μπορείτε να αποθηκεύσετε ή να εμφανίσετε στη διεπαφή χρήστη.

## Σκέψεις απόδοσης για προεπισκόπηση μεγάλων εγγράφων
- **Χρήση μνήμης:** Η βιβλιοθήκη μεταδίδει (streams) κάθε σελίδα, έτσι η κατανάλωση μνήμης παραμένει κάτω από **50 MB** ακόμη και για αρχεία 500 σελίδων.  
- **Αποδοτικότητα I/O:** Χρησιμοποιήστε ροές με buffer (η προεπιλεγμένη υλοποίηση το κάνει ήδη) για να μειώσετε την υπερβολική πρόσβαση στο δίσκο.  
- **Παράλληλη επεξεργασία:** Κατά τη δημιουργία προεπισκοπήσεων για πολλά έγγραφα, εκτελέστε κάθε παρουσία `Watermarker` σε δικό του εργάτη από την ομάδα νήματος· η βιβλιοθήκη είναι thread‑safe εφόσον κάθε έγγραφο έχει το δικό του `Watermarker`.  
- **Μέγεθος παρτίδας:** Για εξαιρετικά μεγάλες παρτίδες, περιορίστε τα ταυτόχρονα νήματα στον αριθμό των πυρήνων CPU για να αποφύγετε το κόστος εναλλαγής περιεχομένου.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε
- **Ξεχάσμα απελευθέρωσης ροών:** Εάν παραλειφθεί το `FeatureReleasePageStream`, τα ανοιχτά χειριστήρια αρχείων συσσωρεύονται, προκαλώντας τελικά σφάλματα “Too many open files”. Πάντα παρέχετε μια υλοποίηση απελευθέρωσης.  
- **Χρήση λανθασμένης μορφής αρχείου:** Η αίτηση μορφής που δεν υποστηρίζεται από το πηγαίο αρχείο (π.χ., προσπάθεια δημιουργίας προεπισκόπησης TIFF από αρχείο απλού κειμένου) θα προκαλέσει εξαίρεση. Παραμείνετε σε PNG, JPEG ή PDF για οπτικές προεπισκοπήσεις.  
- **Λανθασμένα δικαιώματα διαδρομής:** Βεβαιωθείτε ότι ο φάκελος εξόδου είναι εγγράψιμος από τη διαδικασία Java· διαφορετικά το `FileNotFoundException` θα ακυρώσει τη δημιουργία προεπισκόπησης.

## Συχνές ερωτήσεις

**Ε: Μπορώ να προεπισκοπήσω PDFs με κωδικό πρόσβασης;**  
Α: Ναι. Φορτώστε το έγγραφο με `new Watermarker(filePath, new LoadOptions(password))` και η διαδικασία προεπισκόπησης λειτουργεί με τον ίδιο τρόπο.

**Ε: Υποστηρίζει η βιβλιοθήκη διανυσματικές μορφές όπως SVG;**  
Α: Το GroupDocs.Watermark μπορεί να αποδώσει σελίδες SVG σε ραστερ εικόνες για σκοπούς προεπισκόπησης, αλλά η εγγενής έξοδος προεπισκόπησης περιορίζεται σε PNG, JPEG και PDF.

**Ε: Πώς ελέγχω το DPI των παραγόμενων εικόνων;**  
Α: Ορίστε `previewOptions.setDpi(300)` (ή οποιοδήποτε ακέραιο) πριν καλέσετε `generatePreview()` για να αυξήσετε την ανάλυση της εικόνας.

**Ε: Υπάρχει όριο στον αριθμό των σελίδων που μπορώ να προεπισκοπήσω σε μία κλήση;**  
Α: Δεν υπάρχει σκληρό όριο· η βιβλιοθήκη μεταδίδει (streams) τις σελίδες, έτσι μπορείτε να επεξεργαστείτε έγγραφα με χιλιάδες σελίδες, περιοριζόμενοι μόνο από τον χώρο στο δίσκο για τα αρχεία εξόδου.

**Ε: Τι συμβαίνει αν το πηγαίο έγγραφο είναι κατεστραμμένο;**  
Α: Ο κατασκευαστής `Watermarker` ρίχνει μια `DocumentCorruptedException`. Πιάστε αυτήν την εξαίρεση και καταγράψτε το όνομα του αρχείου για μεταγενέστερη ανάλυση.

**Τελευταία ενημέρωση:** 2026-12-10  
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
import com.groupdocs.watermark.Watermarker;

public class FeatureInitializeWatermarker {
    public static void main(String[] args) {
        String inputDocumentPath = "YOUR_DOCUMENT_DIRECTORY/diagram.vdx";
        
        // Initialize Watermarker with the specified document
        Watermarker watermarker = new Watermarker(inputDocumentPath);
        
        System.out.println("Watermarker initialized.");
    }
}
```

```java
import java.io.FileOutputStream;
import com.groupdocs.watermark.options.ICreatePageStream;
import java.io.OutputStream;

public class FeatureCreatePageStream implements ICreatePageStream {
    private final String fileNameTemplate;

    public FeatureCreatePageStream(String outputDirectory) {
        this.fileNameTemplate = outputDirectory + "/page%s.png";
    }

    @Override
    public OutputStream createPageStream(int pageNumber) {
        String fileName = String.format(this.fileNameTemplate, pageNumber);
        try {
            return new FileOutputStream(fileName);
        } catch (Exception ex) 
        {
            throw new RuntimeException(ex);
        }
    }
}
```

```java
import com.groupdocs.watermark.options.IReleasePageStream;
import java.io.OutputStream;

public class FeatureReleasePageStream implements IReleasePageStream {
    @Override
    public void releasePageStream(int pageNumber, OutputStream pageStream) {
        try 
        {
            pageStream.close();
        } catch (Exception ex)
        {
            throw new RuntimeException(ex);
        }
    }
}
```

```java
import com.groupdocs.watermark.Watermarker;
import com.groupdocs.watermark.options.PreviewOptions;

public class FeatureGenerateDocumentPreview {
    public static void main(String[] args) {
        String inputDocumentPath = "YOUR_DOCUMENT_DIRECTORY/diagram.vdx";
        
        Watermarker watermarker = new Watermarker(inputDocumentPath);
        
        FeatureCreatePageStream createPageStream = new FeatureCreatePageStream("YOUR_OUTPUT_DIRECTORY");
        FeatureReleasePageStream releasePageStream = new FeatureReleasePageStream();
        
        PreviewOptions previewOptions = new PreviewOptions(createPageStream, releasePageStream);
        
        watermarker.generatePreview(previewOptions);
        
        watermarker.close();
    }
}
```

## Σχετικά Μαθήματα

- [Προχωρημένα Μαθήματα Χαρακτηριστικών Υδατογράφησης για GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Λειτουργίες Φόρτωσης και Αποθήκευσης Εγγράφων με GroupDocs.Watermark για Java](/watermark/java/document-loading-saving/)
- [Μαθήματα Εξαγωγής Πληροφοριών Εγγράφου για GroupDocs.Watermark Java](/watermark/java/document-information/)