---
date: '2026-12-27'
description: Lär dig hur du watermarkar en specifik diagram-sida med GroupDocs.Watermark
  för Java. Steg‑för‑steg‑guide för att lägga till text och bild watermarks på diagram.
keywords:
- watermark specific diagram page
- add watermark to diagram
- GroupDocs Watermark Java
- adding watermarks diagrams
- Java diagram document watermarking
lastmod: '2026-12-27'
og_description: Watermark en specifik diagram-sida med GroupDocs.Watermark för Java.
  Denna guide visar hur du lägger till text och bild watermarks på diagram snabbt
  och säkert.
og_image_alt: Developer guide illustrating watermarking of diagram pages in Java
og_title: Watermark en specifik diagram-sida med GroupDocs.Watermark för Java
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
title: Hur du watermarkar en specifik diagram-sida med GroupDocs.Watermark för Java
type: docs
url: /sv/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/
weight: 1
---

# Guide för att lägga till vattenstämplar i diagram med GroupDocs.Watermark för Java

I den här handledningen kommer du att lära dig hur du **watermark specific diagram page** filer med GroupDocs.Watermark för Java. I slutet av guiden kommer du att kunna lägga till både text- och bildvattenstämplar på valda sidor, kontrollera deras utseende och skydda din immateriella egendom.

## Snabba svar
- **Kan jag rikta in mig på en enskild sida?** Ja – använd `DiagramPageWatermarkOptions` för att ange det exakta sidindexet.  
- **Vilka format stöds?** Över 70 in- och utdataformat, inklusive Visio, SVG och PDF.  
- **Behöver jag en licens för testning?** En tillfällig provlicens fungerar för utveckling; en full licens krävs för produktion.  
- **Är minnesanvändning ett problem?** Biblioteket strömmar sidor, så även 500‑sidiga diagram blir under 200 MB RAM.  
- **Kan jag kombinera text- och bildvattenstämplar?** Absolut – anropa `watermarker.add()` flera gånger med olika vattenstämpel‑objekt.

## Vad är watermark specific diagram page?
`watermark specific diagram page` avser förmågan att placera en vattenstämpel endast på de valda sidorna i ett diagramdokument, och lämna resten av filen orörd. Denna granulerade kontroll är avgörande när du behöver skydda konfidentiella sektioner utan att påverka hela dokumentet.

## Varför använda GroupDocs.Watermark för Java?
GroupDocs.Watermark stöder **70+ filformat** och kan bearbeta diagram upp till **500 sidor** utan att ladda hela filen i minnet, tack vare dess effektiva strömningsmotor. API:et fungerar på Java 8+ och integreras sömlöst med Maven- eller Gradle-byggnader, vilket gör det till ett pålitligt val för företagsklassad dokumentskydd.

## Förutsättningar
- GroupDocs.Watermark för Java **24.11** eller senare installerad.  
- Maven eller en direkt JAR-nedladdning klar i din utvecklingsmiljö.  
- Grundläggande Java‑kunskaper (fil‑I/O, objekt‑orienterad programmering).  

## Installera GroupDocs.Watermark för Java

### Använda Maven
Lägg till beroendet i din `pom.xml`:

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

### Direkt nedladdning
Om du föredrar manuell installation, hämta den senaste JAR-filen från den officiella releasesidan:

