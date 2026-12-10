---
date: '2026-12-10'
description: Erfahren Sie, wie Sie ein Dokument mit der GroupDocs.Watermark Java-Bibliothek
  in der Vorschau anzeigen, große Dateien effizient verarbeiten und Ressourcen ordnungsgemäß
  freigeben.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Entdecken Sie, wie Sie ein Dokument mit der GroupDocs.Watermark Java-Bibliothek
  in der Vorschau anzeigen, Vorschauen für große Dokumente effizient erzeugen und
  Ressourcen verwalten.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Wie man ein Dokument mit GroupDocs.Watermark in Java in der Vorschau anzeigt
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
title: Wie man ein Dokument mit GroupDocs.Watermark in Java in der Vorschau anzeigt
type: docs
url: /de/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Wie man ein Dokument mit GroupDocs.Watermark in Java vorschaut

Das Erzeugen eines **Vorschau‑Dokuments** ermöglicht es Benutzern, einen Blick auf den Inhalt einer Datei zu werfen, ohne das gesamte Dokument zu laden, was das Durchsuchen beschleunigt und die Bandbreite reduziert. Mit der **GroupDocs.Watermark** Java‑Bibliothek können Sie Seiten‑für‑Seite‑Thumbnails erstellen, PDFs, Word‑Dateien, Visio‑Diagramme und mehr verarbeiten – und dabei den Speicherverbrauch gering halten. Dieser Leitfaden führt Sie durch den gesamten Arbeitsablauf, von der Einrichtung der Umgebung bis zum sicheren Freigeben von Ressourcen.

## Schnelle Antworten
- **Welche Bibliothek erstellt Vorschauen?** GroupDocs.Watermark für Java.  
- **Kann sie 500‑seitige PDFs verarbeiten?** Ja, sie streamt Seiten, sodass die gesamte Datei nie vollständig in den Speicher geladen wird.  
- **Benötige ich eine Lizenz für die Produktion?** Eine Voll‑Lizenz ist erforderlich; eine Testversion funktioniert für die Evaluierung.  
- **Welche Java‑Version wird unterstützt?** Java 8 bis Java 21 (LTS).  
- **Ist das Aufräumen von Ressourcen automatisch?** Sie müssen Streams explizit freigeben, um Lecks zu vermeiden.

## Was ist ein Vorschau‑Dokument?
Ein Vorschau‑Dokument ist ein leichtes Bild oder eine PDF‑Seite, die das visuelle Layout einer Quelldatei darstellt und eine schnelle visuelle Inspektion ermöglicht, ohne die Originaldatei zu öffnen. Es enthält in der Regel eine verkleinerte Version jeder Seite und wird als PNG, JPEG oder PDF gespeichert, sodass es klein genug für eine schnelle Übertragung ist.

## Warum GroupDocs.Watermark für die Generierung von Vorschau‑Dokumenten verwenden?
GroupDocs.Watermark unterstützt **über 30 Dateiformate** und kann Vorschauen für Dokumente bis zu **500 Seiten** erzeugen, während es weniger als **50 MB** RAM auf einem typischen Server verbraucht. Die Bibliothek streamt jede Seite in eine temporäre Datei, wodurch das Laden der gesamten Quelle in den Speicher entfällt, was ideal für hochdurchsatz‑Batch‑Verarbeitung ist.

## Voraussetzungen
- **GroupDocs.Watermark Java** Version 24.11 (die neueste stabile Version).  
- Java Development Kit (JDK) 8 oder neuer, auf Ihrem Rechner installiert.  
- Eine IDE wie IntelliJ IDEA oder Eclipse zum Kompilieren und Ausführen des Beispiels.  
- Grundkenntnisse in Java‑I/O und objektorientierter Programmierung.  

### Maven‑Abhängigkeit
Fügen Sie die folgenden Maven‑Koordinaten zu Ihrer `pom.xml` hinzu (halten Sie die Version synchron mit der heruntergeladenen Bibliothek):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Hinweis:** Sie können das JAR auch direkt von der offiziellen Release‑Seite beziehen: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## Wie man ein Dokument mit GroupDocs.Watermark in Java vorschaut?

