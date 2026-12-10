---
date: '2026-12-10'
description: Lär dig hur du förhandsgranskar ett dokument med GroupDocs.Watermark
  Java‑biblioteket, hanterar stora filer effektivt och frigör resurser på rätt sätt.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Upptäck hur du förhandsgranskar ett dokument med GroupDocs.Watermark
  Java‑biblioteket, genererar förhandsgranskningar för stora dokument på ett effektivt
  sätt och hanterar resurser.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Så förhandsgranskar du ett dokument med GroupDocs.Watermark i Java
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
title: Så förhandsgranskar du ett dokument med GroupDocs.Watermark i Java
type: docs
url: /sv/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Hur man förhandsgranskar dokument med GroupDocs.Watermark i Java

Att generera ett **förhandsgranskningsdokument** låter användare snabbt titta på en fils innehåll utan att ladda hela dokumentet, vilket snabbar upp bläddring och minskar bandbredden. Med **GroupDocs.Watermark**‑biblioteket för Java kan du skapa miniatyrer sida‑för‑sida, hantera PDF‑, Word‑, Visio‑filer och mer – samtidigt som minnesanvändningen hålls låg. Denna guide går igenom hela arbetsflödet, från miljöinställning till säker frigöring av resurser.

## Snabba svar
- **Vilket bibliotek skapar förhandsgranskningar?** GroupDocs.Watermark för Java.  
- **Kan det hantera 500‑sidiga PDF-filer?** Ja, det strömmar sidor så att hela filen aldrig laddas in i minnet.  
- **Behöver jag en licens för produktion?** En full licens krävs; en provlicens fungerar för utvärdering.  
- **Vilken Java-version stöds?** Java 8 till Java 21 (LTS).  
- **Är resurshantering automatisk?** Du måste explicit frigöra strömmar för att undvika läckor.

## Vad är ett förhandsgranskningsdokument?
Ett förhandsgranskningsdokument är en lättviktig bild‑ eller PDF‑sida som representerar den visuella layouten av en källfil, vilket möjliggör snabb visuell inspektion utan att öppna originalfilen. Det innehåller vanligtvis en nedskalad version av varje sida och sparas som PNG, JPEG eller PDF, vilket gör det tillräckligt litet för snabb överföring.

## Varför använda GroupDocs.Watermark för att generera förhandsgranskningsdokument?
GroupDocs.Watermark stödjer **30+ filformat** och kan generera förhandsgranskningar för dokument upp till **500 sidor** medan det använder mindre än **50 MB** RAM på en vanlig server. Biblioteket strömmar varje sida till en temporär fil, vilket eliminerar behovet av att ladda hela källan i minnet – idealiskt för hög‑genomströmning batch‑bearbetning.

## Förutsättningar
- **GroupDocs.Watermark Java** version 24.11 (senaste stabila releasen).  
- Java Development Kit (JDK) 8 eller nyare installerat på din maskin.  
- En IDE såsom IntelliJ IDEA eller Eclipse för att kompilera och köra exemplet.  
- Grundläggande kunskap om Java I/O och objekt‑orienterad programmering.  

### Maven‑beroende
Lägg till följande Maven‑koordinater i din `pom.xml` (håll versionen i synk med det bibliotek du laddade ner):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Obs:** Du kan också hämta JAR‑filen direkt från den officiella releasesidan: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## Hur man förhandsgranskar dokument med GroupDocs.Watermark i Java?

Läs in källfilen med en `Watermarker`‑instans, tillhandahåll en anpassad stream‑skapare som skriver varje sida till en separat fil, och anropa slutligen `generatePreview()` med önskade alternativ. Biblioteket skriver varje förhandsgranskning som PNG som standard, men du kan byta till JPEG eller PDF genom att justera `PreviewOptions`. När operationen är klar, stäng strömmarna för att frigöra inhemska handtag.

### Initiera Watermarker‑objektet
`Watermarker`‑klassen är ingångspunkten för alla operationer i GroupDocs.Watermark. Den representerar ett enskilt dokument laddat i minnet och tillhandahåller metoder för vattenmärkning, förhandsgranskning och metadata‑extraktion.

- **Steg 1:** Ange den absoluta sökvägen till källfilen (t.ex. `C:/docs/contract.pdf`).  
- **Steg 2:** Skapa en ny `Watermarker`‑instans med den sökvägen.  
- **Steg 3:** Eventuellt ange en licensfil om du kör i produktionsläge.

### Skapa sidström för förhandsgranskning
`ICreatePageStream` definierar ett kontrakt för att skapa en utdata‑ström för varje genererad sida. Implementeringen `FeatureCreatePageStream` bygger ett filnamn från en mall (`preview_page_{0}.png`) och öppnar ett `FileOutputStream` för den filen.

