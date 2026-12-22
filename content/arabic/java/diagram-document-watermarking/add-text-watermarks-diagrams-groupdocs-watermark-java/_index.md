---
date: '2026-12-21'
description: تعلم كيفية إضافة watermark إلى diagrams باستخدام GroupDocs.Watermark
  لـ Java. يغطي هذا الدليل الإعداد والتنفيذ والتطبيقات العملية.
keywords:
- text watermarks in Java
- add text watermark to diagram
- GroupDocs Watermark for Java setup
- how to add watermark
- apply text watermark
lastmod: '2026-12-21'
og_description: تعلم كيفية إضافة watermark إلى diagrams باستخدام GroupDocs.Watermark
  لـ Java. اتبع تعليمات خطوة بخطوة، مقتطفات الكود، وأفضل الممارسات.
og_image_alt: Guide showing Java code that adds a text watermark to a diagram with
  GroupDocs.Watermark
og_title: كيفية إضافة watermark باستخدام GroupDocs.Watermark في Java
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
title: كيفية إضافة watermark باستخدام GroupDocs.Watermark في Java
type: docs
url: /ar/java/diagram-document-watermarking/add-text-watermarks-diagrams-groupdocs-watermark-java/
weight: 1
---

# كيفية إضافة علامة مائية باستخدام GroupDocs.Watermark في Java

في مشاريع البرمجيات الحديثة، حماية الملكية الفكرية هي أولوية قصوى. **كيفية إضافة علامة مائية** إلى المخططات تضمن بقاء تصاميمك قابلة للتعرف عليها، وتثبط إعادة الاستخدام غير المصرح به، وتعزز وجود العلامة التجارية. يشرح هذا الدليل العملية بالكامل— من إعداد البيئة إلى تطبيق علامة مائية نصية قابلة للتخصيص— باستخدام GroupDocs.Watermark للغة Java.

## إجابات سريعة
- **ما هي الخطوة الأولى؟** أضف GroupDocs.Watermark إلى مشروع Maven الخاص بك.  
- **أي فئة تقوم بتحميل المخطط؟** `DiagramLoadOptions`.  
- **كم عدد أسطر الكود المطلوبة لتطبيق علامة مائية؟** ثلاث عبارات مختصرة فقط بعد تحميل الملف.  
- **هل يمكنني التحكم في اللون والدوران؟** نعم، تسمح لك واجهة برمجة التطبيقات `TextWatermark` بتحديد الخط واللون والشفافية والزاوية.  
- **هل يلزم وجود ترخيص للإنتاج؟** يُنصح بترخيص دائم؛ التجربة المؤقتة تعمل للتقييم.

## ما هو إضافة علامة مائية؟
*كيفية إضافة علامة مائية* تشير إلى العملية البرمجية لإدراج نص مرئي على صفحة المستند بحيث يبقى العلامة موجودة عبر النسخ والطباعة. باستخدام GroupDocs.Watermark، يمكنك القيام بذلك في Java ببضع نداءات API فقط. تصبح العلامة المائية جزءًا من بنية الملف، مما يجعل إزالتها صعبة دون ترك آثار، وتظل مرئية في النسخ الرقمية والمطبوعة.

## لماذا تستخدم GroupDocs.Watermark للغة Java؟
يدعم GroupDocs.Watermark **أكثر من 70 تنسيقًا للإدخال والإخراج**، بما في ذلك VDX و VSDX و SVG وأنواع الصور الشائعة. يمكنه معالجة مخططات مئات الصفحات دون تحميل الملف بالكامل في الذاكرة، مما يوفر **سرعة معالجة تصل إلى 30 %** مقارنةً بتقنيات تغطية الصور اليدوية. بالإضافة إلى ذلك، توفر المكتبة تحكمًا دقيقًا في مظهر العلامة المائية، ومعالجة دفعات، وتوافقًا عبر المنصات، مما يجعلها مثالية للمشروعات على نطاق المؤسسات.

## المتطلبات المسبقة
- Java Development Kit (JDK) 8 أو أحدث.  
- بيئة تطوير متكاملة (IDE) مثل IntelliJ IDEA أو Eclipse.  
- إلمام أساسي بتركيب Java وإدارة تبعيات Maven.

### المكتبات والاعتمادات المطلوبة
أضف عنصر Maven الخاص بـ GroupDocs.Watermark إلى ملف `pom.xml` الخاص بك:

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

