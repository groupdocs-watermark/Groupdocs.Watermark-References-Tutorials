---
date: 2026-12-10
description: 了解如何使用 GroupDocs.Watermark for Java 建立不可讀的浮水印字元。本指南涵蓋進階技巧、保護功能以及預覽產生。
keywords:
- create unreadable watermark characters
- GroupDocs.Watermark Java
- advanced watermarking techniques
lastmod: 2026-12-10
og_description: 了解如何使用 GroupDocs.Watermark for Java 建立不可讀的浮水印字元。本指南將帶您了解進階保護、鎖定及預覽功能。
og_image_alt: Guide showing how to create unreadable watermark characters in Java
  with GroupDocs.Watermark
og_title: 使用 GroupDocs.Watermark 建立不可讀的浮水印字元
schemas:
- author: GroupDocs
  dateModified: '2026-12-10'
  description: Learn how to create unreadable watermark characters using GroupDocs.Watermark
    for Java. This guide covers advanced techniques, protection features, and preview
    generation.
  headline: Create unreadable watermark characters with GroupDocs.Watermark
  type: TechArticle
- questions:
  - answer: Yes, use `watermark.add(textWatermark, new PageRange(1, 3))` to target
      pages 1‑3.
    question: Can I apply unreadable characters to only specific pages?
  - answer: 'Provide the password when loading the document: `new Watermark("file.pdf",
      "password")`.'
    question: Does this work with password‑protected PDFs?
  - answer: Only if the watermark was not locked; otherwise you must reload the original
      file.
    question: Is it possible to undo the unreadable watermark later?
  - answer: PNG, JPEG, BMP, TIFF, and GIF are all supported as source images.
    question: Which image formats can I protect with unreadable characters?
  - answer: It respects Unicode characters, so you can replace characters in any language
      with the same unreadable pattern.
    question: How does the library handle multilingual text?
  type: FAQPage
tags:
- watermarking
- GroupDocs.Watermark
- Java document security
title: 使用 GroupDocs.Watermark 建立不可讀的浮水印字元
type: docs
url: /zh-hant/java/advanced-features/
weight: 13
---

# 使用 GroupDocs.Watermark 建立不可讀的浮水印字元

在現代文件工作流程中，您常常需要隱藏敏感資訊，同時仍能表明所有權。**建立不可讀的浮水印字元** 是一種強大的技術，可將選取的文字替換為符號或亂碼，使原始內容對一般觀眾不可讀，但仍能被自動化工具偵測。本教學將示範如何使用 GroupDocs.Watermark for Java 以及相關的進階功能，如文件保護、浮水印鎖定與預覽產生。

## 快速解答
- **「不可讀的浮水印字元」是什麼意思？** 它會將選取的文字替換為隨機字形，使文字在未移除浮水印前無法閱讀。  
- **支援哪些檔案類型？** 超過 50 種輸入與輸出格式，包括 PDF、DOCX、PPTX 以及影像檔案。  
- **開發時需要授權嗎？** 測試可使用臨時授權，正式環境則需完整授權。  
- **可以鎖定浮水印以防止編輯嗎？** 可以，您可以鎖定浮水印，使其無法移動或刪除。  
- **產生預覽是可選的嗎？** 您可以平行產生逐頁預覽，以加速大型批次作業。

## 什麼是建立不可讀的浮水印字元？
**建立不可讀的浮水印字元** 功能會將文件中選取的字元替換為隨機符號，同時保留文件的版面配置。原始文字對一般讀者而言變得不可見，但隱藏的浮水印仍可被 GroupDocs.Watermark 引擎搜尋與驗證，適用於稽核與驗證目的。

## 為什麼要在 Java 中使用 GroupDocs.Watermark？
GroupDocs.Watermark 支援 **50+ 檔案格式**，且可在 **500 頁** 以內的文件上運作，無需將整個檔案載入記憶體，得益於其串流架構。此函式庫提供內建 API 以實作浮水印鎖定、字元置換與高效能預覽產生，開發時間可縮短多達 **70 %**，相較自行開發解決方案更具優勢。

## 先決條件
- 已安裝 Java 17 或更新版本。  
- Maven 或 Gradle 建置系統。  
- 有效的 GroupDocs.Watermark for Java 授權（臨時授權可用於評估）。  

## 如何建立不可讀的浮水印字元？

`Watermark` 類別代表可設定並套用至文件的浮水印物件。

**直接回答（40‑70 個字）：**  
建立一個 `Watermark` 物件，將其 `Text` 設為隨機字元模式，啟用 `UnreadableCharacters` 模式，並使用 `apply()` 將浮水印套用至目標文件。最後呼叫 `save()` 以寫入受保護的檔案。此過程會隱藏原始文字，同時保留文件的視覺版面配置。

### 步驟 1：加入 Maven 相依性
Add the official GroupDocs.Watermark Maven artifact to your `pom.xml`:

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>23.12</version>
</dependency>
```

