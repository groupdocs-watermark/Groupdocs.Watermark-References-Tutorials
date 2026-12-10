---
date: 2026-12-10
description: Learn how to create unreadable watermark characters using GroupDocs.Watermark
  for Java. This guide covers advanced techniques, protection features, and preview
  generation.
images:
- /java/advanced-features/og-image.png
keywords:
- create unreadable watermark characters
- GroupDocs.Watermark Java
- advanced watermarking techniques
lastmod: 2026-12-10
og_description: Learn how to create unreadable watermark characters using GroupDocs.Watermark
  for Java. This guide walks you through advanced protection, locking, and preview
  features.
og_image_alt: Guide showing how to create unreadable watermark characters in Java
  with GroupDocs.Watermark
og_title: Create unreadable watermark characters with GroupDocs.Watermark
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
title: Create unreadable watermark characters with GroupDocs.Watermark
type: docs
url: /java/advanced-features/
weight: 13
---

# Create unreadable watermark characters with GroupDocs.Watermark

In modern document workflows you often need to hide sensitive information while still indicating ownership. **Create unreadable watermark characters** is a powerful technique that replaces selected text with symbols or garbled characters, making the original content unreadable to casual viewers but still detectable by automated tools. This tutorial shows you how to achieve that using GroupDocs.Watermark for Java, along with related advanced features such as document protection, watermark locking, and preview generation.

## Quick answers
- **What does “unreadable watermark characters” mean?** It replaces chosen text with random glyphs so the text cannot be read without removing the watermark.  
- **Which file types are supported?** Over 50 input and output formats, including PDF, DOCX, PPTX, and image files.  
- **Do I need a license for development?** A temporary license works for testing; a full license is required for production.  
- **Can I lock the watermark to prevent editing?** Yes, you can lock watermarks so they cannot be moved or deleted.  
- **Is preview generation optional?** You can generate page‑by‑page previews in parallel to speed up large batch jobs.

## What is create unreadable watermark characters?
The **create unreadable watermark characters** feature replaces selected characters in a document with random symbols while preserving the document’s layout. The original text becomes invisible to casual readers, yet the hidden watermark remains searchable and can be detected by the GroupDocs.Watermark engine for verification and auditing purposes.

## Why use GroupDocs.Watermark for Java?
GroupDocs.Watermark supports **50+ file formats** and can process documents up to **500 pages** without loading the entire file into memory, thanks to its streaming architecture. The library provides built‑in APIs for watermark locking, character substitution, and high‑performance preview generation, reducing development time by up to **70 %** compared with building a custom solution.

## Prerequisites
- Java 17 or later installed.  
- Maven or Gradle build system.  
- A valid GroupDocs.Watermark for Java license (temporary license works for evaluation).  

## How to create unreadable watermark characters?

The `Watermark` class represents a watermark object that can be configured and applied to documents.

**Direct answer (40‑70 words):**  
Instantiate a `Watermark` object, set its `Text` to a random‑character pattern, enable `UnreadableCharacters` mode, and apply the watermark to the target document with `apply()`. Finally, call `save()` to write the protected file. This process hides the original text while keeping the document’s visual layout intact.

### Step 1: add the Maven dependency
Add the official GroupDocs.Watermark Maven artifact to your `pom.xml`:

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>23.12</version>
</dependency>
```

### Step 2: load the document
```java
// Load a PDF, DOCX, or any supported format
Watermark watermark = new Watermark("sample.pdf");
```

### Step 3: configure unreadable character watermark
```java
// Create a text watermark that will replace characters
TextWatermark textWatermark = new TextWatermark("##########");
textWatermark.setUnreadableCharacters(true);   // enable unreadable mode
textWatermark.setColor(Color.GRAY);
textWatermark.setRotationAngle(45);
```

### Step 4: apply and lock the watermark
```java
// Apply the watermark to the whole document
watermark.add(textWatermark);
watermark.lock();   // prevents removal or alteration
```

### Step 5: save the protected file
```java
watermark.save("sample_protected.pdf");
```

## Common issues and solutions
- **Watermark not visible on scanned images:** Increase the opacity or use a larger font size.  
- **Performance slowdown on large PDFs:** Enable `watermark.setOptimization(true)` to stream pages instead of loading the full file.  
- **Unreadable characters still selectable:** Ensure `setUnreadableCharacters(true)` is called; otherwise the text remains searchable.

## Frequently asked questions

**Q: Can I apply unreadable characters to only specific pages?**  
A: Yes, use `watermark.add(textWatermark, new PageRange(1, 3))` to target pages 1‑3.

**Q: Does this work with password‑protected PDFs?**  
A: Provide the password when loading the document: `new Watermark("file.pdf", "password")`.

**Q: Is it possible to undo the unreadable watermark later?**  
A: Only if the watermark was not locked; otherwise you must reload the original file.

**Q: Which image formats can I protect with unreadable characters?**  
A: PNG, JPEG, BMP, TIFF, and GIF are all supported as source images.

**Q: How does the library handle multilingual text?**  
A: It respects Unicode characters, so you can replace characters in any language with the same unreadable pattern.

## Available tutorials

### [Generate Document Previews Using GroupDocs.Watermark in Java&#58; Advanced Guide](./groupdocs-watermark-java-document-previews/)
Learn to generate document previews with GroupDocs.Watermark for Java. Streamline your workflow by efficiently handling large volumes of documents.

### [Master GroupDocs.Watermark in Java&#58; A Comprehensive Guide for Document Protection](./groupdocs-watermark-java-tutorial/)
Learn how to integrate GroupDocs.Watermark into your Java applications. Secure documents and images with text and image watermarks.

## Additional resources

- [GroupDocs.Watermark for Java Documentation](https://docs.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark for Java API Reference](https://reference.groupdocs.com/watermark/java/)
- [Download GroupDocs.Watermark for Java](https://releases.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark Forum](https://forum.groupdocs.com/c/watermark)
- [Free Support](https://forum.groupdocs.com/)
- [Temporary License](https://purchase.groupdocs.com/temporary-license/)

---

**Last Updated:** 2026-12-10  
**Tested With:** GroupDocs.Watermark 23.12 for Java  
**Author:** GroupDocs

## Related Tutorials

- [Advanced Watermarking Features Tutorials for GroupDocs.Watermark Java](/watermark/java/advanced-features/)
- [Generate Document Previews Using GroupDocs.Watermark in Java - Advanced Guide](/watermark/java/advanced-features/groupdocs-watermark-java-document-previews/)
- [Master GroupDocs.Watermark in Java - A Comprehensive Guide for Document Protection](/watermark/java/advanced-features/groupdocs-watermark-java-tutorial/)