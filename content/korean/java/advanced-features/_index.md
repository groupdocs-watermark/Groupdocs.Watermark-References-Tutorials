---
date: 2026-12-10
description: Java용 GroupDocs.Watermark를 사용하여 읽을 수 없는 워터마크 문자를 만드는 방법을 배웁니다. 이 가이드는
  고급 기술, 보호 기능 및 미리보기 생성에 대해 다룹니다.
keywords:
- create unreadable watermark characters
- GroupDocs.Watermark Java
- advanced watermarking techniques
lastmod: 2026-12-10
og_description: Java용 GroupDocs.Watermark를 사용하여 읽을 수 없는 워터마크 문자를 만드는 방법을 배웁니다. 이 가이드는
  고급 보호, 잠금 및 미리보기 기능을 단계별로 안내합니다.
og_image_alt: Guide showing how to create unreadable watermark characters in Java
  with GroupDocs.Watermark
og_title: GroupDocs.Watermark를 사용하여 읽을 수 없는 워터마크 문자 만들기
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
title: GroupDocs.Watermark를 사용하여 읽을 수 없는 워터마크 문자 만들기
type: docs
url: /ko/java/advanced-features/
weight: 13
---

# GroupDocs.Watermark로 읽을 수 없는 워터마크 문자 만들기

## 빠른 답변
- **“읽을 수 없는 워터마크 문자”가 의미하는 바는?** 선택한 텍스트를 무작위 글리프로 교체하여 워터마크를 제거하지 않으면 텍스트를 읽을 수 없게 합니다.  
- **지원되는 파일 유형은?** PDF, DOCX, PPTX 및 이미지 파일을 포함한 50개 이상의 입력 및 출력 형식이 지원됩니다.  
- **개발에 라이선스가 필요합니까?** 테스트용 임시 라이선스가 작동하며, 프로덕션에서는 정식 라이선스가 필요합니다.  
- **워터마크를 잠가 편집을 방지할 수 있나요?** 예, 워터마크를 잠가 이동하거나 삭제할 수 없게 할 수 있습니다.  
- **미리보기 생성은 선택 사항인가요?** 대용량 배치 작업을 가속화하기 위해 페이지별 미리보기를 병렬로 생성할 수 있습니다.

## 읽을 수 없는 워터마크 문자 만들기란?
**읽을 수 없는 워터마크 문자 만들기** 기능은 문서에서 선택된 문자를 무작위 기호로 교체하면서 문서 레이아웃을 유지합니다. 원본 텍스트는 일반 독자에게 보이지 않게 되지만, 숨겨진 워터마크는 검색 가능하며 GroupDocs.Watermark 엔진에 의해 검증 및 감사 목적으로 감지될 수 있습니다.

## Java용 GroupDocs.Watermark를 사용하는 이유는?
GroupDocs.Watermark는 **50개 이상의 파일 형식**을 지원하며 스트리밍 아키텍처 덕분에 전체 파일을 메모리에 로드하지 않고 **500 페이지**까지 처리할 수 있습니다. 이 라이브러리는 워터마크 잠금, 문자 교체, 고성능 미리보기 생성용 내장 API를 제공하여 맞춤 솔루션을 구축할 때보다 개발 시간을 **70 %**까지 단축합니다.

## 사전 요구 사항
- Java 17 이상이 설치되어 있어야 합니다.  
- Maven 또는 Gradle 빌드 시스템.  
- 유효한 GroupDocs.Watermark for Java 라이선스(평가용 임시 라이선스 사용 가능).  

## 읽을 수 없는 워터마크 문자를 만드는 방법?

`Watermark` 클래스는 문서에 적용하고 구성할 수 있는 워터마크 객체를 나타냅니다.

**직접 답변 (40‑70단어):**  
`Watermark` 객체를 인스턴스화하고 `Text`를 무작위 문자 패턴으로 설정한 뒤 `UnreadableCharacters` 모드를 활성화합니다. 그런 다음 `apply()`로 대상 문서에 워터마크를 적용하고 `save()`를 호출해 보호된 파일을 저장합니다. 이 과정은 원본 텍스트를 숨기면서 문서의 시각적 레이아웃은 그대로 유지합니다.

### 단계 1: Maven 의존성 추가
Add the official GroupDocs.Watermark Maven artifact to your `pom.xml`:

```xml
<dependency>
    <groupId>com.groupdocs</groupId>
    <artifactId>groupdocs-watermark</artifactId>
    <version>23.12</version>
</dependency>
```

