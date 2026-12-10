---
date: '2026-12-10'
description: 了解如何使用 GroupDocs.Watermark Java 函式庫預覽文件，並有效處理大型檔案及正確釋放資源。
keywords:
- how to preview document
- java watermark library
- release resources java
- preview large documents
lastmod: '2026-12-10'
og_description: 探索如何使用 GroupDocs.Watermark Java 函式庫預覽文件，為大型文件高效產生預覽並管理資源。
og_image_alt: Guide to preview document with GroupDocs.Watermark in Java
og_title: 如何在 Java 中使用 GroupDocs.Watermark 預覽文件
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
title: 如何在 Java 中使用 GroupDocs.Watermark 預覽文件
type: docs
url: /zh-hant/java/advanced-features/groupdocs-watermark-java-document-previews/
weight: 1
---

# 如何在 Java 中使用 GroupDocs.Watermark 預覽文件

產生 **preview document** 可讓使用者在不載入完整文件的情況下快速瀏覽檔案內容，從而加快瀏覽速度並減少頻寬使用。使用 **GroupDocs.Watermark** Java 函式庫，您可以逐頁產生縮圖、處理 PDF、Word 檔、Visio 圖表等，同時保持低記憶體佔用。本指南將帶您完成完整工作流程，從環境設定到安全釋放資源。

## 快速回答
- **什麼函式庫可以產生預覽？** GroupDocs.Watermark for Java.  
- **它能處理 500 頁的 PDF 嗎？** 是的，它會串流頁面，整個檔案不會一次載入記憶體。  
- **在正式環境需要授權嗎？** 必須取得完整授權；試用版可用於評估。  
- **支援哪個 Java 版本？** Java 8 至 Java 21（LTS）。  
- **資源清理會自動完成嗎？** 必須明確釋放串流以避免洩漏。

## 什麼是 preview document？
preview document 是一種輕量級的影像或 PDF 頁面，呈現來源檔案的視覺版面配置，使得在不開啟原始檔案的情況下即可快速檢視。它通常包含每頁的縮小版本，並以 PNG、JPEG 或 PDF 格式儲存，足夠小巧以便快速傳輸。

## 為何使用 GroupDocs.Watermark 產生 preview document？
GroupDocs.Watermark 支援 **30+ 檔案格式**，且可為最多 **500 頁** 的文件產生預覽，同時在一般伺服器上使用低於 **50 MB** 的記憶體。函式庫會將每頁串流至暫存檔，避免將整個來源載入記憶體，這對高吞吐量的批次處理非常理想。

## 前置條件
- **GroupDocs.Watermark Java** version 24.11（最新穩定版）。  
- 已在您的機器上安裝 Java Development Kit (JDK) 8 或更新版本。  
- 用於編譯與執行範例的 IDE，例如 IntelliJ IDEA 或 Eclipse。  
- 具備 Java I/O 與物件導向程式設計的基本知識。  

