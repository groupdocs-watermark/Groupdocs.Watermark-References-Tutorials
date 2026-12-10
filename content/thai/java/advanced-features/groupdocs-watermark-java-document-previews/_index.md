---
date: '2026-12-10'
description: เรียนรู้วิธีแสดงตัวอย่างเอกสารโดยใช้ไลบรารี GroupDocs.Watermark Java
  จัดการไฟล์ขนาดใหญ่อย่างมีประสิทธิภาพและปล่อยทรัพยากรอย่างถูกต้อง
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: ค้นพบวิธีแสดงตัวอย่างเอกสารโดยใช้ไลบรารี GroupDocs.Watermark Java
  สร้างตัวอย่างอย่างมีประสิทธิภาพสำหรับเอกสารขนาดใหญ่และจัดการทรัพยากร
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: วิธีแสดงตัวอย่างเอกสารด้วย GroupDocs.Watermark ใน Java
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
title: วิธีแสดงตัวอย่างเอกสารด้วย GroupDocs.Watermark ใน Java
type: docs
url: /th/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# วิธีดูตัวอย่างเอกสารด้วย GroupDocs.Watermark ใน Java

การสร้าง **preview document** ช่วยให้ผู้ใช้สามารถมองเนื้อหาไฟล์ได้อย่างรวดเร็วโดยไม่ต้องโหลดเอกสารเต็ม ซึ่งทำให้การเรียกดูเร็วขึ้นและลดการใช้แบนด์วิธ ด้วยไลบรารี **GroupDocs.Watermark** สำหรับ Java คุณสามารถสร้างภาพย่อหน้า‑ต่อหน้า, จัดการ PDF, ไฟล์ Word, แผนภาพ Visio และอื่น ๆ — ทั้งหมดนี้โดยใช้หน่วยความจำต่ำ คู่มือนี้จะพาคุณผ่านขั้นตอนทั้งหมด ตั้งแต่การตั้งค่าสภาพแวดล้อมจนถึงการปล่อยทรัพยากรอย่างปลอดภัย

## คำตอบสั้น
- **ไลบรารีใดสร้างตัวอย่าง?** GroupDocs.Watermark for Java.  
- **สามารถจัดการ PDF ขนาด 500 หน้าได้หรือไม่?** ใช่, มันสตรีมแต่ละหน้าเพื่อให้ไฟล์ทั้งหมดไม่ต้องโหลดเข้าสู่หน่วยความจำ.  
- **ต้องการไลเซนส์สำหรับการใช้งานจริงหรือไม่?** จำเป็นต้องมีไลเซนส์เต็ม; เวอร์ชันทดลองสามารถใช้สำหรับการประเมินได้.  
- **รองรับเวอร์ชัน Java ใด?** Java 8 through Java 21 (LTS).  
- **การทำความสะอาดทรัพยากรเป็นอัตโนมัติหรือไม่?** คุณต้องปล่อยสตรีมอย่างชัดเจนเพื่อหลีกเลี่ยงการรั่วไหล.

## preview document คืออะไร?
preview document คือภาพหรือหน้า PDF ขนาดเบาที่แสดงการจัดวางภาพของไฟล์ต้นฉบับ, ทำให้สามารถตรวจสอบภาพได้อย่างรวดเร็วโดยไม่ต้องเปิดไฟล์ต้นฉบับ. มักจะมีเวอร์ชันย่อของแต่ละหน้าและบันทึกเป็น PNG, JPEG, หรือ PDF ทำให้มีขนาดเล็กพอสำหรับการส่งต่ออย่างรวดเร็ว.

## ทำไมต้องใช้ GroupDocs.Watermark สำหรับการสร้าง preview document?
GroupDocs.Watermark รองรับ **30+ รูปแบบไฟล์** และสามารถสร้าง preview สำหรับเอกสารได้ถึง **500 หน้า** ในขณะที่ใช้หน่วยความจำน้อยกว่า **50 MB** บนเซิร์ฟเวอร์ทั่วไป ไลบรารีสตรีมแต่ละหน้าไปยังไฟล์ชั่วคราว, ทำให้ไม่จำเป็นต้องโหลดแหล่งข้อมูลทั้งหมดเข้าสู่หน่วยความจำ, ซึ่งเหมาะสำหรับการประมวลผลแบบแบตช์ที่มีปริมาณสูง.

## ข้อกำหนดเบื้องต้น
- **GroupDocs.Watermark Java** version 24.11 (รุ่นเสถียรล่าสุด).  
- Java Development Kit (JDK) 8 หรือใหม่กว่า ติดตั้งบนเครื่องของคุณ.  
- IDE เช่น IntelliJ IDEA หรือ Eclipse สำหรับคอมไพล์และรันตัวอย่าง.  
- ความรู้พื้นฐานเกี่ยวกับ Java I/O และการเขียนโปรแกรมเชิงวัตถุ.  

