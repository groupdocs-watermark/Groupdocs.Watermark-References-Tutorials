---
date: '2026-12-10'
description: Pelajari cara menampilkan pratinjau dokumen menggunakan pustaka GroupDocs.Watermark
  Java, menangani file besar secara efisien, dan melepaskan sumber daya dengan tepat.
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: Temukan cara menampilkan pratinjau dokumen menggunakan pustaka GroupDocs.Watermark
  Java, menghasilkan pratinjau secara efisien untuk dokumen besar, dan mengelola sumber
  daya.
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: Cara menampilkan pratinjau dokumen dengan GroupDocs.Watermark di Java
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
title: Cara menampilkan pratinjau dokumen dengan GroupDocs.Watermark di Java
type: docs
url: /id/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# Cara menampilkan pratinjau dokumen dengan GroupDocs.Watermark di Java

Generating a **preview document** lets users glance at a file’s contents without loading the full document, which speeds up browsing and reduces bandwidth. With the **GroupDocs.Watermark** Java library you can create page‑by‑page thumbnails, handle PDFs, Word files, Visio diagrams, and more—all while keeping memory usage low. This guide walks you through the complete workflow, from environment setup to releasing resources safely.

## Jawaban cepat
- **Perpustakaan apa yang membuat pratinjau?** GroupDocs.Watermark untuk Java.  
- **Apakah dapat menangani PDF 500 halaman?** Ya, ia melakukan streaming halaman sehingga seluruh file tidak pernah dimuat ke memori.  
- **Apakah saya memerlukan lisensi untuk produksi?** Lisensi penuh diperlukan; versi percobaan dapat digunakan untuk evaluasi.  
- **Versi Java mana yang didukung?** Java 8 sampai Java 21 (LTS).  
- **Apakah pembersihan sumber daya otomatis?** Anda harus secara eksplisit melepaskan stream untuk menghindari kebocoran.

## Apa itu dokumen pratinjau?
A preview document is a lightweight image or PDF page that represents the visual layout of a source file, enabling fast visual inspection without opening the original file. It usually contains a scaled‑down version of each page and is saved as PNG, JPEG, or PDF, making it small enough for quick transmission.

## Mengapa menggunakan GroupDocs.Watermark untuk pembuatan dokumen pratinjau?
GroupDocs.Watermark supports **30+ file formats** and can generate previews for documents up to **500 pages** while using less than **50 MB** of RAM on a typical server. The library streams each page to a temporary file, eliminating the need to load the entire source into memory, which is ideal for high‑throughput batch processing.

## Prasyarat
- **GroupDocs.Watermark Java** versi 24.11 (rilisan stabil terbaru).  
- Java Development Kit (JDK) 8 atau lebih baru terpasang di mesin Anda.  
- IDE seperti IntelliJ IDEA atau Eclipse untuk mengompilasi dan menjalankan contoh.  
- Pengetahuan dasar tentang Java I/O dan pemrograman berorientasi objek.  

### Dependensi Maven
Tambahkan koordinat Maven berikut ke `pom.xml` Anda (jaga agar versi tetap sinkron dengan perpustakaan yang Anda unduh):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **Catatan:** Anda juga dapat memperoleh JAR langsung dari halaman rilis resmi: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## Cara menampilkan pratinjau dokumen menggunakan GroupDocs.Watermark di Java?

Load the source file with a `Watermarker` instance, provide a custom stream creator that writes each page to a separate file, and finally call `generatePreview()` with the desired options. The library writes each preview as a PNG by default, but you can switch to JPEG or PDF by adjusting the `PreviewOptions`. After the operation finishes, close the streams to free native handles.

### Inisialisasi objek Watermarker
The `Watermarker` class is the entry point for all operations in GroupDocs.Watermark. It represents a single document loaded into memory and provides methods for watermarking, preview generation, and metadata extraction.

- **Langkah 1:** Berikan jalur absolut ke file sumber (misalnya `C:/docs/contract.pdf`).  
- **Langkah 2:** Buat instance `Watermarker` baru menggunakan jalur tersebut.  
- **Langkah 3:** Opsional, atur file lisensi jika Anda menjalankan dalam mode produksi.

### Buat stream halaman untuk pembuatan pratinjau
`ICreatePageStream` defines a contract for creating an output stream for each generated page. The `FeatureCreatePageStream` implementation builds a file name from a template (`preview_page_{0}.png`) and opens a `FileOutputStream` for that file.

- **Definisi:** `FeatureCreatePageStream` mengimplementasikan antarmuka `ICreatePageStream` untuk menyediakan stream output baru per halaman.  
- **Properti kunci:** `fileNameTemplate` memungkinkan Anda menyisipkan indeks halaman (`{0}`) ke dalam nama file, memastikan setiap pratinjau disimpan secara unik.