إذا كنت تفضل التحميل اليدوي، احصل على الملفات الثنائية من صفحة الإصدار الرسمية [GroupDocs.Watermark for Java releases](https://releases.groupdocs.com/watermark/java/) وأضفها إلى مسار الفئة (classpath) الخاص بمشروعك.

### الحصول على الترخيص
ابدأ بتجربة مجانية عن طريق تنزيل مفتاح مؤقت من [GroupDocs.Trial Licensing](https://purchase.groupdocs.com/temporary-license/). للاستخدام في الإنتاج، اشترِ ترخيصًا كاملاً وحمّله كما هو موضح أدناه:

```java
License license = new License();
license.setLicense("path/to/license/file");
```

## كيفية إضافة علامة مائية إلى صفحات المخطط؟
حمّل المخطط الخاص بك، أنشئ علامة مائية نصية، وطبقها— كل ذلك في ثلاث خطوات بسيطة. يتيح لك هذا سير العمل المختصر حماية ملف واحد أو دمج وضع العلامة المائية في خطوط أنابيب آلية تتعامل مع العشرات أو مئات المخططات يوميًا.

### الخطوة 1: تحميل المخطط الخاص بك
تحدد فئة `DiagramLoadOptions` للـ SDK كيفية تفسير ملف المصدر. فهي تعرف إعدادات خاصة بالتنسيق مثل معالجة حجم الصفحة وما إذا كان يجب الحفاظ على البيانات الوصفية الأصلية.

```java
String inputFilePath = "YOUR_DOCUMENT_DIRECTORY/diagram.vsdx";
Watermarker watermarker = new Watermarker(inputFilePath, new DiagramLoadOptions());
```

هنا، يشير `inputFilePath` إلى المخطط الذي تريد حمايته (مثال: `/files/architecture.vdx`).

### الخطوة 2: تهيئة العلامة المائية النصية
`TextWatermark` يضمّن النص المرئي، الخط، اللون، والدوران الذي ترغب فيه. يمكنك أيضًا ضبط الشفافية وتعبئة الخلفية لضمان قابلية القراءة.

```java
TextWatermark textWatermark = new TextWatermark("Test watermark", new Font("Arial", 36));
textWatermark.setColor(Color.getBlue());
textWatermark.setBackground(false);
textWatermark.setRotationAngle(-45);
```

يمكنك تغيير `fontFamily` و `fontSize` و `color` و `rotationAngle` لتتناسب مع إرشادات العلامة التجارية الخاصة بك.

### الخطوة 3: تطبيق العلامة المائية على المخطط
كائن `Watermarker` يدير عملية الإدراج. من خلال استهداف `PageBackground`، توضع العلامة المائية خلف الأشكال الموجودة، مما يحافظ على قابلية القراءة.

```java
DiagramShapeWatermarkOptions options = new DiagramShapeWatermarkOptions();
options.setPlacement(DiagramWatermarkPlacementType.Background);
watermarker.add(textWatermark, options);
```

تضيف هذه العملية العلامة المائية إلى **كل صفحة** من المخطط. لاستهداف صفحات محددة، عدّل مجموعة `PageNumber` وفقًا لذلك.

### الخطوة 4: حفظ وإغلاق
احفظ التغييرات وأفرغ الموارد. إغلاق `Watermarker` يحرر الذاكرة الأصلية ويضمن كتابة ملف الإخراج بشكل صحيح.

```java
String outputFilePath = "YOUR_OUTPUT_DIRECTORY/watermarked_diagram.vsdx";
watermarker.save(outputFilePath);
watermarker.close();
```

بعد الحفظ، يحتوي ملف الإخراج على العلامة المائية النصية المدمجة ويمكن مشاركته بأمان.

## المشكلات الشائعة واستكشاف الأخطاء وإصلاحها
- **أخطاء مسار الملف** – تحقق من أن المسار مطلق أو نسبي بشكل صحيح بالنسبة إلى دليل العمل.  
- **عدم تطابق الإصدارات** – تأكد من أنك تستخدم GroupDocs.Watermark 24.5 أو أحدث؛ قد تفتقر الإصدارات القديمة إلى `DiagramLoadOptions`.  
- **الشفافية غير مرئية** – زد قيمة `opacity` (نطاق 0‑1) إذا كانت العلامة المائية تمزج كثيرًا مع الخلفيات الفاتحة.

## التطبيقات العملية
1. **تأمين أصول التصميم** – منع المنافسين من إعادة استخدام المخططات الانسيابية المملوكة.  
2. **تعزيز العلامة التجارية** – تضمين اسم الشركة أو الشعار عبر جميع المخططات المصدرة.  
3. **تتبع التعاون** – إلحاق الأحرف الأولى للمستخدم أو الطوابع الزمنية لتحديد من قام بتحرير كل نسخة.

## اعتبارات الأداء
- أفرغ كائن `Watermarker` فورًا لتحرير الموارد الأصلية.  
- اجعل نص العلامة المائية مختصرًا؛ السلاسل الكبيرة تزيد من وقت التصيير بنسبة تصل إلى 15 %.  
- اختبر على عينة تمثيلية قبل معالجة آلاف الملفات دفعةً.

## الموارد
- **الوثائق** – أدلة الاستخدام التفصيلية وتفاصيل API متاحة في [Documentation](https://docs.groupdocs.com/watermark/java/) الرسمي.  
- **مرجع API** – تصفح قائمة الطرق الكاملة وتسلسل الفئات في [API Reference](https://reference.groupdocs.com/watermark/java).  
- **تحميل أحدث نسخة** – احصل على أحدث بناء للمكتبة من صفحة [Download Latest Version](https://releases.groupdocs.com/watermark/java/).  
- **مستودع GitHub** – عرض شفرة المصدر، الإبلاغ عن المشكلات، والمساهمة عبر [GitHub Repository](https://github.com/groupdocs-watermark/GroupDocs.Watermark-for-Java).  
- **منتدى الدعم المجاني** – اطرح الأسئلة وشارك الحلول في [Free Support Forum](https://forum.groupdocs.com/c/watermark/10).

## الخلاصة
أنت الآن تعرف **كيفية إضافة علامة مائية** إلى صفحات المخططات باستخدام GroupDocs.Watermark للغة Java. يمنحك هذا النهج تحكمًا دقيقًا في المظهر، يدعم مجموعة واسعة من تنسيقات المخططات، ويتوسع بكفاءة للعبء الكبير من العمل.

### الخطوات التالية
- استكشف العلامات المائية القائمة على الصور للعلامة التجارية البصرية.  
- دمج العلامات المائية النصية والصورية لأمان متعدد الطبقات.  
- دمج سير العمل في خطوط أنابيب CI/CD لحماية المخططات المولدة تلقائيًا.

## الأسئلة المتكررة

**س: هل يمكن لـ GroupDocs.Watermark التعامل مع أنواع ملفات أخرى غير المخططات؟**  
ج: نعم، يدعم أكثر من 70 تنسيقًا، بما في ذلك PDF و DOCX و PPTX وأنواع الصور الشائعة.

**س: هل هناك حد لعدد العلامات المائية في المستند؟**  
ج: لا يوجد حد ثابت، لكن إضافة أكثر من 20 علامة مائية قد يزيد من وقت المعالجة بشكل متناسب.

**س: كيف يمكنني إزالة علامة مائية تمت إضافتها برمجيًا؟**  
ج: استخدم طريقة `Watermarker.search()` لتحديد العلامات المائية الموجودة واستدعِ `remove()` على كل نتيجة.

**س: هل يمكنني تطبيق علامة مائية على صفحات محددة فقط؟**  
ج: بالتأكيد—حدد مجموعة `pages` في كائن `WatermarkOptions` إلى أرقام الصفحات المطلوبة.

**س: ماذا أفعل إذا لم تظهر العلامة المائية بعد الحفظ؟**  
ج: تحقق من أنك استهدفت `PageSide` الصحيح (الخلفية مقابل المقدمة) وأن لون الخط يتباين مع خلفية الصفحة.

---

**آخر تحديث:** 2026-12-21  
**تم الاختبار مع:** GroupDocs.Watermark 24.5 للغة Java  
**المؤلف:** GroupDocs

## دروس ذات صلة

- [دليل إضافة علامات مائية إلى المخططات باستخدام GroupDocs.Watermark للغة Java](/watermark/java/diagram-document-watermarking/add-watermarks-groupdocs-diagrams-java/)
- [كيفية إضافة علامة مائية نصية إلى ملفات PDF باستخدام GroupDocs.Watermark للغة Java&#58; دليل خطوة بخطوة](/watermark/java/pdf-document-watermarking/add-text-watermark-pdf-groupdocs-java/)
- [إضافة وقفل العلامات المائية النصية في مستندات Word باستخدام Java&#58; دليل شامل مع GroupDocs.Watermark](/watermark/java/word-processing-document-watermarking/add-lock-text-watermark-word-java-groupdocs/)