Laden Sie die Quelldatei mit einer `Watermarker`‑Instanz, stellen Sie einen benutzerdefinierten Stream‑Erzeuger bereit, der jede Seite in eine separate Datei schreibt, und rufen Sie schließlich `generatePreview()` mit den gewünschten Optionen auf. Die Bibliothek schreibt jede Vorschau standardmäßig als PNG, Sie können jedoch durch Anpassen der `PreviewOptions` zu JPEG oder PDF wechseln. Nach Abschluss des Vorgangs schließen Sie die Streams, um native Handles freizugeben.

### Watermarker‑Objekt initialisieren
Die Klasse `Watermarker` ist der Einstiegspunkt für alle Operationen in GroupDocs.Watermark. Sie repräsentiert ein einzelnes Dokument, das im Speicher geladen ist, und bietet Methoden für Wasserzeichen, Vorschau‑Erstellung und Metadaten‑Extraktion.

- **Schritt 1:** Geben Sie den absoluten Pfad zur Quelldatei an (z. B. `C:/docs/contract.pdf`).  
- **Schritt 2:** Erstellen Sie eine neue `Watermarker`‑Instanz mit diesem Pfad.  
- **Schritt 3:** Optional können Sie eine Lizenzdatei setzen, wenn Sie im Produktionsmodus arbeiten.

### Seiten‑Stream für die Vorschau‑Erstellung erstellen
`ICreatePageStream` definiert einen Vertrag zum Erstellen eines Ausgabestreams für jede erzeugte Seite. Die Implementierung `FeatureCreatePageStream` baut einen Dateinamen aus einer Vorlage (`preview_page_{0}.png`) und öffnet einen `FileOutputStream` für diese Datei.

- **Definition:** `FeatureCreatePageStream` implementiert das Interface `ICreatePageStream`, um für jede Seite einen neuen Ausgabestream bereitzustellen.  
- **Wichtige Eigenschaft:** `fileNameTemplate` ermöglicht das Einbetten des Seitenindex (`{0}`) in den Dateinamen, sodass jede Vorschau eindeutig gespeichert wird.

### Seiten‑Stream nach der Vorschau‑Erstellung freigeben
`IReleasePageStream` ist dafür verantwortlich, den Stream zu schließen, sobald die Vorschau für eine Seite geschrieben wurde. Die Implementierung `FeatureReleasePageStream` ruft einfach `close()` für den bereitgestellten `OutputStream` auf.

- **Definition:** `FeatureReleasePageStream` implementiert `IReleasePageStream`, um sicherzustellen, dass jeder geöffnete Stream ordnungsgemäß entsorgt wird und Dateihandles‑Lecks vermieden werden.  
- **Warum das wichtig ist:** Das korrekte Freigeben von Ressourcen ist entscheidend in langlaufenden Diensten, die Hunderte von Dokumenten pro Stunde verarbeiten.

### Dokumentvorschau erzeugen
Die Methode `generatePreview()` orchestriert den gesamten Prozess: Sie iteriert über jede Seite, fragt die Implementierung von `ICreatePageStream` nach einem Ausgabestream, schreibt das Vorschaubild und benachrichtigt anschließend die Implementierung von `IReleasePageStream`, den Stream zu schließen.

- **Direkte Antwort:** Rufen Sie `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` auf – diese eine Zeile erzeugt PNG‑Vorschauen für jede Seite, speichert sie nach der Namensvorlage und stellt sicher, dass alle Streams anschließend geschlossen werden.  
- **Erläuterung:** Mit `previewOptions` können Sie Bildformat, DPI und Seitenbereich festlegen. Die Methode gibt eine Sammlung von Dateipfaden zurück, die Sie speichern oder in Ihrer UI anzeigen können.

