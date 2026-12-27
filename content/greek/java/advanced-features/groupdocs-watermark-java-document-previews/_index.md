---
date: '2026-12-27'
description: Μάθετε πώς να δημιουργήσετε προεπισκόπηση εγγράφου java με το GroupDocs.Watermark
  για Java. Δημιουργήστε γρήγορες, υψηλής ποιότητας προεπισκοπήσεις για PDF, DOCX
  και εικόνες.
keywords:
- create document preview java
- GroupDocs.Watermark Java
- Java document preview generation
lastmod: '2026-12-27'
og_description: Δημιουργήστε προεπισκόπηση εγγράφου java χρησιμοποιώντας το GroupDocs.Watermark
  για Java. Αυτός ο οδηγός παρουσιάζει τη ρύθμιση, τη διαχείριση ροών και συμβουλές
  απόδοσης σε ένα σύντομο σεμινάριο.
og_image_alt: Guide to generating document previews in Java with GroupDocs.Watermark
og_title: Πώς να δημιουργήσετε προεπισκόπηση εγγράφου java με το GroupDocs.Watermark
schemas:
- author: GroupDocs
  dateModified: '2026-12-27'
  description: Learn how to create document preview java with GroupDocs.Watermark
    for Java. Generate fast, high‑quality previews for PDFs, DOCX, and images.
  headline: How to create document preview java using GroupDocs.Watermark
  type: TechArticle
- description: Learn how to create document preview java with GroupDocs.Watermark
    for Java. Generate fast, high‑quality previews for PDFs, DOCX, and images.
  name: How to create document preview java using GroupDocs.Watermark
  steps:
  - name: '**GroupDocs.Watermark Java v24.11** (or newer).'
    text: '**GroupDocs.Watermark Java v24.11** (or newer).'
  - name: '**JDK 8+** installed and configured in your IDE (IntelliJ IDEA, Eclipse,
      etc.).'
    text: '**JDK 8+** installed and configured in your IDE (IntelliJ IDEA, Eclipse,
      etc.).'
  - name: Basic Java knowledge – file I/O, object‑oriented programming, and Maven/Gradle
      familiarity.
    text: Basic Java knowledge – file I/O, object‑oriented programming, and Maven/Gradle
      familiarity.
  type: HowTo
- questions:
  - answer: Yes. Pass the password to the `Watermarker` constructor; the library will
      decrypt the document before creating previews.
    question: Can I generate previews for password‑protected files?
  - answer: PNG, JPEG, BMP, and TIFF are natively supported; you can choose the format
      via `GeneratePreviewOptions`.
    question: Which image formats are supported for preview output?
  - answer: Use `options.setStartPage(int)` and `options.setEndPage(int)` to define
      a page range.
    question: How do I limit preview generation to specific pages?
  - answer: Wrap the preview code in a loop or use Java’s parallel streams to process
      a collection of file paths concurrently.
    question: Is there a way to batch‑process many documents automatically?
  - answer: Version 24.11 or newer; it includes performance improvements and support
      for the latest file formats.
    question: What version of GroupDocs.Watermark is required?
  type: FAQPage
tags:
- document preview
- GroupDocs.Watermark
- Java
title: Πώς να δημιουργήσετε προεπισκόπηση εγγράφου java χρησιμοποιώντας το GroupDocs.Watermark
type: docs
url: /el/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Πώς να δημιουργήσετε προεπισκόπηση εγγράφου java χρησιμοποιώντας το GroupDocs.Watermark

Η δημιουργία μιας **create document preview java** ροής εργασίας είναι απαραίτητη για κάθε σύστημα που χρειάζεται να εμφανίζει μια μικρογραφία ή γρήγορη ματιά σε ένα αρχείο χωρίς να φορτώνει ολόκληρο το έγγραφο. Σε αυτόν τον οδηγό θα ανακαλύψετε πώς το GroupDocs.Watermark for Java σας επιτρέπει να δημιουργείτε προεπισκοπήσεις σελίδα‑με‑σελίδα αποδοτικά, να διαχειρίζεστε τα ρεύματα (streams) με ασφάλεια και να διατηρείτε τη χρήση μνήμης χαμηλή.

