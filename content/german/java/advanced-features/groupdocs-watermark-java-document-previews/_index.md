---
date: '2026-12-27'
description: Erfahren Sie, wie Sie eine Dokumentvorschau in Java mit GroupDocs.Watermark
  für Java erstellen. Erzeugen Sie schnelle, hochwertige Vorschauen für PDFs, DOCX
  und Bilder.
keywords:
- create document preview java
- GroupDocs.Watermark Java
- Java document preview generation
lastmod: '2026-12-27'
og_description: Erstellen Sie eine Dokumentvorschau in Java mit GroupDocs.Watermark
  für Java. Dieser Leitfaden zeigt Einrichtung, Stream‑Verarbeitung und Leistungstipps
  in einem kompakten Tutorial.
og_image_alt: Guide to generating document previews in Java with GroupDocs.Watermark
og_title: Wie man eine Dokumentvorschau in Java mit GroupDocs.Watermark erstellt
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
title: Wie man eine Dokumentvorschau in Java mit GroupDocs.Watermark erstellt
type: docs
url: /de/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Wie man Dokumentvorschau in Java mit GroupDocs.Watermark erstellt

Das Erstellen eines **create document preview java** Workflows ist für jedes System unerlässlich, das ein Miniaturbild oder einen schnellen Blick auf eine Datei anzeigen muss, ohne das gesamte Dokument zu laden. In diesem Leitfaden erfahren Sie, wie GroupDocs.Watermark für Java Ihnen ermöglicht, Seiten‑für‑Seite‑Vorschauen effizient zu erzeugen, Streams sicher zu verwalten und den Speicherverbrauch gering zu halten.

## Schnelle Antworten
- **Welche Bibliothek unterstützt die Generierung von Vorschauen?** GroupDocs.Watermark for Java.  
- **Was ist die minimale Java-Version?** JDK 8 or higher.  
- **Benötige ich eine Lizenz für Vorschauen?** A trial works, but a full license removes evaluation limits.  
- **Kann ich PDFs, DOCX und Bilder vorschauen?** Yes – the library handles 30+ formats.  
- **Wie schnell ist die Generierung von Vorschauen?** Up to 15 pages/second on a typical server‑grade VM.  

## Was ist create document preview java?
Der Ausdruck **create document preview java** bezieht sich auf das Erzeugen leichter Bild‑ oder PDF‑Darstellungen jeder Seite eines Quelldokuments direkt aus Java‑Code. Dies ermöglicht schnelle Miniatur‑Anzeigen in Web‑Portalen, CMS‑Systemen oder Desktop‑Betrachtern, ohne die Originaldatei zu öffnen.

## Warum GroupDocs.Watermark für die Vorschau‑Generierung verwenden?
GroupDocs.Watermark unterstützt **50+ Eingabe‑ und Ausgabeformate**, verarbeitet Dokumente bis zu **500 Seiten**, ohne die gesamte Datei in den Speicher zu laden, und kann eine Vorschau in **unter 0,07 Sekunden pro Seite** auf Standardhardware erzeugen. Diese quantifizierten Vorteile machen es zu einer Spitzenwahl für Hochdurchsatz‑Dokumentenmanagement‑Lösungen.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

1. **GroupDocs.Watermark Java v24.11** (or newer).  
2. **JDK 8+** installiert und in Ihrer IDE (IntelliJ IDEA, Eclipse usw.) konfiguriert.  
3. Grundlegende Java‑Kenntnisse – Datei‑I/O, objektorientierte Programmierung und Maven/Gradle‑Vertrautheit.  

## Einrichtung von GroupDocs.Watermark für Java

Fügen Sie die Bibliothek Ihrem Projekt mit Maven hinzu:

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

Sie können das JAR auch direkt von der offiziellen Release‑Seite herunterladen:  
[GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/)

### Lizenzbeschaffung

Um die vollständigen Vorschaufunktionen freizuschalten, benötigen Sie einen Lizenzschlüssel. Optionen umfassen:

- **Free trial** – begrenzt auf 5 previews per document.  
- **Temporary license** – 30‑tägige Vollfunktions‑Evaluation.  
- **Commercial license** – uneingeschränkte Nutzung und vorrangiger Support.  

## Implementierungs‑Leitfaden

### Wie initialisiert man Watermarker?

Erstellen Sie eine `Watermarker`‑Instanz, die die Quelldatei lädt und für weitere Vorgänge vorbereitet. Dieses Objekt ist der Einstiegspunkt für alle Wasserzeichen‑ und Vorschaufunktionen.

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

**Direkte Antwort:**  
Instanziieren Sie `Watermarker` mit dem vollständigen Pfad zu Ihrer Quelldatei, dann können Sie jede Vorschau‑ oder Wasserzeichen‑Methode auf dieser Instanz aufrufen. Der Konstruktor validiert das Format und bereitet interne Streams vor, sodass keine zusätzliche Einrichtung erforderlich ist.

### Wie erstellt man einen Page‑Stream für die Vorschau‑Generierung?

Sie müssen eine benutzerdefinierte Implementierung von `ICreatePageStream` bereitstellen, damit die Bibliothek weiß, wohin jede Seiten‑Vorschau‑Datei geschrieben werden soll.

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