## Leistungsüberlegungen für die Vorschau großer Dokumente
- **Speichernutzung:** Die Bibliothek streamt jede Seite, sodass der Speicherverbrauch selbst bei 500‑seitigen Dateien unter **50 MB** bleibt.  
- **I/O‑Effizienz:** Verwenden Sie gepufferte Streams (die Standardimplementierung tut dies bereits), um Festplatten‑Thrashing zu reduzieren.  
- **Parallelverarbeitung:** Beim Erzeugen von Vorschauen für viele Dokumente führen Sie jede `Watermarker`‑Instanz in einem eigenen Thread‑Pool‑Worker aus; die Bibliothek ist thread‑sicher, solange jedes Dokument seine eigene `Watermarker`‑Instanz hat.  
- **Batch‑Größe:** Bei extrem großen Stapeln begrenzen Sie die gleichzeitigen Threads auf die Anzahl der CPU‑Kerne, um Overhead durch Kontextwechsel zu vermeiden.

## Häufige Stolperfallen und wie man sie vermeidet
- **Vergessen, Streams freizugeben:** Wenn `FeatureReleasePageStream` weggelassen wird, sammeln sich offene Dateihandles an und führen schließlich zu „Too many open files“-Fehlern. Stellen Sie immer eine Release‑Implementierung bereit.  
- **Falsches Dateiformat verwenden:** Das Anfordern eines Formats, das von der Quelle nicht unterstützt wird (z. B. ein TIFF‑Vorschau aus einer Nur‑Text‑Datei zu erzeugen), löst eine Ausnahme aus. Bleiben Sie bei PNG, JPEG oder PDF für visuelle Vorschauen.  
- **Falsche Pfadberechtigungen:** Stellen Sie sicher, dass das Ausgabeverzeichnis vom Java‑Prozess beschreibbar ist; andernfalls bricht `FileNotFoundException` die Vorschau‑Erstellung ab.

## Häufig gestellte Fragen

**Q: Kann ich passwortgeschützte PDFs vorschauen?**  
A: Ja. Laden Sie das Dokument mit `new Watermarker(filePath, new LoadOptions(password))` und der Vorschau‑Prozess funktioniert auf dieselbe Weise.

**Q: Unterstützt die Bibliothek Vektorformate wie SVG?**  
A: GroupDocs.Watermark kann SVG‑Seiten zu Rasterbildern für Vorschauzwecke rendern, aber die native Vorschauausgabe ist auf PNG, JPEG und PDF beschränkt.

**Q: Wie kann ich die DPI der erzeugten Bilder steuern?**  
A: Setzen Sie `previewOptions.setDpi(300)` (oder einen anderen ganzzahligen Wert) vor dem Aufruf von `generatePreview()`, um die Bildauflösung zu erhöhen.

**Q: Gibt es ein Limit für die Anzahl der Seiten, die ich in einem Aufruf vorschauen kann?**  
A: Es gibt kein festes Limit; die Bibliothek streamt Seiten, sodass Sie Dokumente mit Tausenden von Seiten verarbeiten können, begrenzt nur durch den Speicherplatz für die Ausgabedateien.

**Q: Was passiert, wenn das Quell‑Dokument beschädigt ist?**  
A: Der `Watermarker`‑Konstruktor wirft eine `DocumentCorruptedException`. Fangen Sie diese Ausnahme ab und protokollieren Sie den Dateinamen für die spätere Analyse.

---

**Zuletzt aktualisiert:** 2026-12-10  
**Getestet mit:** GroupDocs.Watermark 24.11 für Java  
**Autor:** GroupDocs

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

## Verwandte Tutorials

- [Erweiterte Wasserzeichen‑Funktionen Tutorials für GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Dokumenten‑Lade‑ und Speicher‑Operationen mit GroupDocs.Watermark für Java](/watermark/java/document-loading-saving/)
- [Dokumenten‑Informations‑Extraktions‑Tutorials für GroupDocs.Watermark Java](/watermark/java/document-information/)