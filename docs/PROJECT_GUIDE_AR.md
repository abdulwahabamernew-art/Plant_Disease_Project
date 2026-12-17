# دليل مشروع Plant Disease Project

## تعريف المشروع

**Plant Disease Project** خط أنابيب Computer Vision لتصنيف أمراض النباتات. يبدأ النظام ببوابة تتحقق من أن الصورة تحتوي على نبات، ثم يحدد الأوراق المحتملة عند توفر الكاشف، ويصنف كل قصاصة ضمن 38 فئة، ويصدر أدلة مرئية وبيانات JSON للمراجعة.

يعتمد التصميم على فصل قرار `plant / uncertain / not_plant` عن تصنيف المرض. هذا يمنع تمرير الصور الواضحة بأنها غير نباتية إلى نموذج الأمراض.

## مسار المعالجة

```text
Input image
    ↓
Image validation
    ↓
Plant gate
    ├── not_plant → رفض مع سبب
    ├── uncertain → نتيجة تحتاج مراجعة
    └── plant
          ↓
    Optional leaf detector
          ↓
    Crop generation
          ↓
    38-class classifier
          ↓
    Top-3 predictions + review flags
          ↓
    Annotated image + crops + JSON evidence
```

## نتائج النموذج الحالية

| النموذج | مجموعة الاختبار | الدقة |
|---|---|---:|
| Simple CNN | PlantVillage | 29.29% |
| MobileNetV2 Transfer Learning | PlantVillage | 86.17% |

الأرقام تخص اختبار PlantVillage فقط. لا تمثل أداء كاميرا الهاتف في الظروف الواقعية ولا أداءً على PlantDoc.

## سياسة بوابة النبات

الإعدادات الحالية هي:

- أقل من `0.40`: رفض الصورة كصورة غير نباتية.
- من `0.40` إلى أقل من `0.80`: نتيجة غير مؤكدة وتحتاج مراجعة.
- `0.80` أو أكثر: تمرير الصورة إلى مصنف الأمراض.

هذه القيم نقطة بداية قابلة للضبط، ويجب اختبارها على صور هاتفية خارجية قبل اعتمادها لتطبيق ميداني.

## التشغيل المحلي

من جذر المستودع:

```bash
python -m venv .venv
source .venv/bin/activate        # Linux/macOS
# .venv\Scripts\activate       # Windows
python -m pip install -r detection_v2/requirements.txt
pytest detection_v2/tests
```

لتشغيل واجهة Gradio:

```bash
python -m pip install -r detection_v2/requirements-ui.txt
python detection_v2/app.py
```

تحتاج عملية التشغيل الكاملة إلى الأوزان والبيانات والإعدادات الموضحة في [`detection_v2/config/README.md`](../detection_v2/config/README.md). لا تضع البيانات الخاصة أو مفاتيح الخدمات داخل Git.

## المخرجات

```text
outputs/
├── annotated/       # صور مع النتائج
├── crops/           # قصاصات الأوراق
├── metrics/         # إعدادات ونتائج JSON
├── failed/          # مدخلات مرفوضة أو بلا كشف مفيد
└── low_confidence/  # حالات تحتاج مراجعة
```

يحفظ ملف JSON مراحل التحليل، والتوقعات Top-3، وأزمنة التشغيل، وإشارات المراجعة. قيمة confidence هي ثقة النموذج في توقعه وليست احتمالاً معايراً لصحة التشخيص.

## ترتيب إعادة بناء التجربة

عند إعادة بناء التجارب من الدفاتر، استخدم الترتيب الموثق داخل `detection_v2/README.md`، ثم شغّل واجهة المرحلة 09 أو `detection_v2/app.py`. الواجهة القديمة في المرحلة 06 تتجاوز بوابة النبات ولا تناسب المسار النهائي.

## الاختبارات والجودة

يحتوي المشروع على اختبارات لـ:

- منطق المعالجة الأساسي.
- قراءة الصور والمخرجات.
- نطاق النتائج.
- عرض واجهة التشخيص.

تشغّل GitHub Actions الفحوصات تلقائياً عبر:

```text
.github/workflows/ci.yml
```

## القيود والاستخدام المسؤول

- نتائج PlantVillage لا تكفي لتمثيل صور المزارع أو كاميرات الهاتف.
- تغطية PlantDoc محدودة في النسخة الحالية.
- النماذج والأوزان قد تكون لها شروط توزيع منفصلة.
- النتيجة التجريبية لا تشكل تشخيصاً زراعياً نهائياً.
- يجب مراجعة النتائج مع مرجع أو مختص قبل استخدامها في قرار زراعي.

## الملفات المهمة

- [`README.md`](../README.md): الوصف العام والتشغيل.
- [`detection_v2/README.md`](../detection_v2/README.md): تفاصيل التنفيذ.
- [`detection_v2/config/README.md`](../detection_v2/config/README.md): إعدادات الأوزان والمسارات.
- [`CITATION.cff`](../CITATION.cff): بيانات الاقتباس.
- [`SECURITY.md`](../SECURITY.md): إرشادات الإبلاغ الأمني.

## الترخيص

كود المشروع منشور تحت ترخيص MIT. راجع شروط PlantVillage وPlantDoc ومصادر النماذج قبل إعادة توزيع البيانات أو الأوزان.