### 步驟 2：載入文件
```java
// Load a PDF, DOCX, or any supported format
Watermark watermark = new Watermark("sample.pdf");
```

### 步驟 3：設定不可讀字元浮水印
```java
// Create a text watermark that will replace characters
TextWatermark textWatermark = new TextWatermark("##########");
textWatermark.setUnreadableCharacters(true);   // enable unreadable mode
textWatermark.setColor(Color.GRAY);
textWatermark.setRotationAngle(45);
```

### 步驟 4：套用並鎖定浮水印
```java
// Apply the watermark to the whole document
watermark.add(textWatermark);
watermark.lock();   // prevents removal or alteration
```

### 步驟 5：儲存受保護的檔案
```java
watermark.save("sample_protected.pdf");
```

## 常見問題與解決方案
- **浮水印在掃描圖像上不可見：** 提高不透明度或使用較大的字型大小。  
- **大型 PDF 效能下降：** 啟用 `watermark.setOptimization(true)` 以串流頁面，而非載入整個檔案。  
- **不可讀字元仍可被選取：** 確認已呼叫 `setUnreadableCharacters(true)`；否則文字仍可被搜尋。

## 常見問答

**問：我可以只在特定頁面套用不可讀字元嗎？**  
答：可以，使用 `watermark.add(textWatermark, new PageRange(1, 3))` 以針對第 1‑3 頁。

**問：此功能能用於受密碼保護的 PDF 嗎？**  
答：載入文件時提供密碼，例如 `new Watermark("file.pdf", "password")`。

**問：之後可以撤銷不可讀的浮水印嗎？**  
答：只有在浮水印未被鎖定時才行；若已鎖定則必須重新載入原始檔案。

**問：哪些影像格式可以使用不可讀字元保護？**  
答：支援 PNG、JPEG、BMP、TIFF 與 GIF 作為來源影像。

**問：此函式庫如何處理多語言文字？**  
答：函式庫遵循 Unicode 字元，您可以以相同的不可讀模式替換任何語言的字元。

## 可用教學

### [使用 GroupDocs.Watermark 於 Java 產生文件預覽：進階指南](./groupdocs-watermark-java-document-previews/)
學習使用 GroupDocs.Watermark for Java 產生文件預覽。透過有效處理大量文件，簡化工作流程。

### [精通 GroupDocs.Watermark 在 Java：文件保護完整指南](./groupdocs-watermark-java-tutorial/)
了解如何將 GroupDocs.Watermark 整合至您的 Java 應用程式。使用文字與影像浮水印保護文件與圖片。

## 其他資源

- [GroupDocs.Watermark for Java 文件說明](https://docs.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark for Java API 參考文件](https://reference.groupdocs.com/watermark/java/)
- [下載 GroupDocs.Watermark for Java](https://releases.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark 論壇](https://forum.groupdocs.com/c/watermark)
- [免費支援](https://forum.groupdocs.com/)
- [臨時授權](https://purchase.groupdocs.com/temporary-license/)

---

**最後更新：** 2026-12-10  
**測試環境：** GroupDocs.Watermark 23.12 for Java  
**作者：** GroupDocs

## 相關教學

- [GroupDocs.Watermark Java 進階浮水印功能教學](/watermark/java/advanced-features/)
- [使用 GroupDocs.Watermark 於 Java 產生文件預覽 - 進階指南](/watermark/java/advanced-features/groupdocs-watermark-java-document-previews/)
- [精通 GroupDocs.Watermark 在 Java - 文件保護完整指南](/watermark/java/advanced-features/groupdocs-watermark-java-tutorial/)