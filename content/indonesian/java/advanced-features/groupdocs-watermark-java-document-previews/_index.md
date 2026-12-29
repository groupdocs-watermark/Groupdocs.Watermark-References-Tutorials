---
date: '2026-12-27'
description: Pelajari cara membuat pratinjau dokumen java dengan GroupDocs.Watermark
  untuk Java. Hasilkan pratinjau cepat dan berkualitas tinggi untuk PDF, DOCX, dan
  gambar.
keywords:
- create document preview java
- GroupDocs.Watermark Java
- Java document preview generation
lastmod: '2026-12-27'
og_description: Buat pratinjau dokumen java menggunakan GroupDocs.Watermark untuk
  Java. Panduan ini menunjukkan cara penyiapan, penanganan aliran, dan tips kinerja
  dalam tutorial singkat.
og_image_alt: Guide to generating document previews in Java with GroupDocs.Watermark
og_title: Cara membuat pratinjau dokumen java dengan GroupDocs.Watermark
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
title: Cara membuat pratinjau dokumen java menggunakan GroupDocs.Watermark
type: docs
url: /id/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Cara membuat preview dokumen java menggunakan GroupDocs.Watermark

Membuat alur kerja **create document preview java** sangat penting untuk setiap sistem yang perlu menampilkan thumbnail atau sekilas file tanpa memuat seluruh dokumen. Dalam panduan ini Anda akan menemukan bagaimana GroupDocs.Watermark untuk Java memungkinkan Anda menghasilkan preview halaman demi halaman secara efisien, mengelola aliran (streams) dengan aman, dan menjaga penggunaan memori tetap rendah.

## Jawaban Cepat
- **Perpustakaan mana yang mendukung pembuatan preview?** GroupDocs.Watermark for Java.
- **Apa versi minimum Java?** JDK 8 or higher.
- **Apakah saya memerlukan lisensi untuk preview?** A trial works, but a full license removes evaluation limits.
- **Bisakah saya preview PDF, DOCX, dan gambar?** Yes – the library handles 30+ formats.
- **Seberapa cepat pembuatan preview?** Up to 15 pages/second on a typical server‑grade VM.

## Apa itu create document preview java?
Frasa **create document preview java** mengacu pada pembuatan representasi gambar atau PDF ringan dari setiap halaman dokumen sumber secara langsung dari kode Java. Ini memungkinkan tampilan thumbnail cepat di portal web, sistem CMS, atau penampil desktop tanpa membuka file asli.

## Mengapa menggunakan GroupDocs.Watermark untuk pembuatan preview?
GroupDocs.Watermark mendukung **50+ format input dan output**, memproses dokumen hingga **500 halaman** tanpa memuat seluruh file ke memori, dan dapat menghasilkan preview dalam **kurang dari 0,07 detik per halaman** pada perangkat keras standar. Manfaat terukur ini menjadikannya pilihan utama untuk solusi manajemen dokumen dengan throughput tinggi.

## Prasyarat

Sebelum Anda memulai, pastikan Anda memiliki:

1. **GroupDocs.Watermark Java v24.11** (or newer).  
2. **JDK 8+** diinstal dan dikonfigurasi di IDE Anda (IntelliJ IDEA, Eclipse, dll.).  
3. Pengetahuan dasar Java – file I/O, pemrograman berorientasi objek, dan familiaritas dengan Maven/Gradle.  

## Menyiapkan GroupDocs.Watermark untuk Java

Tambahkan pustaka ke proyek Anda menggunakan Maven:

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

Anda juga dapat mengunduh JAR langsung dari halaman rilis resmi:  
[GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/)

### Akuisisi Lisensi

Untuk membuka semua kemampuan preview, Anda memerlukan kunci lisensi. Pilihannya meliputi:

- **Free trial** – terbatas pada 5 preview per dokumen.  
- **Temporary license** – evaluasi fitur lengkap selama 30 hari.  
- **Commercial license** – penggunaan tanpa batas dan dukungan prioritas.

## Panduan Implementasi

### Cara menginisialisasi Watermarker?

Buat instance `Watermarker` yang memuat file sumber dan menyiapkannya untuk operasi selanjutnya. Objek ini merupakan titik masuk untuk semua fitur watermarking dan preview.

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

**Direct answer:**  
Instansiasi `Watermarker` dengan jalur lengkap ke file sumber Anda, kemudian Anda dapat memanggil metode preview atau watermark apa pun pada instance tersebut. Konstruktor memvalidasi format dan menyiapkan aliran internal, sehingga tidak diperlukan pengaturan tambahan.

### Cara membuat aliran halaman untuk pembuatan preview?

