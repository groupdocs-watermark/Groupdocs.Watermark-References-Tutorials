---
date: '2026-12-21'
description: 了解如何使用 GroupDocs.Watermark for Java 為圖表添加水印。本指南涵蓋設定、實作以及實際應用。
keywords:
- text watermarks in Java
- add text watermark to diagram
- GroupDocs Watermark for Java setup
- how to add watermark
- apply text watermark
lastmod: '2026-12-21'
og_description: 了解如何使用 GroupDocs.Watermark for Java 為圖表添加水印。遵循逐步說明、程式碼片段與最佳實踐。
og_image_alt: Guide showing Java code that adds a text watermark to a diagram with
  GroupDocs.Watermark
og_title: 如何在 Java 中使用 GroupDocs.Watermark 添加水印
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
title: 如何在 Java 中使用 GroupDocs.Watermark 添加水印
type: docs
url: /zh-hant/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/
weight: 1
---

# 如何在 Java 中使用 GroupDocs.Watermark 添加水印

在現代軟件項目中，保護知識產權是首要任務。**How to add watermark**（添加水印）到圖表可確保您的設計保持可辨識性，防止未經授權的再使用，並加強品牌形象。本教程將帶您完整了解整個流程——從環境設定到套用可自訂的文字水印——使用 GroupDocs.Watermark for Java。

## 快速答案
- **第一步是什麼？** Add GroupDocs.Watermark to your Maven project.  
- **哪個類別用於載入圖表？** `DiagramLoadOptions`.  
- **需要多少行程式碼才能套用水印？** 只需在載入檔案後寫三行簡潔的程式碼。  
- **我可以控制顏色和旋轉角度嗎？** 可以，`TextWatermark` API 允許您設定字型、顏色、不透明度和角度。  
- **生產環境需要授權嗎？** 建議使用永久授權；臨時試用版可用於評估。

## 什麼是添加水印？
*How to add watermark* 指的是以程式方式在文件頁面嵌入可見文字的過程，使標記在複製與列印後仍然保留。使用 GroupDocs.Watermark，您只需幾個 API 呼叫即可在 Java 中完成。水印會成為檔案結構的一部分，難以在不留下痕跡的情況下移除，且在數位與列印版本中皆可見。

## 為何在 Java 中使用 GroupDocs.Watermark？
GroupDocs.Watermark 支援 **70+ 種輸入與輸出格式**，包括 VDX、VSDX、SVG 以及常見的影像類型。它能在不將整個檔案載入記憶體的情況下處理數百頁的圖表，較手動影像疊加技術 **提升最高 30 % 的吞吐量**。此外，該函式庫提供對水印外觀的細緻控制、批次處理以及跨平台相容性，使其成為企業級專案的理想選擇。

## 前置條件
- Java Development Kit (JDK) 8 或更新版本。  
- 如 IntelliJ IDEA 或 Eclipse 等 IDE。  
- 具備 Java 語法與 Maven 依賴管理的基本知識。

### 必要的函式庫與相依性
將 GroupDocs.Watermark 的 Maven 套件加入您的 `pom.xml`：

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

如果您偏好手動下載，可從官方發行頁面 [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/) 取得二進位檔，並將其加入專案的 classpath。

