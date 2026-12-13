# قالب الدروس اليومية (Lessons template)

الصفحات هنا **مولَّدة** من مجلد المصدر `/workspace/kaust-stage2-quiz/lessons-src/` (خارج مجلد النشر). كل ملف HTML في هذا المجلد مستقل (CSS و JS داخله) ويعتمد فقط على Google Fonts.

## الملفات
| الملف | وظيفته |
|---|---|
| `index.html` | الصفحة الرئيسية للدروس (مولّدة من `schedule.mjs`) |
| `lesson-01.html` | درس نظري (مولّد من `content/lesson-01.mjs`) |
| `practical-01.html` | درس عملي + Colab (مولّد من `practical.mjs`) |
| `notebooks/practical-01.ipynb` | الـ notebook للتمرين (5 Tasks، خلايا فاضية) |
| `notebooks/practical-01-solution.ipynb` | الحل (مجرّب بالتشغيل ومعه المخرجات) |

## إضافة درس نظري جديد (3 خطوات)
1. انسخ `lessons-src/content/lesson-01.mjs` إلى `lesson-02.mjs` وغيّر الحقول:
   - `id`, `n`, `dateISO`, `title` (الكلمة اللي بالذهبي داخل `<em>`), `subtitle`, `slidesLabel`, `lede`, `prefix`, `explainQ`.
   - `concepts[]`: لكل مفهوم: `title, slides, why, analogy, def{en,ar,extra}, tryQ, tryA, code{src,body}?, trap`.
   - `summary[]` و `glossary[]` (English, المعنى, مثال).
   - `quiz.questions[]`: `{q, options[4], answer (نص الخيار الصحيح)، explain}` — الدرس 1: 5 أسئلة عن اليوم؛ بعده 3 عن اليوم + 2 مراجعة.
2. في `lessons-src/build.mjs` أضف سطر `buildLesson(...)` للملف الجديد (نفس سطر lesson-01) أو اعمل حلقة على كل ملفات `content/`.
3. فعّل الدرس في `schedule.mjs`: غيّر `theory:{available:false}` إلى `available:true` (وكذلك `practical`)، ثم شغّل:
   `cd lessons-src && node build.mjs`

> **تفعيل درس = سطر واحد**: `available:true` في `schedule.mjs`. (أو عدّل مصفوفة `window.LESSONS` داخل `index.html` مباشرة لو بدون إعادة بناء.)

## الصيغ المهمة داخل المحتوى
- `[[English text]]` ← يتحول تلقائياً إلى مقطع إنجليزي معزول (LTR) داخل الجملة العربية. استخدمه لكل مصطلح أو معادلة (`[[ŷ = 2x + 1]]`).
- `<b>`, `<br>`, `<span class="en">` مسموحة داخل النصوص.
- `tryA` (الحل) يظهر مطويّاً داخل `<details>`.
- الكود: `code.body` نص عادي، والتعليقات العربية بعد `#` تتلوّن تلقائياً.
- لا تخترع أرقام: كل مثال رقمي لازم تتأكد منه (أو شغّله) قبل النشر.

## درس عملي جديد
1. عدّل/انسخ `lessons-src/make_notebooks.py` (النص، الـ Tasks، حل كل Task) ثم شغّله بالـ venv: `/workspace/nbenv/bin/python make_notebooks.py`.
2. نفّذ الحل للتأكد: `/workspace/nbenv/bin/jupyter nbconvert --to notebook --execute --inplace practical-NN-solution.ipynb`.
3. انسخ `practical.mjs` إلى ملف جديد (أو حوّله لدالة بباراميتر) وحدّث المفاهيم/الجدول/الـ Tasks/المتوقع، وغيّر رابط Colab.
**شكل الـ notebook (مثل اختبار KAUST):** markdown فيه "# Part N" و "**Tasks:**" مرقّمة، وبعدها خلايا code فاضية فيها فقط `# Task N: Write your code here:`، وأول خلية جاهزة تحمّل البيانات. بالضبط 5 Tasks.
رابط Colab: `https://colab.research.google.com/github/Tegnh/kaust-stage2-quiz/blob/main/lessons/notebooks/practical-NN.ipynb` (يشتغل بعد النشر على GitHub).

## الاختبار
`node lessons-src/verify.cjs` (الدرس 1 + الصفحة الرئيسية، على 390px و 1280px) و `node lessons-src/verify2.cjs` (الدرس العملي + زر الاختبار الكبير). اللقطات تنحفظ في `/workspace/kaust-stage2-quiz/shots/`.

## التصميم
نمط Atelier Solenne: خلفية كريمية `#efe6dc`، ذهبي `#b08a4a`، طيني `#c4673f`، خط Amiri للعربي و Cormorant Garamond للإنجليزي، قوس (arch) مرسوم بـ SVG، وحركات fade/rise خفيفة (تحترم prefers-reduced-motion). الستايل في `lessons-src/style.css`.

## المحفوظات المحلية (localStorage)
`kaust_s2_lessons_v1` (آخر نتيجة للاختبار المصغر لكل درس)، `kaust_s2_explain_<id>` (مسودة «اشرحها بكلامك»). كلها داخل try/catch لأن بعض المتصفحات الداخلية تمسحها.
