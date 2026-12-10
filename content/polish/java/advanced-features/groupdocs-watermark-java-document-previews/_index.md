---
date: '2026-12-10'
description: Dowiedz się, jak podglądać dokument przy użyciu biblioteki GroupDocs.Watermark
  Java, efektywnie obsługiwać duże pliki i prawidłowo zwalniać zasoby.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Odkryj, jak podglądać dokument przy użyciu biblioteki GroupDocs.Watermark
  Java, efektywnie generować podglądy dużych dokumentów i zarządzać zasobami.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Jak podglądać dokument przy użyciu GroupDocs.Watermark w Javie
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
title: Jak podglądać dokument przy użyciu GroupDocs.Watermark w Javie
type: docs
url: /pl/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Jak podglądać dokument przy użyciu GroupDocs.Watermark w Javie

Generowanie **podglądu dokumentu** pozwala użytkownikom szybko zajrzeć do zawartości pliku bez ładowania pełnego dokumentu, co przyspiesza przeglądanie i zmniejsza zużycie pasma. Dzięki bibliotece Java **GroupDocs.Watermark** możesz tworzyć miniatury strona‑po‑stronie, obsługiwać pliki PDF, Word, diagramy Visio i wiele innych — wszystko przy niskim zużyciu pamięci. Ten przewodnik przeprowadzi Cię przez kompletny przepływ pracy, od konfiguracji środowiska po bezpieczne zwalnianie zasobów.

## Szybkie odpowiedzi
- **Jaką bibliotekę tworzy podglądy?** GroupDocs.Watermark for Java.  
- **Czy może obsłużyć pliki PDF o 500 stronach?** Tak, strumieniuje strony, więc cały plik nigdy nie jest ładowany do pamięci.  
- **Czy potrzebna jest licencja do produkcji?** Wymagana jest pełna licencja; wersja próbna działa w celach oceny.  
- **Która wersja Javy jest wspierana?** Java 8 do Java 21 (LTS).  
- **Czy czyszczenie zasobów jest automatyczne?** Musisz jawnie zwolnić strumienie, aby uniknąć wycieków.

## Co to jest podgląd dokumentu?
Podgląd dokumentu to lekki obraz lub strona PDF, która przedstawia wizualny układ pliku źródłowego, umożliwiając szybki podgląd bez otwierania oryginalnego pliku. Zazwyczaj zawiera zmniejszoną wersję każdej strony i jest zapisywany jako PNG, JPEG lub PDF, co czyni go wystarczająco małym do szybkiego przesyłania.

## Dlaczego warto używać GroupDocs.Watermark do generowania podglądu dokumentu?
GroupDocs.Watermark obsługuje **ponad 30 formatów plików** i może generować podglądy dokumentów do **500 stron**, używając mniej niż **50 MB** pamięci RAM na typowym serwerze. Biblioteka strumieniuje każdą stronę do pliku tymczasowego, eliminując potrzebę ładowania całego źródła do pamięci, co jest idealne przy wysokiej przepustowości przetwarzania wsadowego.

## Wymagania wstępne
- **GroupDocs.Watermark Java** wersja 24.11 (najnowsze stabilne wydanie).  
- Java Development Kit (JDK) 8 lub nowszy zainstalowany na Twoim komputerze.  
- IDE, takie jak IntelliJ IDEA lub Eclipse, do kompilacji i uruchamiania przykładu.  
- Podstawowa znajomość Java I/O oraz programowania obiektowego.  