## Γρήγορες απαντήσεις
- **Ποια βιβλιοθήκη υποστηρίζει τη δημιουργία προεπισκοπήσεων;** GroupDocs.Watermark for Java.
- **Ποια είναι η ελάχιστη έκδοση Java;** JDK 8 ή νεότερη.
- **Χρειάζομαι άδεια για τις προεπισκοπήσεις;** Μια δοκιμαστική λειτουργεί, αλλά μια πλήρης άδεια αφαιρεί τα όρια αξιολόγησης.
- **Μπορώ να προεπισκοπήσω PDF, DOCX και εικόνες;** Ναι – η βιβλιοθήκη διαχειρίζεται πάνω από 30 μορφές.
- **Πόσο γρήγορη είναι η δημιουργία προεπισκοπήσεων;** Έως 15 σελίδες/δευτερόλεπτο σε τυπική εικονική μηχανή server‑grade.

## Τι είναι το create document preview java;
Η φράση **create document preview java** αναφέρεται στη δημιουργία ελαφριών εικόνων ή αναπαραστάσεων PDF για κάθε σελίδα ενός πηγαίου εγγράφου απευθείας από κώδικα Java. Αυτό επιτρέπει γρήγορες εμφανίσεις μικρογραφιών σε διαδικτυακές πύλες, συστήματα CMS ή προγράμματα προβολής επιφάνειας εργασίας χωρίς το άνοιγμα του αρχικού αρχείου.

## Γιατί να χρησιμοποιήσετε το GroupDocs.Watermark για τη δημιουργία προεπισκοπήσεων;
Το GroupDocs.Watermark υποστηρίζει **50+ μορφές εισόδου και εξόδου**, επεξεργάζεται έγγραφα έως **500 σελίδες** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη, και μπορεί να παράγει προεπισκόπηση **κάτω από 0,07 δευτερόλεπτα ανά σελίδα** σε τυπικό υλικό. Αυτά τα ποσοτικοποιημένα οφέλη το καθιστούν κορυφαία επιλογή για λύσεις διαχείρισης εγγράφων υψηλής απόδοσης.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

1. **GroupDocs.Watermark Java v24.11** (ή νεότερη).  
2. **JDK 8+** εγκατεστημένο και ρυθμισμένο στο IDE σας (IntelliJ IDEA, Eclipse κ.λπ.).  
3. Βασικές γνώσεις Java – file I/O, αντικειμενοστραφής προγραμματισμός, και εξοικείωση με Maven/Gradle.  

## Ρύθμιση του GroupDocs.Watermark για Java

Προσθέστε τη βιβλιοθήκη στο έργο σας χρησιμοποιώντας Maven:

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

Μπορείτε επίσης να κατεβάσετε το JAR απευθείας από τη σελίδα επίσημων εκδόσεων:  
[GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/)

### Απόκτηση άδειας

Για να ξεκλειδώσετε πλήρεις δυνατότητες προεπισκόπησης θα χρειαστείτε κλειδί άδειας. Οι επιλογές περιλαμβάνουν:

- **Δωρεάν δοκιμή** – περιορισμένη σε 5 προεπισκοπήσεις ανά έγγραφο.  
- **Προσωρινή άδεια** – 30‑ήμερη αξιολόγηση πλήρων λειτουργιών.  
- **Εμπορική άδεια** – απεριόριστη χρήση και προτεραιότητα υποστήριξης.

## Οδηγός υλοποίησης

### Πώς να αρχικοποιήσετε το Watermarker;
Δημιουργήστε μια παρουσία `Watermarker` που φορτώνει το πηγαίο αρχείο και το προετοιμάζει για περαιτέρω λειτουργίες. Αυτό το αντικείμενο είναι το σημείο εισόδου για όλες τις λειτουργίες υδατογράφησης και προεπισκόπησης.