**Direkte Antwort:**  
Implementieren Sie `ICreatePageStream` (z. B. `FeatureCreatePageStream`), um für jede Seite einen neuen `OutputStream` zurückzugeben, wobei Sie eine Namensvorlage wie `preview_page_%d.png` verwenden. Dadurch kann die Vorschau‑Engine jede Seite automatisch in eine separate Datei schreiben.

### Wie gibt man den Page‑Stream frei?

Nachdem die Vorschau‑Dateien geschrieben wurden, müssen Sie die Streams schließen, um Systemressourcen freizugeben. Implementieren Sie hierfür `IReleasePageStream`.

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

**Direkte Antwort:**  
Erstellen Sie eine Klasse, die `IReleasePageStream` implementiert (z. B. `FeatureReleasePageStream`) und schließen Sie den bereitgestellten `OutputStream` in der Methode `releasePageStream`. Dies stellt sicher, dass Dateihandles umgehend freigegeben werden und Speicherlecks vermieden werden.

### Wie generiert man eine Dokumentvorschau?

Mit dem bereitstehenden `Watermarker`, `FeatureCreatePageStream` und `FeatureReleasePageStream` rufen Sie die Vorschau‑API auf. Die Bibliothek iteriert über jede Seite, ruft Ihre Stream‑Handler auf und schreibt die Vorschau‑Dateien.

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

**Direkte Antwort:**  
Rufen Sie `watermarker.generatePreview(options)` auf, wobei `options` Ihre benutzerdefinierten Implementierungen von `createPageStream` und `releasePageStream` enthält. Die Methode schreibt für jede Seite eine Vorschau‑Datei nach dem von Ihnen definierten Namensmuster und gibt jeden Stream nach dem Schreiben automatisch frei.

## Praktische Anwendungen

Die Generierung von Vorschauen ist in vielen realen Szenarien wertvoll:

- **PDF viewer apps** – Miniatur‑Leisten anzeigen, ohne vollständige PDFs zu laden.  
- **Content management systems** – ermöglichen Editoren ein schnelles Durchsuchen von Dokumentinhalten.  
- **Cloud storage platforms** – bieten visuelle Dateilisten für gemischte Bibliotheken.  

## Leistungs‑Überlegungen

Beim Skalieren der Vorschau‑Generierung beachten Sie folgende Tipps:

- **Memory usage** – jede Seite einzeln streamen; das gesamte Dokument niemals vollständig in den Speicher laden.  
- **I/O optimization** – `FileOutputStream` in einen `BufferedOutputStream` einbetten, um schnellere Schreibvorgänge zu erzielen.  
- **Parallel processing** – mehrere Dokumente gleichzeitig mit Java’s `ExecutorService` verarbeiten, um den Durchsatz auf Mehrkern‑Servern zu erhöhen.  

## Fazit

Sie haben nun einen vollständigen, produktionsbereiten Ansatz für **create document preview java** mit GroupDocs.Watermark. Durch das Initialisieren des `Watermarker`, das Bereitstellen benutzerdefinierter Stream‑Handler und das Aufrufen von `generatePreview` können Sie hochwertige Seiten‑Vorschauen im großen Maßstab erzeugen und dabei den Ressourcenverbrauch gering halten.

## Häufig gestellte Fragen

**Q: Kann ich Vorschauen für passwortgeschützte Dateien erzeugen?**  
**A:** Ja. Übergeben Sie das Passwort dem `Watermarker`‑Konstruktor; die Bibliothek entschlüsselt das Dokument, bevor sie Vorschauen erstellt.

**Q: Welche Bildformate werden für die Vorschauausgabe unterstützt?**  
**A:** PNG, JPEG, BMP und TIFF werden nativ unterstützt; Sie können das Format über `GeneratePreviewOptions` auswählen.

**Q: Wie begrenze ich die Vorschau‑Generierung auf bestimmte Seiten?**  
**A:** Verwenden Sie `options.setStartPage(int)` und `options.setEndPage(int)`, um einen Seitenbereich festzulegen.

**Q: Gibt es eine Möglichkeit, viele Dokumente automatisch stapelweise zu verarbeiten?**  
**A:** Verpacken Sie den Vorschau‑Code in eine Schleife oder nutzen Sie Java’s Parallel‑Streams, um eine Sammlung von Dateipfaden gleichzeitig zu verarbeiten.

**Q: Welche Version von GroupDocs.Watermark wird benötigt?**  
**A:** Version 24.11 oder neuer; sie enthält Leistungsverbesserungen und Unterstützung für die neuesten Dateiformate.

---

**Zuletzt aktualisiert:** 2026-12-27  
**Getestet mit:** GroupDocs.Watermark Java v24.11  
**Autor:** GroupDocs

## Verwandte Tutorials

- [Dokumenten‑Lade‑ und Speicher‑Operationen mit GroupDocs.Watermark für Java](/watermark/java/document-loading-saving/)
- [Tutorials zur Dokumenten‑Informations‑Extraktion für GroupDocs.Watermark Java](/watermark/java/document-information/)
- [Tutorials zu erweiterten Wasserzeichen‑Funktionen für GroupDocs.Watermark Java](/watermark/java/advanced-features/)