### Zależność Maven
Dodaj następujące współrzędne Maven do swojego `pom.xml` (utrzymaj wersję zgodną z pobraną biblioteką):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Uwaga:** Możesz również pobrać plik JAR bezpośrednio ze strony oficjalnych wydań: [Wydania GroupDocs.Watermark dla Java](https://releases.groupdocs.com/watermark/java/).

## Jak podglądać dokument przy użyciu GroupDocs.Watermark w Javie?

Załaduj plik źródłowy przy użyciu instancji `Watermarker`, podaj własny twórcę strumieni, który zapisuje każdą stronę do osobnego pliku, a na koniec wywołaj `generatePreview()` z żądanymi opcjami. Biblioteka zapisuje każdy podgląd domyślnie jako PNG, ale możesz przełączyć na JPEG lub PDF, dostosowując `PreviewOptions`. Po zakończeniu operacji zamknij strumienie, aby zwolnić natywne uchwyty.

### Inicjalizacja obiektu Watermarker
Klasa `Watermarker` jest punktem wejścia dla wszystkich operacji w GroupDocs.Watermark. Reprezentuje pojedynczy dokument załadowany do pamięci i udostępnia metody do dodawania znaków wodnych, generowania podglądów oraz wyodrębniania metadanych.

- **Krok 1:** Podaj pełną ścieżkę do pliku źródłowego (np. `C:/docs/contract.pdf`).  
- **Krok 2:** Utwórz nową instancję `Watermarker` używając tej ścieżki.  
- **Krok 3:** Opcjonalnie ustaw plik licencji, jeśli działasz w trybie produkcyjnym.

### Utwórz strumień strony do generowania podglądu
`ICreatePageStream` definiuje kontrakt tworzenia strumienia wyjściowego dla każdej wygenerowanej strony. Implementacja `FeatureCreatePageStream` buduje nazwę pliku na podstawie szablonu (`preview_page_{0}.png`) i otwiera `FileOutputStream` dla tego pliku.

- **Definicja:** `FeatureCreatePageStream` implementuje interfejs `ICreatePageStream`, aby dostarczyć nowy strumień wyjściowy dla każdej strony.  
- **Kluczowa właściwość:** `fileNameTemplate` pozwala wstawić indeks strony (`{0}`) do nazwy pliku, zapewniając unikalne zapisywanie każdego podglądu.

### Zwolnij strumień strony po utworzeniu podglądu
`IReleasePageStream` jest odpowiedzialny za zamknięcie strumienia po zapisaniu podglądu strony. Implementacja `FeatureReleasePageStream` po prostu wywołuje `close()` na przekazanym `OutputStream`.

- **Definicja:** `FeatureReleasePageStream` implementuje `IReleasePageStream`, aby zapewnić prawidłowe zwolnienie każdego otwartego strumienia, zapobiegając wyciekom uchwytów plików.  
- **Dlaczego to ważne:** Prawidłowe zwalnianie zasobów jest kluczowe w długotrwałych usługach przetwarzających setki dokumentów na godzinę.

### Generuj podgląd dokumentu
Metoda `generatePreview()` koordynuje cały proces: iteruje po każdej stronie, żąda od implementacji `ICreatePageStream` strumienia wyjściowego, zapisuje obraz podglądu, a na końcu powiadamia implementację `IReleasePageStream`, aby zamknąć strumień.

- **Bezpośrednia odpowiedź:** Wywołaj `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` – ta pojedyncza linia tworzy podglądy PNG dla każdej strony, zapisuje je przy użyciu szablonu nazewnictwa i zapewnia zamknięcie wszystkich strumieni po zakończeniu.  
- **Wyjaśnienie:** `previewOptions` pozwala określić format obrazu, DPI oraz zakres stron. Metoda zwraca kolekcję ścieżek plików, które możesz przechowywać lub wyświetlać w interfejsie użytkownika.

## Wskazówki dotyczące wydajności przy podglądzie dużych dokumentów
- **Zużycie pamięci:** Biblioteka strumieniuje każdą stronę, więc zużycie pamięci pozostaje poniżej **50 MB**, nawet dla plików o 500 stronach.  
- **Wydajność I/O:** Używaj buforowanych strumieni (domyślna implementacja już to robi), aby zmniejszyć obciążenie dysku.  
- **Przetwarzanie równoległe:** Generując podglądy wielu dokumentów, uruchamiaj każdą instancję `Watermarker` w osobnym wątku z puli; biblioteka jest bezpieczna wątkowo, o ile każdy dokument ma własny `Watermarker`.  
- **Rozmiar partii:** Dla bardzo dużych partii ogranicz liczbę równoczesnych wątków do liczby rdzeni CPU, aby uniknąć narzutu przełączania kontekstów.

## Typowe pułapki i jak ich unikać
- **Zapominanie o zwolnieniu strumieni:** Jeśli pominięto `FeatureReleasePageStream`, otwarte uchwyty plików się gromadzą, co ostatecznie prowadzi do błędów „Too many open files”. Zawsze dostarczaj implementację zwalniania.  
- **Używanie niewłaściwego formatu pliku:** Żądanie formatu nieobsługiwanego przez źródło (np. próba wygenerowania podglądu TIFF z pliku tekstowego) spowoduje wyjątek. Trzymaj się PNG, JPEG lub PDF dla podglądów wizualnych.  
- **Nieprawidłowe uprawnienia ścieżki:** Upewnij się, że katalog wyjściowy jest zapisywalny dla procesu Java; w przeciwnym razie `FileNotFoundException` przerwie generowanie podglądu.

## Najczęściej zadawane pytania

**P: Czy mogę podglądać chronione hasłem pliki PDF?**  
O: Tak. Załaduj dokument przy użyciu `new Watermarker(filePath, new LoadOptions(password))`, a proces podglądu działa tak samo.

**P: Czy biblioteka obsługuje formaty wektorowe, takie jak SVG?**  
O: GroupDocs.Watermark może renderować strony SVG do obrazów rastrowych w celach podglądu, ale natywny format wyjściowy podglądu jest ograniczony do PNG, JPEG i PDF.

**P: Jak kontrolować DPI generowanych obrazów?**  
O: Ustaw `previewOptions.setDpi(300)` (lub dowolną liczbę całkowitą) przed wywołaniem `generatePreview()`, aby zwiększyć rozdzielczość obrazu.

**P: Czy istnieje limit liczby stron, które mogę podglądać w jednym wywołaniu?**  
O: Nie ma sztywnego limitu; biblioteka strumieniuje strony, więc możesz przetwarzać dokumenty z tysiącami stron, ograniczone jedynie przez miejsce na dysku dla plików wyjściowych.

**P: Co się stanie, jeśli dokument źródłowy jest uszkodzony?**  
O: Konstruktor `Watermarker` rzuca `DocumentCorruptedException`. Przechwyć ten wyjątek i zaloguj nazwę pliku do późniejszej analizy.

---

**Ostatnia aktualizacja:** 2026-12-10  
**Testowano z:** GroupDocs.Watermark 24.11 for Java  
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

## Powiązane samouczki

- [Zaawansowane samouczki funkcji znaków wodnych dla GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Operacje ładowania i zapisywania dokumentów z GroupDocs.Watermark dla Java](/watermark/java/document-loading-saving/)
- [Samouczki wyodrębniania informacji o dokumencie dla GroupDocs.Watermark Java](/watermark/java/document-information/)