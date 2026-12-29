---
date: '2026-12-21'
description: Pelajari cara menambahkan watermark ke diagram Anda menggunakan GroupDocs.Watermark
  untuk Java. Panduan ini mencakup penyiapan, implementasi, dan aplikasi praktis.
keywords:
- text watermarks in Java
- add text watermark to diagram
- GroupDocs Watermark for Java setup
- how to add watermark
- apply text watermark
lastmod: '2026-12-21'
og_description: Pelajari cara menambahkan watermark ke diagram menggunakan GroupDocs.Watermark
  untuk Java. Ikuti petunjuk langkah demi langkah, potongan kode, dan praktik terbaik.
og_image_alt: Guide showing Java code that adds a text watermark to a diagram with
  GroupDocs.Watermark
og_title: Cara menambahkan watermark dengan GroupDocs.Watermark di Java
schemas:
- author: GroupDocs
  dateModified: '2026-12-21'
  description: Learn how to add watermark to your diagrams using GroupDocs.Watermark
    for Java. This guide covers setup, implementation, and practical applications.
  headline: How to add watermark with GroupDocs.Watermark in Java
  type: TechArticle
- description: Learn how to add watermark to your diagrams using GroupDocs.Watermark
    for Java. This guide covers setup, implementation, and practical applications.
  name: How to add watermark with GroupDocs.Watermark in Java
  steps:
  - name: load your diagram
    text: The `DiagramLoadOptions` class tells the SDK how to interpret the source
      file. It defines format‑specific settings such as page size handling and whether
      to preserve original metadata. Here, `inputFilePath` points to the diagram you
      want to protect (e.g., `/files/architecture.vdx`).
  - name: initialise the text watermark
    text: '`TextWatermark` encapsulates the visible text, font, color, and rotation
      you desire. You can also set opacity and background fill to ensure readability.
      You can change `fontFamily`, `fontSize`, `color`, and `rotationAngle` to match
      your branding guidelines.'
  - name: apply the watermark to the diagram
    text: The `Watermarker` object orchestrates the insertion. By targeting `PageBackground`,
      the watermark sits behind existing shapes, preserving readability. This call
      adds the watermark to **every page** of the diagram. To target specific pages,
      adjust the `PageNumber` collection accordingly.
  - name: save and close
    text: Persist the changes and release resources. Closing the `Watermarker` frees
      native memory and ensures the output file is written correctly. After saving,
      the output file contains the embedded text watermark and can be shared safely.
  type: HowTo
- questions:
  - answer: Yes, it supports over 70 formats, including PDF, DOCX, PPTX, and common
      image types.
    question: Can GroupDocs.Watermark handle other file types besides diagrams?
  - answer: No hard limit, but adding more than 20 watermarks may increase processing
      time proportionally.
    question: Is there a limit to the number of watermarks per document?
  - answer: Use the `Watermarker.search()` method to locate existing watermarks and
      call `remove()` on each result.
    question: How do I remove a watermark that was added programmatically?
  - answer: Absolutely—set the `pages` collection on the `WatermarkOptions` object
      to the desired page numbers.
    question: Can I apply a watermark to only selected pages?
  - answer: Verify that you targeted the correct `PageSide` (background vs. foreground)
      and that the font color contrasts with the page background.
    question: What should I do if the watermark does not appear after saving?
  type: FAQPage
tags:
- watermark diagrams
- GroupDocs.Watermark
- Java document security
title: Cara menambahkan watermark dengan GroupDocs.Watermark di Java
type: docs
url: /id/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/
weight: 1
---

# Cara menambahkan watermark dengan GroupDocs.Watermark di Java

Dalam proyek perangkat lunak modern, melindungi hak kekayaan intelektual adalah prioritas utama. **How to add watermark** pada diagram memastikan desain Anda tetap dapat diidentifikasi, mencegah penggunaan tidak sah, dan memperkuat kehadiran merek. Tutorial ini memandu Anda melalui proses lengkap— mulai dari penyiapan lingkungan hingga menerapkan watermark teks yang dapat disesuaikan— menggunakan GroupDocs.Watermark untuk Java.

## Jawaban Cepat
- **What is the first step?** Tambahkan GroupDocs.Watermark ke proyek Maven Anda.  
- **Which class loads a diagram?** `DiagramLoadOptions`.  
- **How many lines of code are needed to apply a watermark?** Hanya tiga pernyataan singkat setelah memuat file.  
- **Can I control color and rotation?** Ya, API `TextWatermark` memungkinkan Anda mengatur font, warna, opasitas, dan sudut.  
- **Is a license required for production?** Lisensi permanen disarankan; percobaan sementara dapat digunakan untuk evaluasi.

