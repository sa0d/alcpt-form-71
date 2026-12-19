# ALCPT Practice Tests (Forms 70–80)

منصة تفاعلية احترافية للتدريب على اختبار **ALCPT** (American Language Course Placement Test) — مع الصوت الأصلي، الترجمة الفورية، والمرادفات.

🌐 **Live site:** `https://USERNAME.github.io/alcpt-forms/`

## ✨ المميزات

- 🎯 **10 نماذج كاملة** (Forms 70, 72-80) — كل نموذج 100 سؤال
- 🎧 **657 ملف صوتي** محلي عالي الجودة لقسم Listening
- 🔤 **ترجمة فورية** لأي كلمة بالضغط عليها (MyMemory API)
- 💡 **مرادفات وتعريفات** من قاموس Oxford (dictionaryapi.dev)
- 📖 **قسم القراءة الشامل** — 340 سؤال Reading من كل الفورمات
- 🎧 **قسم الاستماع الشامل** — 657 سؤال Listening
- 🎲 **اختبار عشوائي** — 1000 سؤال مع ترتيب عشوائي
- 📊 **نتائج تفصيلية** — نسبة النجاح + مراجعة الأخطاء
- 🌙 **ثيم ليلي** — مريح للعين
- 💾 **كاش محلي** — الترجمات محفوظة في المتصفح

## 📁 بنية المشروع

```
alcpt-forms/
├── index.html              ← الصفحة الرئيسية
├── combined.html           ← التدريب المكثف (reading/listening/all)
├── quiz-template.html      ← قالب HTML للفورمات
├── README.md
├── form-70/
│   ├── index.html          ← اختبار Form 70
│   ├── questions.json      ← 100 سؤال
│   └── audio/              ← 66 ملف صوتي
├── form-72/ ... form-80/   ← نفس البنية
```

## 🚀 التشغيل المحلي

```bash
# من داخل المجلد
python -m http.server 8000
# ثم افتح: http://localhost:8000
```

## 🌐 النشر على GitHub Pages

1. ارفع المستودع لـ GitHub
2. Settings → Pages → Branch: `main` → Save
3. انتظر دقيقة، يطلعلك الرابط

## 📝 إضافة فورمات جديدة

1. أنشئ مجلد `form-XX/`
2. ضع فيه `questions.json` و `audio/`
3. انسخ `quiz-template.html` إلى `form-XX/index.html` وغيّر `__FORM_NUMBER__` إلى XX
4. أضف الفورم لقائمة `FORMS` في `combined.html`
5. أضف بطاقة للفورم في `index.html`

## 📄 صيغة questions.json

```json
[
  {
    "n": 1,
    "section": "listening",
    "en": "The library has a thousand books. How many books are there?",
    "audio": "audio/q01.m4a",
    "options": ["a) 10", "b) 100", "c) 1,000", "d) 10,000"],
    "correct": 2,
    "translation": "",
    "explanation": ""
  }
]
```

- `section`: `"listening"` أو `"reading"`
- `correct`: فهرس الإجابة الصحيحة (0-3)
- `audio`: مسار ملف الصوت أو `null`

## 🙏 المصادر

- **الصوتيات والأسئلة:** [AceLangVox](https://acelangvox.com) — تعليمية غير ربحية
- **الترجمة:** [MyMemory Translate API](https://mymemory.translated.net) (مجاني)
- **المرادفات:** [Free Dictionary API](https://dictionaryapi.dev) (مفتوح المصدر)