Anda harus menyediakan implementasi khusus `ICreatePageStream` agar pustaka mengetahui ke mana menulis file preview setiap halaman.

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

**Direct answer:**  
Implementasikan `ICreatePageStream` (misalnya, `FeatureCreatePageStream`) untuk mengembalikan `OutputStream` baru untuk setiap halaman, menggunakan templat penamaan seperti `preview_page_%d.png`. Ini memungkinkan mesin preview menulis setiap halaman ke file terpisah secara otomatis.

### Cara melepaskan aliran halaman?

Setelah file preview ditulis, Anda harus menutup aliran untuk membebaskan sumber daya sistem. Implementasikan `IReleasePageStream` untuk tujuan ini.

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

**Direct answer:**  
Buat kelas yang mengimplementasikan `IReleasePageStream` (misalnya, `FeatureReleasePageStream`) dan tutup `OutputStream` yang diberikan dalam metode `releasePageStream`. Ini menjamin bahwa handle file dilepaskan segera, mencegah kebocoran memori.

### Cara menghasilkan preview dokumen?

Dengan `Watermarker`, `FeatureCreatePageStream`, dan `FeatureReleasePageStream` siap, panggil API preview. Pustaka akan iterasi melalui setiap halaman, memanggil handler aliran Anda, dan menulis file preview.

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

**Direct answer:**  
Panggil `watermarker.generatePreview(options)` dimana `options` berisi implementasi kustom `createPageStream` dan `releasePageStream` Anda. Metode ini menulis file preview untuk setiap halaman, menggunakan pola penamaan yang Anda definisikan, dan secara otomatis melepaskan setiap aliran setelah penulisan.

## Aplikasi Praktis

Membuat preview sangat berguna dalam banyak skenario dunia nyata:

- **PDF viewer apps** – menampilkan strip thumbnail tanpa memuat PDF penuh.  
- **Content management systems** – memungkinkan editor menelusuri isi dokumen dengan cepat.  
- **Cloud storage platforms** – menyediakan daftar file visual untuk perpustakaan tipe campuran.  

## Pertimbangan Kinerja

Saat meningkatkan skala pembuatan preview, perhatikan tips berikut:

- **Memory usage** – alirkan setiap halaman secara individual; jangan pernah memuat seluruh dokumen ke memori.  
- **I/O optimization** – bungkus `FileOutputStream` dalam `BufferedOutputStream` untuk penulisan lebih cepat.  
- **Parallel processing** – proses beberapa dokumen secara bersamaan menggunakan `ExecutorService` Java untuk meningkatkan throughput pada server multi‑core.

## Kesimpulan

Anda kini memiliki pendekatan lengkap dan siap produksi untuk **create document preview java** menggunakan GroupDocs.Watermark. Dengan menginisialisasi `Watermarker`, menyediakan handler aliran khusus, dan memanggil `generatePreview`, Anda dapat menghasilkan preview halaman berkualitas tinggi secara skala sambil menjaga konsumsi sumber daya tetap rendah.

## Pertanyaan yang Sering Diajukan

**Q: Bisakah saya menghasilkan preview untuk file yang dilindungi kata sandi?**  
A: Ya. Berikan kata sandi ke konstruktor `Watermarker`; pustaka akan mendekripsi dokumen sebelum membuat preview.

**Q: Format gambar apa yang didukung untuk output preview?**  
A: PNG, JPEG, BMP, dan TIFF didukung secara native; Anda dapat memilih format melalui `GeneratePreviewOptions`.

**Q: Bagaimana cara membatasi pembuatan preview ke halaman tertentu?**  
A: Gunakan `options.setStartPage(int)` dan `options.setEndPage(int)` untuk menentukan rentang halaman.

**Q: Apakah ada cara untuk memproses banyak dokumen secara batch secara otomatis?**  
A: Bungkus kode preview dalam loop atau gunakan parallel streams Java untuk memproses koleksi jalur file secara bersamaan.

**Q: Versi GroupDocs.Watermark apa yang diperlukan?**  
A: Versi 24.11 atau lebih baru; mencakup perbaikan kinerja dan dukungan untuk format file terbaru.

---

**Terakhir Diperbarui:** 2026-12-27  
**Diuji Dengan:** GroupDocs.Watermark Java v24.11  
**Penulis:** GroupDocs

## Tutorial Terkait

- [Operasi Memuat dan Menyimpan Dokumen dengan GroupDocs.Watermark untuk Java](/watermark/java/document-loading-saving/)
- [Tutorial Ekstraksi Informasi Dokumen untuk GroupDocs.Watermark Java](/watermark/java/document-information/)
- [Tutorial Fitur Watermark Tingkat Lanjut untuk GroupDocs.Watermark Java](/watermark/java/advanced-features/)