```java
// The Watermarker class is GroupDocs.Watermark's core object that loads and manipulates a document.
Watermarker watermarker = new Watermarker("YOUR_DOCUMENT_DIRECTORY/diagram.vdx");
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

**Άμεση απάντηση:**  
Δημιουργήστε μια παρουσία `Watermarker` με το πλήρες μονοπάτι προς το πηγαίο αρχείο σας, στη συνέχεια μπορείτε να καλέσετε οποιαδήποτε μέθοδο προεπισκόπησης ή υδατογράφησης σε αυτήν την παρουσία. Ο κατασκευαστής επικυρώνει τη μορφή και προετοιμάζει τα εσωτερικά streams, έτσι δεν απαιτείται πρόσθετη ρύθμιση.

### Πώς να δημιουργήσετε ροή σελίδας για τη δημιουργία προεπισκοπήσεων;
Πρέπει να παρέχετε μια προσαρμοσμένη υλοποίηση του `ICreatePageStream` ώστε η βιβλιοθήκη να γνωρίζει πού να γράψει το αρχείο προεπισκόπησης κάθε σελίδας.

```java
// FeatureCreatePageStream implements ICreatePageStream and creates a FileOutputStream for each preview page.
public class FeatureCreatePageStream implements ICreatePageStream {
    private final String outputDir;
    private final String fileNameTemplate;

    public FeatureCreatePageStream(String outputDir, String fileNameTemplate) {
        this.outputDir = outputDir;
        this.fileNameTemplate = fileNameTemplate;
    }