## Apa itu cara menambahkan watermark?
*How to add watermark* mengacu pada proses programatik menyisipkan teks yang terlihat ke halaman dokumen sehingga tanda tersebut tetap ada pada salinan dan cetakan. Dengan menggunakan GroupDocs.Watermark, Anda dapat melakukan ini di Java dengan hanya beberapa panggilan API. Watermark menjadi bagian dari struktur file, sehingga sulit dihapus tanpa meninggalkan artefak, dan tetap terlihat baik dalam versi digital maupun cetak.

## Mengapa menggunakan GroupDocs.Watermark untuk Java?
GroupDocs.Watermark mendukung **lebih dari 70 format input dan output**, termasuk VDX, VSDX, SVG, dan tipe gambar populer. Ia dapat memproses diagram ratusan halaman tanpa memuat seluruh file ke memori, memberikan **kecepatan throughput hingga 30 % lebih cepat** dibandingkan teknik overlay gambar manual. Selain itu, perpustakaan ini menawarkan kontrol detail atas tampilan watermark, pemrosesan batch, dan kompatibilitas lintas platform, yang menjadikannya ideal untuk proyek berskala perusahaan.

## Prasyarat
- Java Development Kit (JDK) 8 atau yang lebih baru.  
- Sebuah IDE seperti IntelliJ IDEA atau Eclipse.  
- Familiaritas dasar dengan sintaks Java dan manajemen dependensi Maven.

### Perpustakaan dan dependensi yang diperlukan
Tambahkan artefak Maven GroupDocs.Watermark ke `pom.xml` Anda:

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

Jika Anda lebih suka mengunduh secara manual, dapatkan binary dari halaman rilis resmi [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/) dan tambahkan ke classpath proyek Anda.