### Maven 相依性
將以下 Maven 座標加入您的 `pom.xml`（確保版本與您下載的函式庫同步）：

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>24.11</version>
</dependency>
```

> **注意：** 您也可以直接從官方發行頁面取得 JAR 檔案：[GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/).

## 如何在 Java 中使用 GroupDocs.Watermark 預覽文件？

使用 `Watermarker` 實例載入來源檔案，提供自訂的串流建立器以將每頁寫入獨立檔案，最後呼叫 `generatePreview()` 並傳入所需選項。函式庫預設將每個預覽寫為 PNG，但您可以透過調整 `PreviewOptions` 切換為 JPEG 或 PDF。操作完成後，關閉串流以釋放原生句柄。

### 初始化 Watermarker 物件
`Watermarker` 類別是 GroupDocs.Watermark 所有操作的入口點。它代表已載入記憶體的單一文件，並提供加浮水印、產生預覽與擷取中繼資料的方法。

- **步驟 1：** 提供來源檔案的絕對路徑（例如 `C:/docs/contract.pdf`）。  
- **步驟 2：** 使用該路徑建立新的 `Watermarker` 實例。  
- **步驟 3：** 若在正式環境執行，可選擇設定授權檔案。  

### 為產生預覽建立頁面串流
`ICreatePageStream` 定義了為每個產生的頁面建立輸出串流的合約。`FeatureCreatePageStream` 實作會根據範本 (`preview_page_{0}.png`) 建立檔名，並為該檔案開啟 `FileOutputStream`。

- **定義：** `FeatureCreatePageStream` 實作 `ICreatePageStream` 介面，以為每頁提供全新的輸出串流。  
- **關鍵屬性：** `fileNameTemplate` 允許您將頁面索引 (`{0}`) 嵌入檔名，確保每個預覽都有唯一的儲存名稱。  

### 預覽建立後釋放頁面串流
`IReleasePageStream` 負責在頁面預覽寫入完成後關閉串流。`FeatureReleasePageStream` 實作僅對提供的 `OutputStream` 呼叫 `close()`。

- **定義：** `FeatureReleasePageStream` 實作 `IReleasePageStream`，確保每個已開啟的串流都能正確釋放，防止檔案句柄洩漏。  
- **重要性說明：** 正確釋放資源對於每小時處理數百份文件的長時間執行服務至關重要。  

### 產生文件預覽
`generatePreview()` 方法協調整個流程：它會遍歷每頁，向 `ICreatePageStream` 實作請求輸出串流，寫入預覽影像，最後通知 `IReleasePageStream` 實作關閉串流。

- **直接答案：** 呼叫 `watermarker.generatePreview(previewOptions, createPageStream, releasePageStream);` —— 這一行會為每頁產生 PNG 預覽，依照命名範本儲存，並確保所有串流在之後被關閉。  
- **說明：** `previewOptions` 讓您指定影像格式、DPI 與頁面範圍。此方法回傳檔案路徑集合，您可以將其儲存或在 UI 中顯示。  

## 大型文件預覽的效能考量
- **記憶體使用量：** 函式庫會串流每頁，即使是 500 頁的檔案，記憶體消耗也維持在 **50 MB** 以下。  
- **I/O 效率：** 使用緩衝串流（預設實作已具備）以減少磁碟抖動。  
- **平行處理：** 為多份文件產生預覽時，將每個 `Watermarker` 實例放入獨立的執行緒池工作者；只要每份文件使用自己的 `Watermarker`，函式庫即為執行緒安全。  
- **批次大小：** 對於極大批次，將同時執行的執行緒數限制為 CPU 核心數，以避免上下文切換開銷。  

## 常見陷阱與避免方法
- **忘記釋放串流：** 若省略 `FeatureReleasePageStream`，開啟的檔案句柄會累積，最終導致 “Too many open files” 錯誤。務必提供釋放實作。  
- **使用錯誤的檔案格式：** 若請求來源不支援的格式（例如從純文字檔產生 TIFF 預覽），會拋出例外。視覺預覽請僅使用 PNG、JPEG 或 PDF。  
- **路徑權限不正確：** 確保輸出目錄對 Java 行程具有寫入權限，否則 `FileNotFoundException` 會中止預覽產生。  

## 常見問答

**Q: 我可以預覽受密碼保護的 PDF 嗎？**  
A: 是的。使用 `new Watermarker(filePath, new LoadOptions(password))` 載入文件，預覽流程即可相同運作。

**Q: 函式庫支援像 SVG 這樣的向量格式嗎？**  
A: GroupDocs.Watermark 可以將 SVG 頁面渲染為點陣圖以供預覽，但原生的預覽輸出僅限於 PNG、JPEG 與 PDF。

**Q: 如何控制產生影像的 DPI？**  
A: 在呼叫 `generatePreview()` 前設定 `previewOptions.setDpi(300)`（或任意整數），即可提升影像解析度。

**Q: 單次呼叫預覽的頁數有上限嗎？**  
A: 沒有硬性上限；函式庫會串流頁面，您可以處理數千頁的文件，唯一受限於輸出檔案的磁碟空間。

**Q: 若來源文件損毀會發生什麼情況？**  
A: `Watermarker` 建構子會拋出 `DocumentCorruptedException`。請捕捉此例外並記錄檔案名稱以供日後分析。

---

**最後更新：** 2026-12-10  
**測試環境：** GroupDocs.Watermark 24.11 for Java  
**作者：** GroupDocs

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

## 相關教學

- [GroupDocs.Watermark Java 進階浮水印功能教學](/watermark/java/advanced-features/)
- [使用 GroupDocs.Watermark for Java 的文件載入與儲存操作](/watermark/java/document-loading-saving/)
- [GroupDocs.Watermark Java 文件資訊擷取教學](/watermark/java/document-information/)