### 取得授權
先透過下載臨時金鑰自 [GroupDocs.Trial Licensing](https://purchase.groupdocs.com/temporary-license/) 取得免費試用。若用於正式環境，請購買完整授權，並依下列方式載入：

```java
License license = new License();
license.setLicense("path/to/license/file");
```

## 如何在圖表頁面添加水印？
載入圖表、建立文字水印並套用——只需三個簡單步驟。此精簡工作流程讓您能保護單一檔案，或將加水印作業整合至每日處理數十或數百張圖表的自動化管線中。

### 步驟 1：載入圖表
`DiagramLoadOptions` 類別告訴 SDK 如何解析來源檔案。它定義了格式特定的設定，例如頁面大小處理方式以及是否保留原始中繼資料。

```java
String inputFilePath = "YOUR_DOCUMENT_DIRECTORY/diagram.vsdx";
Watermarker watermarker = new Watermarker(inputFilePath, new DiagramLoadOptions());
```

此處，`inputFilePath` 指向您想保護的圖表（例如 `/files/architecture.vdx`）。

### 步驟 2：初始化文字水印
`TextWatermark` 包含您想要的可見文字、字型、顏色與旋轉角度。您亦可設定不透明度與背景填充，以確保可讀性。

```java
TextWatermark textWatermark = new TextWatermark("Test watermark", new Font("Arial", 36));
textWatermark.setColor(Color.getBlue());
textWatermark.setBackground(false);
textWatermark.setRotationAngle(-45);
```

您可以調整 `fontFamily`、`fontSize`、`color` 與 `rotationAngle` 以符合品牌指引。

### 步驟 3：將水印套用至圖表
`Watermarker` 物件負責執行插入。透過設定目標為 `PageBackground`，水印會置於現有圖形之後，保持可讀性。

```java
DiagramShapeWatermarkOptions options = new DiagramShapeWatermarkOptions();
options.setPlacement(DiagramWatermarkPlacementType.Background);
watermarker.add(textWatermark, options);
```

此呼叫會將水印加入圖表的 **每一頁**。若要針對特定頁面，請相應調整 `PageNumber` 集合。

### 步驟 4：儲存與關閉
將變更持久化並釋放資源。關閉 `Watermarker` 後會釋放原生記憶體，並確保輸出檔案正確寫入。

```java
String outputFilePath = "YOUR_OUTPUT_DIRECTORY/watermarked_diagram.vsdx";
watermarker.save(outputFilePath);
watermarker.close();
```

儲存後，輸出檔案將包含嵌入的文字水印，且可安全分享。

## 常見問題與故障排除
- **檔案路徑錯誤** – 請確認路徑為絕對路徑或相對於工作目錄正確。  
- **版本不匹配** – 請確保使用 GroupDocs.Watermark 24.5 或更新版本；較舊的發行版可能沒有 `DiagramLoadOptions`。  
- **不透明度不可見** – 若水印與淺色背景過於融合，請提升 `opacity` 值（0‑1 範圍）。

## 實務應用
1. **保護設計資產** – 防止競爭者再利用專有流程圖。  
2. **品牌強化** – 在所有匯出的圖表中嵌入公司名稱或標誌。  
3. **協作追蹤** – 加上使用者縮寫或時間戳記，以標示每個版本的編輯者。

## 效能考量
- 及時釋放 `Watermarker` 實例以釋放原生資源。  
- 保持水印文字簡潔；過長字串會使渲染時間增加最高約 15 %。  
- 在批次處理上千個檔案前，先於具代表性的樣本上測試。

## 資源
- **Documentation** – 詳細的使用指南與 API 細節可於官方 [Documentation](https://docs.groupdocs.com/watermark/java/) 取得。  
- **API Reference** – 可於 [API Reference](https://reference.groupdocs.com/watermark/java) 瀏覽完整的方法清單與類別階層。  
- **Download Latest Version** – 從 [Download Latest Version](https://releases.groupdocs.com/watermark/java/) 頁面取得最新的函式庫版本。  
- **GitHub Repository** – 透過 [GitHub Repository](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java) 檢視原始碼、回報問題並貢獻。  
- **Free Support Forum** – 在 [Free Support Forum](https://forum.groupdocs.com/c/watermark/10) 提問與分享解決方案。

## 結論
您現在已了解如何使用 GroupDocs.Watermark for Java 為圖表頁面 **添加水印**。此方法讓您能細緻控制外觀，支援多種圖表格式，且能有效擴展以應對大量工作負載。

### 後續步驟
- 探索基於影像的水印以加強視覺品牌。  
- 結合文字與影像水印以實現多層安全。  
- 將工作流程整合至 CI/CD 管線，自動保護產生的圖表。

## 常見問答

**Q: GroupDocs.Watermark 能處理圖表以外的其他檔案類型嗎？**  
A: 是的，它支援超過 70 種格式，包括 PDF、DOCX、PPTX 以及常見的影像類型。

**Q: 每份文件的水印數量有上限嗎？**  
A: 沒有硬性上限，但超過 20 個水印可能會成比例地增加處理時間。

**Q: 如何移除程式化加入的水印？**  
A: 使用 `Watermarker.search()` 方法定位現有水印，然後對每個結果呼叫 `remove()`。

**Q: 我可以只在選取的頁面套用水印嗎？**  
A: 當然可以——在 `WatermarkOptions` 物件上設定 `pages` 集合為目標頁碼。

**Q: 若儲存後水印未顯示，該怎麼辦？**  
A: 請確認您已針對正確的 `PageSide`（背景或前景）設定，且字體顏色與頁面背景形成對比。

---

**最後更新：** 2026-12-21  
**測試環境：** GroupDocs.Watermark 24.5 for Java  
**作者：** GroupDocs

## 相關教學

- [使用 GroupDocs.Watermark for Java 為圖表添加水印的指南](/watermark/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/)
- [使用 GroupDocs.Watermark for Java 為 PDF 添加文字水印的逐步指南](/watermark/java/pdf-document-watermarking/add-text-watermark-pdf-groupdocs-java/)
- [使用 Java 為 Word 文件添加並鎖定文字水印的完整指南（搭配 GroupDocs.Watermark）](/watermark/java/word-processing-document-watermarking/add-lock-text-watermark-word-java-groupdocs/)