### การพึ่งพา Maven
เพิ่มพิกัด Maven ต่อไปนี้ในไฟล์ `pom.xml` ของคุณ (รักษาเวอร์ชันให้สอดคล้องกับไลบรารีที่คุณดาวน์โหลด):

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **หมายเหตุ:** คุณสามารถรับไฟล์ JAR โดยตรงจากหน้าปล่อยอย่างเป็นทางการ: [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## วิธีดูตัวอย่างเอกสารด้วย GroupDocs.Watermark ใน Java?

โหลดไฟล์ต้นฉบับด้วยอินสแตนซ์ `Watermarker`, ให้ผู้สร้างสตรีมแบบกำหนดเองที่เขียนแต่ละหน้าไปยังไฟล์แยก, และสุดท้ายเรียก `generatePreview()` พร้อมตัวเลือกที่ต้องการ. ไลบรารีจะเขียน preview แต่ละไฟล์เป็น PNG โดยค่าเริ่มต้น, แต่คุณสามารถเปลี่ยนเป็น JPEG หรือ PDF ได้โดยปรับ `PreviewOptions`. หลังจากการดำเนินการเสร็จสิ้น, ปิดสตรีมเพื่อปล่อย native handles.

### เริ่มต้นอ็อบเจ็กต์ Watermarker
`Watermarker` class เป็นจุดเริ่มต้นสำหรับการดำเนินการทั้งหมดใน GroupDocs.Watermark. มันแทนเอกสารเดียวที่โหลดเข้าสู่หน่วยความจำและให้เมธอดสำหรับการใส่น้ำหนัก, การสร้าง preview, และการสกัด metadata.

- **ขั้นตอนที่ 1:** ระบุพาธเต็มของไฟล์ต้นฉบับ (เช่น `C:/docs/contract.pdf`).  
- **ขั้นตอนที่ 2:** สร้างอินสแตนซ์ `Watermarker` ใหม่โดยใช้พาธนั้น.  
- **ขั้นตอนที่ 3:** ตั้งค่าไฟล์ไลเซนส์ (ถ้ามี) หากคุณกำลังทำงานในโหมดการผลิต.

### สร้างสตรีมหน้าเพื่อการสร้าง preview
`ICreatePageStream` กำหนดสัญญาสำหรับการสร้าง output stream สำหรับแต่ละหน้าที่สร้าง. การทำงานของ `FeatureCreatePageStream` สร้างชื่อไฟล์จากเทมเพลต (`preview_page_{0}.png`) และเปิด `FileOutputStream` สำหรับไฟล์นั้น.

- **คำนิยาม:** `FeatureCreatePageStream` implements the `ICreatePageStream` interface เพื่อให้ output stream ใหม่สำหรับแต่ละหน้า.  
- **คุณสมบัติสำคัญ:** `fileNameTemplate` ให้คุณใส่ดัชนีหน้า (`{0}`) ลงในชื่อไฟล์, ทำให้แต่ละ preview ถูกบันทึกอย่างเป็นเอกลักษณ์.

### ปล่อยสตรีมหน้าหลังการสร้าง preview
`IReleasePageStream` มีหน้าที่ปิดสตรีมเมื่อ preview ของหน้าถูกเขียนเสร็จ. การทำงานของ `FeatureReleasePageStream` เพียงแค่เรียก `close()` บน `OutputStream` ที่ให้มา.

- **คำนิยาม:** `FeatureReleasePageStream` implements `IReleasePageStream` เพื่อรับประกันว่าทุกสตรีมที่เปิดจะถูกทำลายอย่างถูกต้อง, ป้องกันการรั่วไหลของ file‑handle.  
- **เหตุผลที่สำคัญ:** การปล่อยทรัพยากรอย่างเหมาะสมเป็นสิ่งสำคัญในบริการที่ทำงานต่อเนื่องเป็นเวลานานและประมวลผลเอกสารหลายร้อยไฟล์ต่อชั่วโมง.

### สร้าง preview ของเอกสาร
เมธอด `generatePreview()` ควบคุมกระบวนการทั้งหมด: มันวนลูปผ่านแต่ละหน้า, ขอ output stream จากการทำงานของ `ICreatePageStream`, เขียนภาพ preview, และสุดท้ายแจ้งการทำงานของ `IReleasePageStream` เพื่อปิดสตรีม.

- **คำตอบโดยตรง:** เรียก `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` – บรรทัดเดียวนี้สร้าง preview เป็น PNG สำหรับทุกหน้า, บันทึกโดยใช้เทมเพลตชื่อไฟล์, และทำให้สตรีมทั้งหมดถูกปิดหลังจากนั้น.  
- **คำอธิบาย:** `previewOptions` ให้คุณระบุรูปแบบภาพ, DPI, และช่วงหน้า. เมธอดจะคืนคอลเลกชันของพาธไฟล์, ซึ่งคุณสามารถเก็บหรือแสดงใน UI ของคุณได้.

## การพิจารณาประสิทธิภาพสำหรับการ preview เอกสารขนาดใหญ่
- **การใช้หน่วยความจำ:** ไลบรารีสตรีมแต่ละหน้า, ดังนั้นการใช้หน่วยความจำคงที่ต่ำกว่า **50 MB** แม้สำหรับไฟล์ 500 หน้า.  
- **ประสิทธิภาพ I/O:** ใช้ buffered streams (การทำงานเริ่มต้นทำแล้ว) เพื่อลดการเขียนอ่านดิสก์บ่อย.  
- **การประมวลผลแบบขนาน:** เมื่อสร้าง preview สำหรับเอกสารหลายไฟล์, ให้รันแต่ละอินสแตนซ์ `Watermarker` ใน worker ของ thread pool ของตนเอง; ไลบรารีปลอดภัยต่อการทำงานหลายเธรดตราบใดที่แต่ละเอกสารมี `Watermarker` ของตนเอง.  
- **ขนาดแบตช์:** สำหรับแบตช์ขนาดใหญ่มาก, จำกัดจำนวนเธรดที่ทำงานพร้อมกันให้เท่ากับจำนวนคอร์ CPU เพื่อหลีกเลี่ยงค่าใช้จ่ายจากการสลับคอนเท็กซ์.

## ข้อผิดพลาดทั่วไปและวิธีหลีกเลี่ยง
- **ลืมปล่อยสตรีม:** หากไม่มี `FeatureReleasePageStream`, file handle ที่เปิดจะสะสม, สุดท้ายทำให้เกิดข้อผิดพลาด “Too many open files”. ควรให้การทำงานปล่อยสตรีมเสมอ.  
- **ใช้รูปแบบไฟล์ผิด:** การขอรูปแบบที่ไม่รองรับโดยแหล่งข้อมูล (เช่น พยายามสร้าง preview TIFF จากไฟล์ข้อความธรรมดา) จะทำให้เกิด exception. ใช้ PNG, JPEG, หรือ PDF สำหรับ preview ภาพ.  
- **สิทธิ์พาธไม่ถูกต้อง:** ตรวจสอบให้ไดเรกทอรีผลลัพธ์สามารถเขียนได้โดยกระบวนการ Java; หากไม่เช่นนั้น `FileNotFoundException` จะทำให้การสร้าง preview ล้มเหลว.

## คำถามที่พบบ่อย

**Q: ฉันสามารถ preview PDF ที่มีการป้องกันด้วยรหัสผ่านได้หรือไม่?**  
A: ใช่. โหลดเอกสารด้วย `new Watermarker(filePath, new LoadOptions(password))` และกระบวนการ preview จะทำงานเช่นเดียวกัน.

**Q: ไลบรารีรองรับรูปแบบเวกเตอร์เช่น SVG หรือไม่?**  
A: GroupDocs.Watermark สามารถเรนเดอร์หน้าที่เป็น SVG ไปเป็นภาพแรสเตอร์สำหรับการ preview, แต่ผลลัพธ์ preview แบบเนทีฟจำกัดอยู่ที่ PNG, JPEG, และ PDF.

**Q: ฉันจะควบคุม DPI ของภาพที่สร้างได้อย่างไร?**  
A: ตั้งค่า `previewOptions.setDpi(300)` (หรือจำนวนเต็มใดก็ได้) ก่อนเรียก `generatePreview()` เพื่อเพิ่มความละเอียดของภาพ.

**Q: มีขีดจำกัดจำนวนหน้าที่ฉันสามารถ preview ในหนึ่งการเรียกหรือไม่?**  
A: ไม่มีขีดจำกัดที่แน่นอน; ไลบรารีสตรีมแต่ละหน้า, ดังนั้นคุณสามารถประมวลผลเอกสารที่มีหลายพันหน้า, จำกัดเพียงพื้นที่ดิสก์สำหรับไฟล์ผลลัพธ์.

**Q: จะเกิดอะไรขึ้นหากเอกสารต้นฉบับเสียหาย?**  
A: `คอนสตรัคเตอร์ Watermarker` จะโยน `DocumentCorruptedException`. ให้จับ exception นี้และบันทึกชื่อไฟล์สำหรับการวิเคราะห์ในภายหลัง.

---

**อัปเดตล่าสุด:** 2026-12-10  
**ทดสอบด้วย:** GroupDocs.Watermark 24.11 for Java  
**ผู้เขียน:** GroupDocs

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

## บทแนะนำที่เกี่ยวข้อง

- [บทแนะนำคุณสมบัติน้ำหนักขั้นสูงสำหรับ GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [การโหลดและบันทึกเอกสารด้วย GroupDocs.Watermark สำหรับ Java](/watermark/java/document-loading-saving/)
- [บทแนะนำการสกัดข้อมูลเอกสารสำหรับ GroupDocs.Watermark Java](/watermark/java/document-information/)