[GroupDocs.Watermark för Java-utgåvor](https://releases.groupdocs.com/watermark/java/)

### Anskaffning av licens
Börja med en gratis tillfällig licens för utvärdering. För produktionsbruk, köp en full licens från leverantörens webbplats.

### Grundläggande initiering och konfiguration
`Watermarker` är ingångspunkten för alla vattenstämplingsoperationer. Den laddar källdiagrammet och förbereder utmatningsströmmen.

```java
Watermarker watermarker = new Watermarker("input.diagram", LoadOptions.getDefaultInstance());
```

## Implementeringsguide

### Hur lägger man till en vattenstämpel på en specifik diagramssida?
Läs in diagrammet, konfigurera vattenstämpeln, ange målsidan och spara sedan. Detta end‑to‑end‑flöde kräver bara några kodrader och slutförs vanligtvis inom några sekunder för diagram av standardstorlek, vilket säkerställer minimal påverkan på utvecklingstiden.

#### Skapa en textvattenstämpel
`TextWatermark` definierar den visuella texten, teckensnitt, storlek, färg och opacitet för vattenstämpeln.

```java
TextWatermark textWatermark = new TextWatermark("Confidential", new Font("Arial", 36));
textWatermark.setOpacity(0.5);
```

#### Ange sidindex för vattenstämpeln
`DiagramPageWatermarkOptions` talar om för motorn på vilken sida vattenstämpeln ska visas.

```java
DiagramPageWatermarkOptions options = new DiagramPageWatermarkOptions();
options.setPageIndex(2); // zero‑based index, so this targets page 3
```

#### Lägg till textvattenstämpeln
`add`‑metoden fäster vattenstämpeln på diagrammet med de tidigare definierade alternativen.

```java
watermarker.add(textWatermark, options);
```

### Hur lägger man till en bildvattenstämpel på en specifik diagramssida?
Du kan överlagra en logotyp eller någon PNG/JPEG‑bild på en vald sida med hjälp av `ImageWatermark`‑klassen. Detta tillvägagångssätt låter dig märka diagram eller lägga till skyddsstämplar, och operationen slutförs vanligtvis snabbt, även för fler‑sidiga filer, utan att avsevärt öka bearbetningstiden.

#### Skapa en bildvattenstämpel
`ImageWatermark` innehåller sökvägen till bildfilen och låter dig kontrollera skalning och rotation.

```java
ImageWatermark imageWatermark = new ImageWatermark("logo.png");
imageWatermark.setOpacity(0.3);
```

#### Ange sidindex för vattenstämpeln
Återanvänd `DiagramPageWatermarkOptions` för att peka på önskad sida.

```java
DiagramPageWatermarkOptions imgOptions = new DiagramPageWatermarkOptions();
imgOptions.setPageIndex(0); // first page
```

#### Lägg till bildvattenstämpeln
Anropa `add` med bildvattenstämpeln och dess alternativ.

```java
watermarker.add(imageWatermark, imgOptions);
```

### Spara och stäng resurser
Efter att alla vattenstämplar har applicerats, spara ändringarna och frigör resurser för att undvika minnesläckor.

```java
watermarker.save("output.diagram");
watermarker.close();
```

## Praktiska tillämpningar
- **Dokumentsäkerhet** – skydda konfidentiella ingenjörsscheman innan delning med partners.  
- **Varumärkesbyggande** – bädda in företagslogotyper i marknadsföringsdiagram för att stärka varumärkesidentiteten.  
- **Upphovsrättsskydd** – visa upphovsrättsmeddelanden på specifika sidor som innehåller proprietärt innehåll.

## Prestandaöverväganden
- **Minneshantering** – biblioteket strömmar sidor, så du kan vattenstämpla stora diagram (upp till 500 sidor) med mindre än 200 MB RAM-användning.  
- **Bildoptimering** – använd PNG-filer med lämplig kompression för att hålla bearbetningstiden under 2 sekunder per sida.  
- **Soppsamling** – anropa alltid `close()` på `Watermarker`‑instansen för att snabbt frigöra inhemska resurser.

## Vanliga problem och lösningar
- **Vattenstämpeln visas inte** – verifiera att sidindexet matchar mål­sidan (noll‑baserat).  
- **Felaktig opacitet** – säkerställ att du sätter opacitet mellan `0.0` (transparent) och `1.0` (opak).  
- **Licensfel** – en provlicens går ut efter 30 dagar; ersätt den med en full licens för att ta bort utvärderingsrestriktioner.

## Vanliga frågor

**Q: Kan jag lägga till flera vattenstämplar på en enskild diagramssida?**  
A: Ja, anropa `watermarker.add()` flera gånger med olika vattenstämpel‑objekt; varje kommer att lagras i den ordning de läggs till.

**Q: Vilka filformat stöds av GroupDocs.Watermark för Java?**  
A: Det stöder över 70 format, inklusive Visio (`.vsdx`), SVG, PDF och vanliga bildtyper. Se [API-dokumentationen](https://reference.groupdocs.com/watermark/java) för hela listan.

**Q: Hur hanterar jag licensproblem när jag använder en provversion?**  
A: Aktivera en tillfällig licens från leverantörens portal; för produktion, köp en full licens för att låsa upp alla funktioner och ta bort vattenstämplar som införts av provversionen.

**Q: Vilka är vanliga felsökningstips om vattenstämplar inte visas som förväntat?**  
A: Dubbelkolla sidindexet, säkerställ att filsökvägarna är korrekta, och verifiera att vattenstämpelns opacitet inte är satt till `0.0`.

**Q: Hur kan jag anpassa vattenstämpelns utseende ytterligare?**  
A: Justera teckenstorlek, färg, rotation och positionering via `TextWatermark`‑ eller `ImageWatermark`‑API:erna. Du kan också använda `WatermarkOptions` för att sätta marginaler och justering.

## Resurser
- [GroupDocs.Watermark-dokumentation](https://docs.groupdocs.com/watermark/java/)
- [API-referensguide](https://reference.groupdocs.com/watermark/java)
- [Ladda ner biblioteket](https://releases.groupdocs.com/watermark/java/)
- [GitHub‑arkiv](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java)
- [Gratis supportforum](https://forum.groupdocs.com/c/watermark/10)
- [Information om tillfällig licens](https://purchase.groupdocs.com/temporary-license/)

Utforska dessa resurser för att fördjupa din förståelse och dina möjligheter med GroupDocs.Watermark för Java. Lycka till med vattenstämpling!

---

**Senast uppdaterad:** 2026-12-27  
**Testad med:** GroupDocs.Watermark 24.11 för Java  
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

## Relaterade handledningar

- [Hur man lägger till textvattenstämplar i diagram med GroupDocs.Watermark i Java](/watermark/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/)
- [Hur man lägger till text- och bildvattenstämplar på specifika PDF‑sidor med GroupDocs.Watermark för Java](/watermark/java/pdf-document-watermarking/add-watermarks-pdf-pages-groupdocs-java/)
- [Hur man lägger till en bildvattenstämpel i Java med GroupDocs.Watermark: En steg‑för‑steg‑guide](/watermark/java/image-watermarks/add-image-watermark-java-groupdocs/)