- **Definition:** `FeatureCreatePageStream` implementerar `ICreatePageStream`‑gränssnittet för att leverera en ny utdata‑ström per sida.  
- **Nyckel‑egenskap:** `fileNameTemplate` låter dig infoga sidindex (`{0}`) i filnamnet, så att varje förhandsgranskning sparas unikt.

### Frigör sidström efter förhandsgranskning
`IReleasePageStream` ansvarar för att stänga strömmen när förhandsgranskningen för en sida har skrivits. Implementeringen `FeatureReleasePageStream` anropar helt enkelt `close()` på den tillhandahållna `OutputStream`.

- **Definition:** `FeatureReleasePageStream` implementerar `IReleasePageStream` för att garantera att varje öppnad ström korrekt avyttras, vilket förhindrar läckage av filhandtag.  
- **Varför det är viktigt:** Korrekt frigöring av resurser är avgörande i lång‑körande tjänster som bearbetar hundratals dokument per timme.

### Generera dokumentets förhandsgranskning
`generatePreview()`‑metoden orkestrerar hela processen: den itererar över varje sida, begär en utdata‑ström från `ICreatePageStream`‑implementeringen, skriver förhandsgranskningsbilden och meddelar slutligen `IReleasePageStream`‑implementeringen att stänga strömmen.

- **Direkt svar:** Anropa `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` – detta enkla anrop skapar PNG‑förhandsgranskningar för varje sida, sparar dem enligt namnmall och säkerställer att alla strömmar stängs efteråt.  
- **Förklaring:** `previewOptions` låter dig specificera bildformat, DPI och sidintervall. Metoden returnerar en samling av filsökvägar, som du kan lagra eller visa i ditt UI.

## Prestandaöverväganden för förhandsgranskning av stora dokument
- **Minnesanvändning:** Biblioteket strömmar varje sida, så minnesförbrukningen hålls under **50 MB** även för 500‑sidiga filer.  
- **I/O‑effektivitet:** Använd buffrade strömmar (standardimplementeringen gör redan detta) för att minska disk‑thrashing.  
- **Parallell bearbetning:** När du genererar förhandsgranskningar för många dokument, kör varje `Watermarker`‑instans i sin egen trådpools‑arbetare; biblioteket är trådsäkert så länge varje dokument har sin egen `Watermarker`.  
- **Batch‑storlek:** För extremt stora batcher, begränsa samtidiga trådar till antalet CPU‑kärnor för att undvika overhead vid kontext‑byte.

## Vanliga fallgropar och hur man undviker dem
- **Glömmer att frigöra strömmar:** Om `FeatureReleasePageStream` utelämnas, ackumuleras öppna filhandtag och leder så småningom till fel som “Too many open files”. Tillhandahåll alltid en release‑implementation.  
- **Använder fel filformat:** Att begära ett format som inte stöds av källan (t.ex. försöka generera en TIFF‑förhandsgranskning från en ren‑text‑fil) kastar ett undantag. Håll dig till PNG, JPEG eller PDF för visuella förhandsgranskningar.  
- **Felaktiga sökvägsbehörigheter:** Säkerställ att mål‑katalogen är skrivbar för Java‑processen; annars avbryter `FileNotFoundException` förhandsgranskningsgenereringen.

## Vanliga frågor

**Q: Kan jag förhandsgranska lösenordsskyddade PDF-filer?**  
A: Ja. Läs in dokumentet med `new Watermarker(filePath, new LoadOptions(password))` så fungerar förhandsgranskningsprocessen på samma sätt.

**Q: Stöder biblioteket vektorformat som SVG?**  
A: GroupDocs.Watermark kan rendera SVG‑sidor till rasterbilder för förhandsgranskning, men den inhemska förhandsgranskningsutmatningen är begränsad till PNG, JPEG och PDF.

**Q: Hur styr jag DPI för de genererade bilderna?**  
A: Anropa `previewOptions.setDpi(300)` (eller ett annat heltal) innan du anropar `generatePreview()` för att öka bildens upplösning.

**Q: Finns det någon gräns för hur många sidor jag kan förhandsgranska i ett anrop?**  
A: Det finns ingen hård gräns; biblioteket strömmar sidor, så du kan bearbeta dokument med tusentals sidor, begränsat endast av diskutrymme för utdatafilerna.

**Q: Vad händer om källdokumentet är korrupt?**  
A: `Watermarker`‑konstruktorn kastar ett `DocumentCorruptedException`. Fånga detta undantag och logga filnamnet för senare analys.

---

**Senast uppdaterad:** 2026-12-10  
**Testat med:** GroupDocs.Watermark 24.11 för Java  
**Författare:** GroupDocs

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

## Relaterade handledningar

- [Avancerade vattenmärkningsfunktioner för GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Dokumentladdning och sparningsoperationer med GroupDocs.Watermark för Java](/watermark/java/document-loading-saving/)
- [Dokumentinformationsutvinning för GroupDocs.Watermark Java](/watermark/java/document-information/)