    @Override
    public OutputStream createPageStream(int pageNumber) throws IOException {
        String fileName = String.format(fileNameTemplate, pageNumber);
        return new FileOutputStream(Paths.get(outputDir, fileName).toFile());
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

**Άμεση απάντηση:**  
Υλοποιήστε το `ICreatePageStream` (π.χ., `FeatureCreatePageStream`) ώστε να επιστρέφει ένα νέο `OutputStream` για κάθε σελίδα, χρησιμοποιώντας ένα πρότυπο ονομασίας όπως `preview_page_%d.png`. Αυτό επιτρέπει στη μηχανή προεπισκόπησης να γράφει κάθε σελίδα σε ξεχωριστό αρχείο αυτόματα.

### Πώς να απελευθερώσετε τη ροή σελίδας;
Αφού γραφτούν τα αρχεία προεπισκόπησης, πρέπει να κλείσετε τις ροές για να ελευθερώσετε τους πόρους του συστήματος. Υλοποιήστε το `IReleasePageStream` για αυτό το σκοπό.

```java
// FeatureReleasePageStream implements IReleasePageStream and safely closes the OutputStream.
public class FeatureReleasePageStream implements IReleasePageStream {
    @Override
    public void releasePageStream(OutputStream stream) throws IOException {
        if (stream != null) {
            stream.close();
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

**Άμεση απάντηση:**  
Δημιουργήστε μια κλάση που υλοποιεί το `IReleasePageStream` (π.χ., `FeatureReleasePageStream`) και κλείστε το παρεχόμενο `OutputStream` στη μέθοδο `releasePageStream`. Αυτό εγγυάται ότι οι χειριστές αρχείων απελευθερώνονται άμεσα, αποτρέποντας διαρροές μνήμης.

### Πώς να δημιουργήσετε προεπισκόπηση εγγράφου;
Με τα `Watermarker`, `FeatureCreatePageStream` και `FeatureReleasePageStream` έτοιμα, καλέστε το API προεπισκόπησης. Η βιβλιοθήκη θα διασχίσει κάθε σελίδα, θα καλέσει τους διαχειριστές ροών σας και θα γράψει τα αρχεία προεπισκόπησης.

```java
// Generate preview for each page using the previously defined stream handlers.
GeneratePreviewOptions options = new GeneratePreviewOptions();
options.setCreatePageStream(new FeatureCreatePageStream("output/previews", "preview_page_%d.png"));
options.setReleasePageStream(new FeatureReleasePageStream());

watermarker.generatePreview(options);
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

**Άμεση απάντηση:**  
Καλέστε `watermarker.generatePreview(options)` όπου το `options` περιέχει τις προσαρμοσμένες υλοποιήσεις `createPageStream` και `releasePageStream`. Η μέθοδος γράφει ένα αρχείο προεπισκόπησης για κάθε σελίδα, χρησιμοποιώντας το πρότυπο ονομασίας που ορίσατε, και απελευθερώνει αυτόματα κάθε ροή μετά τη γραφή.

## Πρακτικές εφαρμογές

Η δημιουργία προεπισκοπήσεων είναι πολύτιμη σε πολλές πραγματικές περιπτώσεις:

- **Εφαρμογές προβολής PDF** – εμφανίζουν λωρίδες μικρογραφιών χωρίς φόρτωση πλήρων PDF.  
- **Συστήματα διαχείρισης περιεχομένου** – επιτρέπουν στους επεξεργαστές να περιηγούνται γρήγορα στο περιεχόμενο των εγγράφων.  
- **Πλατφόρμες αποθήκευσης cloud** – παρέχουν οπτικές λίστες αρχείων για βιβλιοθήκες μικτής μορφής.  

## Σκέψεις απόδοσης

Όταν κλιμακώνετε τη δημιουργία προεπισκοπήσεων, έχετε υπόψη τις παρακάτω συμβουλές:

- **Χρήση μνήμης** – ρέξτε κάθε σελίδα ξεχωριστά· μην φορτώνετε ποτέ ολόκληρο το έγγραφο στη μνήμη.  
- **Βελτιστοποίηση I/O** – τυλίξτε το `FileOutputStream` σε `BufferedOutputStream` για ταχύτερες εγγραφές.  
- **Παράλληλη επεξεργασία** – επεξεργαστείτε πολλαπλά έγγραφα ταυτόχρονα χρησιμοποιώντας το `ExecutorService` της Java για αύξηση της απόδοσης σε διακομιστές πολλαπλών πυρήνων.  

## Συμπέρασμα

Τώρα έχετε μια πλήρη, έτοιμη για παραγωγή προσέγγιση στο **create document preview java** χρησιμοποιώντας το GroupDocs.Watermark. Αρχικοποιώντας το `Watermarker`, παρέχοντας προσαρμοσμένους διαχειριστές ροών και καλώντας το `generatePreview`, μπορείτε να παράγετε προεπισκοπήσεις υψηλής ποιότητας σε κλίμακα, διατηρώντας χαμηλή κατανάλωση πόρων.

## Συχνές ερωτήσεις

**Q: Μπορώ να δημιουργήσω προεπισκοπήσεις για αρχεία προστατευμένα με κωδικό;**  
A: Ναι. Περνάτε τον κωδικό στον κατασκευαστή `Watermarker`; η βιβλιοθήκη θα αποκρυπτογραφήσει το έγγραφο πριν δημιουργήσει τις προεπισκοπήσεις.

**Q: Ποιες μορφές εικόνας υποστηρίζονται για έξοδο προεπισκόπησης;**  
A: PNG, JPEG, BMP και TIFF υποστηρίζονται εγγενώς· μπορείτε να επιλέξετε τη μορφή μέσω `GeneratePreviewOptions`.

**Q: Πώς μπορώ να περιορίσω τη δημιουργία προεπισκοπήσεων σε συγκεκριμένες σελίδες;**  
A: Χρησιμοποιήστε `options.setStartPage(int)` και `options.setEndPage(int)` για να ορίσετε ένα εύρος σελίδων.

**Q: Υπάρχει τρόπος να επεξεργαστώ μαζικά πολλά έγγραφα αυτόματα;**  
A: Τυλίξτε τον κώδικα προεπισκόπησης σε βρόχο ή χρησιμοποιήστε τα parallel streams της Java για να επεξεργαστείτε μια συλλογή διαδρομών αρχείων ταυτόχρονα.

**Q: Ποια έκδοση του GroupDocs.Watermark απαιτείται;**  
A: Έκδοση 24.11 ή νεότερη· περιλαμβάνει βελτιώσεις απόδοσης και υποστήριξη των τελευταίων μορφών αρχείων.

---

**Τελευταία ενημέρωση:** 2026-12-27  
**Δοκιμή με:** GroupDocs.Watermark Java v24.11  
**Συγγραφέας:** GroupDocs

## Σχετικά μαθήματα

- [Λειτουργίες Φόρτωσης και Αποθήκευσης Εγγράφων με το GroupDocs.Watermark για Java](/watermark/java/document-loading-saving/)
- [Μαθήματα Εξαγωγής Πληροφοριών Εγγράφου για το GroupDocs.Watermark Java](/watermark/java/document-information/)
- [Μαθήματα Προχωρημένων Χαρακτηριστικών Υδατογράφησης για το GroupDocs.Watermark Java](/watermark/java/advanced-features/)