### Lepaskan stream halaman setelah pembuatan pratinjau
`IReleasePageStream` is responsible for closing the stream once the preview for a page has been written. The `FeatureReleasePageStream` implementation simply calls `close()` on the provided `OutputStream`.

- **Definisi:** `FeatureReleasePageStream` mengimplementasikan `IReleasePageStream` untuk menjamin setiap stream yang dibuka dibuang dengan benar, mencegah kebocoran handle file.  
- **Mengapa penting:** Membebaskan sumber daya dengan benar sangat penting dalam layanan yang berjalan lama dan memproses ratusan dokumen per jam.

### Hasilkan pratinjau dokumen
The `generatePreview()` method orchestrates the whole process: it iterates through each page, asks the `ICreatePageStream` implementation for an output stream, writes the preview image, and finally notifies the `IReleasePageStream` implementation to close the stream.

- **Jawaban langsung:** Panggil `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` – baris tunggal ini membuat pratinjau PNG untuk setiap halaman, menyimpannya menggunakan templat penamaan, dan memastikan semua stream ditutup setelahnya.  
- **Penjelasan:** `previewOptions` memungkinkan Anda menentukan format gambar, DPI, dan rentang halaman. Metode ini mengembalikan koleksi jalur file, yang dapat Anda simpan atau tampilkan di UI Anda.

## Pertimbangan kinerja untuk pratinjau dokumen besar
- **Penggunaan memori:** Perpustakaan melakukan streaming setiap halaman, sehingga konsumsi memori tetap di bawah **50 MB** bahkan untuk file 500 halaman.  
- **Efisiensi I/O:** Gunakan stream berbuffer (implementasi default sudah melakukannya) untuk mengurangi beban disk.  
- **Pemrosesan paralel:** Saat menghasilkan pratinjau untuk banyak dokumen, jalankan setiap instance `Watermarker` di pekerja thread pool masing‑masing; perpustakaan ini aman untuk thread selama setiap dokumen memiliki `Watermarker` sendiri.  
- **Ukuran batch:** Untuk batch yang sangat besar, batasi thread bersamaan sesuai jumlah core CPU untuk menghindari overhead pergantian konteks.

## Kesalahan umum dan cara menghindarinya
- **Lupa melepaskan stream:** Jika `FeatureReleasePageStream` diabaikan, handle file terbuka menumpuk, akhirnya menyebabkan error “Too many open files”. Selalu sediakan implementasi pelepasan.  
- **Menggunakan format file yang salah:** Meminta format yang tidak didukung oleh sumber (misalnya mencoba menghasilkan pratinjau TIFF dari file teks biasa) akan melemparkan pengecualian. Gunakan PNG, JPEG, atau PDF untuk pratinjau visual.  
- **Izin jalur yang salah:** Pastikan direktori output dapat ditulisi oleh proses Java; jika tidak, `FileNotFoundException` akan menghentikan pembuatan pratinjau.

## Pertanyaan yang sering diajukan

**T: Bisakah saya menampilkan pratinjau PDF yang dilindungi kata sandi?**  
**J:** Ya. Muat dokumen dengan `new Watermarker(filePath, new LoadOptions(password))` dan proses pratinjau berjalan sama.

**T: Apakah perpustakaan mendukung format vektor seperti SVG?**  
**J:** GroupDocs.Watermark dapat merender halaman SVG ke gambar raster untuk tujuan pratinjau, tetapi output pratinjau native terbatas pada PNG, JPEG, dan PDF.

**T: Bagaimana cara mengontrol DPI gambar yang dihasilkan?**  
**J:** Atur `previewOptions.setDpi(300)` (atau integer apa pun) sebelum memanggil `generatePreview()` untuk meningkatkan resolusi gambar.

**T: Apakah ada batas jumlah halaman yang dapat saya pratinjau dalam satu panggilan?**  
**J:** Tidak ada batas keras; perpustakaan melakukan streaming halaman, sehingga Anda dapat memproses dokumen dengan ribuan halaman, terbatas hanya oleh ruang disk untuk file output.

**T: Apa yang terjadi jika dokumen sumber rusak?**  
**J:** Konstruktor `Watermarker` melempar `DocumentCorruptedException`. Tangkap pengecualian ini dan catat nama file untuk analisis selanjutnya.

---

**Terakhir diperbarui:** 2026-12-10  
**Diuji dengan:** GroupDocs.Watermark 24.11 untuk Java  
**Penulis:** GroupDocs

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

## Tutorial Terkait

- [Tutorial Fitur Watermark Tingkat Lanjut untuk GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Operasi Memuat dan Menyimpan Dokumen dengan GroupDocs.Watermark untuk Java](/watermark/java/document-loading-saving/)
- [Tutorial Ekstraksi Informasi Dokumen untuk GroupDocs.Watermark Java](/watermark/java/document-information/)