### 단계 2: 문서 로드
```java
// Load a PDF, DOCX, or any supported format
Watermark watermark = new Watermark("sample.pdf");
```

### 단계 3: 읽을 수 없는 문자 워터마크 구성
```java
// Create a text watermark that will replace characters
TextWatermark textWatermark = new TextWatermark("##########");
textWatermark.setUnreadableCharacters(true);   // enable unreadable mode
textWatermark.setColor(Color.GRAY);
textWatermark.setRotationAngle(45);
```

### 단계 4: 워터마크 적용 및 잠금
```java
// Apply the watermark to the whole document
watermark.add(textWatermark);
watermark.lock();   // prevents removal or alteration
```

### 단계 5: 보호된 파일 저장
```java
watermark.save("sample_protected.pdf");
```

## 일반적인 문제 및 해결책
- **스캔된 이미지에서 워터마크가 보이지 않음:** 불투명도를 높이거나 더 큰 글꼴 크기를 사용하세요.  
- **대용량 PDF에서 성능 저하:** 전체 파일을 로드하는 대신 페이지를 스트리밍하도록 `watermark.setOptimization(true)`를 활성화하세요.  
- **읽을 수 없는 문자가 여전히 선택 가능:** `setUnreadableCharacters(true)`가 호출되었는지 확인하세요; 그렇지 않으면 텍스트가 검색 가능하게 남습니다.

## 자주 묻는 질문

**Q: 특정 페이지에만 읽을 수 없는 문자를 적용할 수 있나요?**  
A: 예, `watermark.add(textWatermark, new PageRange(1, 3))`를 사용해 1‑3 페이지를 대상으로 지정합니다.

**Q: 비밀번호로 보호된 PDF에서도 작동하나요?**  
A: 문서를 로드할 때 비밀번호를 제공하면 됩니다: `new Watermark("file.pdf", "password")`.

**Q: 나중에 읽을 수 없는 워터마크를 취소할 수 있나요?**  
A: 워터마크가 잠기지 않은 경우에만 가능하며, 잠긴 경우 원본 파일을 다시 로드해야 합니다.

**Q: 어떤 이미지 형식을 읽을 수 없는 문자로 보호할 수 있나요?**  
A: PNG, JPEG, BMP, TIFF, GIF 모두 소스 이미지로 지원됩니다.

**Q: 라이브러리는 다국어 텍스트를 어떻게 처리하나요?**  
A: Unicode 문자를 그대로 존중하므로 어떤 언어의 문자도 동일한 읽을 수 없는 패턴으로 교체할 수 있습니다.

## 사용 가능한 튜토리얼

### [Java에서 GroupDocs.Watermark를 사용한 문서 미리보기 생성: 고급 가이드](./groupdocs-watermark-java-document-previews/)
Java용 GroupDocs.Watermark로 문서 미리보기를 생성하는 방법을 배웁니다. 대량 문서를 효율적으로 처리하여 워크플로우를 간소화하세요.

### [Java에서 GroupDocs.Watermark 마스터: 문서 보호를 위한 포괄적인 가이드](./groupdocs-watermark-java-tutorial/)
Java 애플리케이션에 GroupDocs.Watermark를 통합하는 방법을 배웁니다. 텍스트 및 이미지 워터마크로 문서와 이미지를 안전하게 보호하세요.

## 추가 리소스

- [GroupDocs.Watermark for Java 문서](https://docs.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark for Java API 레퍼런스](https://reference.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark for Java 다운로드](https://releases.groupdocs.com/watermark/java/)
- [GroupDocs.Watermark 포럼](https://forum.groupdocs.com/c/watermark)
- [무료 지원](https://forum.groupdocs.com/)
- [임시 라이선스](https://purchase.groupdocs.com/temporary-license/)

---

**마지막 업데이트:** 2026-12-10  
**테스트 환경:** GroupDocs.Watermark 23.12 for Java  
**작성자:** GroupDocs

## 관련 튜토리얼

- [GroupDocs.Watermark Java 고급 워터마크 기능 튜토리얼](/watermark/java/advanced-features/)
- [Java에서 GroupDocs.Watermark를 사용한 문서 미리보기 생성 - 고급 가이드](/watermark/java/advanced-features/groupdocs-watermark-java-document-previews/)
- [Java에서 GroupDocs.Watermark 마스터 - 문서 보호를 위한 포괄적인 가이드](/watermark/java/advanced-features/groupdocs-watermark-java-tutorial/)