---
date: '2026-12-10'
description: Ismerje meg, hogyan készíthet előnézetet a dokumentumról a GroupDocs.Watermark
  Java könyvtár használatával, nagy fájlok hatékony kezelésével és az erőforrások
  megfelelő felszabadításával.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Fedezze fel, hogyan készíthet előnézetet a dokumentumról a GroupDocs.Watermark
  Java könyvtár segítségével, nagy dokumentumokhoz hatékony előnézetek generálásával
  és az erőforrások kezelésével.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Hogyan készíts előnézetet a dokumentumról a GroupDocs.Watermark Java könyvtár
  segítségével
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
title: Hogyan készíts előnézetet a dokumentumról a GroupDocs.Watermark Java könyvtár
  segítségével
type: docs
url: /hu/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Hogyan készíts előnézetet a dokumentumról a GroupDocs.Watermark segítségével Java-ban

Az **előnézeti dokumentum** generálása lehetővé teszi a felhasználók számára, hogy gyorsan megtekintsék egy fájl tartalmát anélkül, hogy betöltenék a teljes dokumentumot, ami felgyorsítja a böngészést és csökkenti a sávszélesség használatát. A **GroupDocs.Watermark** Java könyvtárral oldalankénti bélyegképeket hozhatsz létre, kezelheted a PDF-eket, Word fájlokat, Visio diagramokat és még sok mást – mindezt alacsony memóriahasználat mellett. Ez az útmutató végigvezet a teljes munkafolyamaton, a környezet beállításától a források biztonságos felszabadításáig.

## Gyors válaszok
- **Melyik könyvtár készít előnézeteket?** GroupDocs.Watermark for Java.  
- **Képes 500 oldalas PDF-eket kezelni?** Igen, az oldalak streamelésével a teljes fájl soha nem töltődik be a memóriába.  
- **Szükségem van licencre a termeléshez?** Teljes licenc szükséges; a próbaverzió értékelésre használható.  
- **Melyik Java verzió támogatott?** Java 8‑tól Java 21‑ig (LTS).  
- **Automatikus a források tisztítása?** Kézzel kell felszabadítani a stream-eket a szivárgások elkerülése érdekében.

## Mi az előnézeti dokumentum?
Az előnézeti dokumentum egy könnyűsúlyú kép vagy PDF oldal, amely a forrásfájl vizuális elrendezését ábrázolja, lehetővé téve a gyors vizuális ellenőrzést az eredeti fájl megnyitása nélkül. Általában minden oldal lecsökkentett változatát tartalmazza, és PNG, JPEG vagy PDF formátumban mentődik, így elég kicsi a gyors átvitelhez.

## Miért használjuk a GroupDocs.Watermark-ot az előnézeti dokumentumok generálásához?
GroupDocs.Watermark támogat **30+ fájlformátumot** és képes **500 oldal**-ig terjedő dokumentumok előnézeteit generálni, miközben egy tipikus szerveren kevesebb mint **50 MB** RAM-ot használ. A könyvtár minden oldalt egy ideiglenes fájlba streamel, így nem kell a teljes forrást a memóriába betölteni, ami ideális nagy áteresztőképességű kötegelt feldolgozáshoz.

## Előfeltételek
- **GroupDocs.Watermark Java** verzió 24.11 (a legújabb stabil kiadás).  
- Java Development Kit (JDK) 8 vagy újabb telepítve a gépeden.  
- Egy IDE, például IntelliJ IDEA vagy Eclipse a minta lefordításához és futtatásához.  
- Alapvető ismeretek a Java I/O és az objektum‑orientált programozás terén.  

### Maven függőség
Add hozzá a következő Maven koordinátákat a `pom.xml`-hez (tartsd szinkronban a verziót a letöltött könyvtárral):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Megjegyzés:** A JAR-t közvetlenül a hivatalos kiadási oldalról is letöltheted: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## Hogyan készíts előnézetet a dokumentumról a GroupDocs.Watermark segítségével Java-ban?

Töltsd be a forrásfájlt egy `Watermarker` példány segítségével, biztosíts egy egyedi stream létrehozót, amely minden oldalt külön fájlba ír, majd végül hívd meg a `generatePreview()` metódust a kívánt beállításokkal. A könyvtár alapértelmezés szerint PNG formátumban írja az előnézeteket, de a `PreviewOptions` módosításával átválthatsz JPEG vagy PDF formátumra. A művelet befejezése után zárd le a stream-eket a natív kezelők felszabadításához.

### A Watermarker objektum inicializálása
`Watermarker` osztály a belépési pont minden GroupDocs.Watermark művelethez. Egy memóriába betöltött egyetlen dokumentumot képvisel, és metódusokat biztosít a vízjelezéshez, előnézet generáláshoz és metaadat kinyeréshez.

- **1. lépés:** Add meg a forrásfájl abszolút útvonalát (pl. `C:/docs/contract.pdf`).  
- **2. lépés:** Hozz létre egy új `Watermarker` példányt az útvonal használatával.  
- **3. lépés:** Opcionálisan állíts be egy licencfájlt, ha termelési módban futtatod.  

### Oldalstream létrehozása az előnézet generálásához
`ICreatePageStream` egy szerződést definiál az egyes generált oldalak kimeneti streamjének létrehozására. A `FeatureCreatePageStream` implementáció egy sablonból (`preview_page_{0}.png`) épít fájlnevet, és megnyit egy `FileOutputStream`-ot ehhez a fájlhoz.