### Akuisisi lisensi
Mulailah dengan percobaan gratis dengan mengunduh kunci sementara dari [GroupDocs.Trial Licensing](https://purchase.groupdocs.com/temporary-license/). Untuk penggunaan produksi, beli lisensi penuh dan muat seperti ditunjukkan di bawah:

```java
License license = new License();
license.setLicense("path/to/license/file");
```

## Cara menambahkan watermark ke halaman diagram?
Muat diagram Anda, buat watermark teks, dan terapkan—semua dalam tiga langkah sederhana. Alur kerja singkat ini memungkinkan Anda melindungi satu file atau mengintegrasikan watermark ke dalam pipeline otomatis yang menangani puluhan atau ratusan diagram per hari.

### Langkah 1: muat diagram Anda
Kelas `DiagramLoadOptions` memberi tahu SDK cara menafsirkan file sumber. Ia mendefinisikan pengaturan spesifik format seperti penanganan ukuran halaman dan apakah mempertahankan metadata asli.

```java
String inputFilePath = "YOUR_DOCUMENT_DIRECTORY/diagram.vsdx";
Watermarker watermarker = new Watermarker(inputFilePath, new DiagramLoadOptions());
```

Di sini, `inputFilePath` menunjuk ke diagram yang ingin Anda lindungi (mis., `/files/architecture.vdx`).

### Langkah 2: inisialisasi watermark teks
`TextWatermark` mengenkapsulasi teks yang terlihat, font, warna, dan rotasi yang Anda inginkan. Anda juga dapat mengatur opasitas dan isi latar belakang untuk memastikan keterbacaan.

```java
TextWatermark textWatermark = new TextWatermark("Test watermark", new Font("Arial", 36));
textWatermark.setColor(Color.getBlue());
textWatermark.setBackground(false);
textWatermark.setRotationAngle(-45);
```

Anda dapat mengubah `fontFamily`, `fontSize`, `color`, dan `rotationAngle` agar sesuai dengan pedoman merek Anda.

### Langkah 3: terapkan watermark ke diagram
Objek `Watermarker` mengatur penyisipan. Dengan menargetkan `PageBackground`, watermark berada di belakang bentuk yang ada, menjaga keterbacaan.

```java
DiagramShapeWatermarkOptions options = new DiagramShapeWatermarkOptions();
options.setPlacement(DiagramWatermarkPlacementType.Background);
watermarker.add(textWatermark, options);
```

Pemanggilan ini menambahkan watermark ke **setiap halaman** diagram. Untuk menargetkan halaman tertentu, sesuaikan koleksi `PageNumber` sesuai kebutuhan.

### Langkah 4: simpan dan tutup
Simpan perubahan dan bebaskan sumber daya. Menutup `Watermarker` membebaskan memori native dan memastikan file output ditulis dengan benar.

```java
String outputFilePath = "YOUR_OUTPUT_DIRECTORY/watermarked_diagram.vsdx";
watermarker.save(outputFilePath);
watermarker.close();
```

Setelah disimpan, file output berisi watermark teks yang disematkan dan dapat dibagikan dengan aman.

## Kesalahan umum dan pemecahan masalah
- **File‑path errors** – Verifikasi bahwa path bersifat absolut atau relatif dengan benar terhadap direktori kerja.  
- **Version mismatches** – Pastikan Anda menggunakan GroupDocs.Watermark 24.5 atau yang lebih baru; rilis lama mungkin tidak memiliki `DiagramLoadOptions`.  
- **Opacity not visible** – Tingkatkan nilai `opacity` (rentang 0‑1) jika watermark terlalu menyatu dengan latar belakang terang.

## Aplikasi praktis
1. **Secure design assets** – Mencegah kompetitor menggunakan kembali flowchart kepemilikan.  
2. **Brand reinforcement** – Menyematkan nama perusahaan atau logo pada semua diagram yang diekspor.  
3. **Collaboration tracking** – Menambahkan inisial pengguna atau cap waktu untuk menunjukkan siapa yang mengedit setiap versi.

## Pertimbangan kinerja
- Lepaskan instance `Watermarker` segera untuk membebaskan sumber daya native.  
- Jaga teks watermark tetap singkat; string panjang meningkatkan waktu render hingga 15 %.  
- Uji pada sampel representatif sebelum memproses batch ribuan file.

## Sumber daya
- **Documentation** – Panduan penggunaan detail dan detail API tersedia di [Documentation](https://docs.groupdocs.com/watermark/java/).  
- **API Reference** – Jelajahi daftar lengkap metode dan hierarki kelas di [API Reference](https://reference.groupdocs.com/watermark/java).  
- **Download Latest Version** – Dapatkan build perpustakaan terbaru dari halaman [Download Latest Version](https://releases.groupdocs.com/watermark/java/).  
- **GitHub Repository** – Lihat kode sumber, laporkan masalah, dan berkontribusi melalui [GitHub Repository](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java).  
- **Free Support Forum** – Ajukan pertanyaan dan bagikan solusi di [Free Support Forum](https://forum.groupdocs.com/c/watermark/10).

## Kesimpulan
Anda kini mengetahui **how to add watermark** ke halaman diagram menggunakan GroupDocs.Watermark untuk Java. Pendekatan ini memberi Anda kontrol detail atas tampilan, mendukung berbagai format diagram, dan skalabel secara efisien untuk beban kerja besar.

### Langkah selanjutnya
- Jelajahi watermark berbasis gambar untuk branding visual.  
- Gabungkan watermark teks dan gambar untuk keamanan berlapis.  
- Integrasikan alur kerja ke pipeline CI/CD untuk secara otomatis melindungi diagram yang dihasilkan.

## Pertanyaan yang sering diajukan

**Q: Can GroupDocs.Watermark handle other file types besides diagrams?**  
A: Ya, ia mendukung lebih dari 70 format, termasuk PDF, DOCX, PPTX, dan tipe gambar umum.

**Q: Is there a limit to the number of watermarks per document?**  
A: Tidak ada batas keras, tetapi menambahkan lebih dari 20 watermark dapat meningkatkan waktu pemrosesan secara proporsional.

**Q: How do I remove a watermark that was added programmatically?**  
A: Gunakan metode `Watermarker.search()` untuk menemukan watermark yang ada dan panggil `remove()` pada setiap hasil.

**Q: Can I apply a watermark to only selected pages?**  
A: Tentu—atur koleksi `pages` pada objek `WatermarkOptions` ke nomor halaman yang diinginkan.

**Q: What should I do if the watermark does not appear after saving?**  
A: Verifikasi bahwa Anda menargetkan `PageSide` yang tepat (background vs. foreground) dan bahwa warna font kontras dengan latar belakang halaman.

---

**Terakhir Diperbarui:** 2026-12-21  
**Diuji Dengan:** GroupDocs.Watermark 24.5 for Java  
**Penulis:** GroupDocs

## Tutorial Terkait

- [Panduan Menambahkan Watermark ke Diagram Menggunakan GroupDocs.Watermark untuk Java](/watermark/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/)
- [Cara Menambahkan Watermark Teks ke PDF Menggunakan GroupDocs.Watermark untuk Java: Panduan Langkah demi Langkah](/watermark/java/pdf-document-watermarking/add-text-watermark-pdf-groupdocs-java/)
- [Menambahkan dan Mengunci Watermark Teks dalam Dokumen Word Menggunakan Java: Panduan Komprehensif dengan GroupDocs.Watermark](/watermark/java/word-processing-document-watermarking/add-lock-text-watermark-word-java-groupdocs/)