- **Definíció:** `FeatureCreatePageStream` implementálja az `ICreatePageStream` interfészt, hogy minden oldalhoz friss kimeneti streamet biztosítson.  
- **Kulcsfontosságú tulajdonság:** `fileNameTemplate` lehetővé teszi az oldal index (`{0}`) beágyazását a fájlnévbe, biztosítva, hogy minden előnézet egyedileg legyen mentve.  

### Oldalstream felszabadítása az előnézet létrehozása után
`IReleasePageStream` felelős a stream lezárásáért, miután egy oldal előnézete ki lett írva. A `FeatureReleasePageStream` implementáció egyszerűen meghívja a `close()` metódust a megadott `OutputStream`-on.

- **Definíció:** `FeatureReleasePageStream` implementálja az `IReleasePageStream`-et, hogy garantálja minden megnyitott stream megfelelő lezárását, megelőzve a fájlkezelő szivárgásokat.  
- **Miért fontos:** A források megfelelő felszabadítása létfontosságú a hosszú távon futó szolgáltatásoknál, amelyek óránként több száz dokumentumot dolgoznak fel.  

### A dokumentum előnézetének generálása
A `generatePreview()` metódus irányítja a teljes folyamatot: végig iterál minden oldalon, a `ICreatePageStream` implementációtól kér egy kimeneti streamet, írja az előnézeti képet, és végül értesíti a `IReleasePageStream` implementációt a stream lezárásáról.

- **Közvetlen válasz:** Hívd meg a `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` metódust – ez az egy sor PNG előnézeteket hoz létre minden oldalra, a névadási sablont használva tárolja őket, és biztosítja, hogy minden stream később le legyen zárva.  
- **Magyarázat:** A `previewOptions` lehetővé teszi a képformátum, DPI és oldal tartomány megadását. A metódus egy fájlútvonalak gyűjteményét adja vissza, amelyet tárolhatsz vagy megjeleníthetsz a felhasználói felületen.  

## Teljesítménybeli szempontok nagy dokumentumok előnézetéhez
- **Memóriahasználat:** A könyvtár minden oldalt streamel, így a memóriafogyasztás **50 MB** alatt marad még 500 oldalas fájlok esetén is.  
- **I/O hatékonyság:** Használj pufferelt stream-eket (az alapértelmezett implementáció már így tesz), hogy csökkentsd a lemezterhelést.  
- **Párhuzamos feldolgozás:** Több dokumentum előnézetének generálásakor futtasd minden `Watermarker` példányt egy saját szálkészlet munkavállalóban; a könyvtár szálbiztos, amíg minden dokumentumnak saját `Watermarker`-e van.  
- **Köteg mérete:** Nagyon nagy kötegek esetén korlátozd a párhuzamos szálak számát a CPU magok számához, hogy elkerüld a kontextusváltási terhelést.  

## Gyakori buktatók és hogyan kerülhetők el
- **A stream-ek felszabadításának elfelejtése:** Ha a `FeatureReleasePageStream` hiányzik, a nyitott fájlkezelők felhalmozódnak, végül “Túl sok nyitott fájl” hibát okozva. Mindig biztosíts egy felszabadító implementációt.  
- **A rossz fájlformátum használata:** Olyan formátum kérése, amelyet a forrás nem támogat (pl. TIFF előnézet generálása egyszerű szövegfájlból) kivételt dob. Maradj a PNG, JPEG vagy PDF formátumoknál a vizuális előnézetekhez.  
- **Helytelen útvonal jogosultságok:** Győződj meg róla, hogy a kimeneti könyvtár írható a Java folyamat számára; ellenkező esetben a `FileNotFoundException` leállítja az előnézet generálást.  

## Gyakran feltett kérdések

**K: Előnézetet készíthetek jelszóval védett PDF-ekről?**  
V: Igen. Töltsd be a dokumentumot a `new Watermarker(filePath, new LoadOptions(password))` segítségével, és az előnézeti folyamat ugyanúgy működik.

**K: Támogatja a könyvtár a vektoros formátumokat, például az SVG-t?**  
V: A GroupDocs.Watermark képes SVG oldalakat raszteres képekké renderelni előnézeti célokra, de a natív előnézeti kimenet korlátozott a PNG, JPEG és PDF formátumokra.

**K: Hogyan szabályozhatom a generált képek DPI-jét?**  
V: Állítsd be a `previewOptions.setDpi(300)` (vagy bármely egész szám) hívás előtt a `generatePreview()` metódus előtt, hogy növeld a kép felbontását.

**K: Van korlátozás arra, hogy hány oldalt tudok előnézetben megjeleníteni egy hívásban?**  
V: Nincs szigorú korlát; a könyvtár streameli az oldalakat, így több ezer oldalas dokumentumokat is feldolgozhatsz, csak a kimeneti fájlok lemezterülete korlátozza.

**K: Mi történik, ha a forrásdokumentum sérült?**  
V: A `Watermarker` konstruktor `DocumentCorruptedException`-t dob. Fogd el ezt a kivételt, és naplózd a fájl nevét későbbi elemzés céljából.

---

**Utolsó frissítés:** 2026-12-10  
**Tesztelve ezzel:** GroupDocs.Watermark 24.11 for Java  
**Szerző:** GroupDocs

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

## Kapcsolódó oktatóanyagok

- [Haladó vízjelezési funkciók oktatóanyagok a GroupDocs.Watermark Java-hoz](/watermark/java/advanced-features/)
- [Dokumentum betöltési és mentési műveletek a GroupDocs.Watermark Java-val](/watermark/java/document-loading-saving/)
- [Dokumentum információk kinyerésének oktatóanyagai a GroupDocs.Watermark Java-hoz](/watermark/java/document-information/)