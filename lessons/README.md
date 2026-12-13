# قالب الدروس اليومية (Lessons template)

الصفحات هنا **مولَّدة** من مجلد المصدر `/workspace/kaust-stage2-quiz/lessons-src/` (خارج مجلد النشر). كل ملف HTML في هذا المجلد مستقل (CSS و JS داخله). الخطوط **مستضافة محلياً** في `fonts/` (بدون Google Fonts)، والصفحات ما تحتاج أي شيء خارجي ماعدا رابط Colab.

## الملفات
| الملف | وظيفته |
|---|---|
| `index.html` | الصفحة الرئيسية للدروس (مولّدة من `schedule.mjs`) |
| `lesson-01.html` | درس نظري (مولّد من `content/lesson-01.mjs`) |
| `practical-01.html` | درس عملي + Colab (مولّد من `practical.mjs`) |
| `notebooks/practical-01.ipynb` | الـ notebook للتمرين (5 Tasks، خلايا فاضية) |
| `notebooks/practical-01-solution.ipynb` | الحل (مجرّب بالتشغيل ومعه المخرجات) |
| `fonts/*.woff2` | الخطوط المحلية (Amiri و Cormorant Garamond و Jost)، من `lessons-src/fonts.css` |
| `data/titanic.csv` | نسخة من Titanic (891 صف) يقرأها الـ notebook؛ الاحتياط رابط datasciencedojo |
| `favicon.svg` / `apple-touch-icon.png` / `og.png` | أيقونات ومعاينة المشاركة (1200×630)، تُولَّد بـ `node lessons-src/make_assets.cjs` |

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
- الكود: `code.body` نص عادي. الدالة `renderCode` (في `lessons-src/post.mjs`) تحط كل **تعليق عربي** في سطر RTL مستقل فوق الكود (لا يتبعثر ولا يتجاوز العرض)، والتعليقات الإنجليزية تبقى inline.
- **ما تحتاج تكتب [[ ]] لكل شي**: `post.mjs` (post-processing تشتغل تلقائياً على كل صفحة داخل `write()`) تلف أي مقطع لاتيني أو معادلة بـ `<span class="en" dir="ltr" lang="en">` عشان الأسهم (Model ← Loss) والمعادلات (2×10+1 = 21) ما تنعكس، وتضيف `lang="en"`، وتربط «الـ» مع المصطلح بـ `.nw`. ما يُلف: `<pre>` و `<em>` و `.caps`...
- الأرقام lining (`font-variant-numeric:lining-nums`) على كل الصفحة.
- لا تخترع أرقام: كل مثال رقمي لازم تتأكد منه (أو شغّله) قبل النشر.

## درس عملي جديد
1. عدّل/انسخ `lessons-src/make_notebooks.py` (النص، الـ Tasks، حل كل Task) ثم شغّله بالـ venv: `/workspace/nbenv/bin/python make_notebooks.py`.
2. نفّذ الحل للتأكد: `/workspace/nbenv/bin/jupyter nbconvert --to notebook --execute --inplace practical-NN-solution.ipynb`.
3. انسخ `practical.mjs` إلى ملف جديد (أو حوّله لدالة بباراميتر) وحدّث المفاهيم/الجدول/الـ Tasks/المتوقع، وغيّر رابط Colab.
**مصدر البيانات في الـ notebook:** خلية الإعداد تجرّب `PRIMARY_URL` (نسخة المستودع `.../Tegnh/kaust-stage2-quiz/main/lessons/data/titanic.csv`) وإذا فشلت تستخدم `FALLBACK_URL` (datasciencedojo) وتحط الناتج في `DATA_URL`. (قبل النشر الأول يرجع 404 فيشتغل الاحتياط.)
**شكل الـ notebook (مثل اختبار KAUST):** markdown فيه "# Part N" و "**Tasks:**" مرقّمة، وبعدها خلايا code فاضية فيها فقط `# Task N: Write your code here:`، وأول خلية جاهزة تحمّل البيانات. بالضبط 5 Tasks.
رابط Colab: `https://colab.research.google.com/github/Tegnh/kaust-stage2-quiz/blob/main/lessons/notebooks/practical-NN.ipynb` (يشتغل بعد النشر على GitHub).

## الاختبار
شغّل سيرفر محلي ثم الفحص الكامل:
`cd /workspace/kaust-stage2-quiz/publish && python3 -m http.server 8765 &` ثم `node lessons-src/verify.cjs` (يفحص الرئيسية + الدرس النظري + العملي + زر الاختبار على 320 و 390 و 1280، وكذلك 1280×800 (زر «ادخل» فوق الطي) وبدون JavaScript). اللقطات في `/workspace/kaust-stage2-quiz/shots/v2/`. بعدها `cd test && node run.js` (الفشل الوحيد المعروف: تشابه Q16/Q17 القديم).
الفحص يتأكد من: عدم وجود overflow أفقي، تعليقات الكود RTL، عزل الأسهم والمعادلات، `lang="en"`، أحجام اللمس ≥44px، حد أدنى للخط 15px، التباين (WCAG AA) للعناصر الأساسية، عدم طلب Google Fonts، الـ meta/OG/الأيقونات، أفضل نتيجة تبقى بعد إعادة أسوأ، وأن الإجابة الصحيحة ليست الأطول، وأن الشرح لا يحتوي «الخيار N».

## قواعد القالب (ورثتها كل الدروس الجديدة)
- **التباين:** نص ذهبي صغير `--gold-text (#78592a)`، ذهبي كبير `--gold-large (#8a6a30)`، طيني `--terra-text (#a8472a)`، نص المقفل `#6d6255`. لا تستخدم `#b08a4a` لنص على الخلفية الكريمية (للخلفيات الداكنة فقط).
- **الخط:** محتوى ≥15px، النصوص الزخرفية (caps) ≥12px.
- **اللمس:** كل رابط/زر/ملخص ≥44px ارتفاع. حلقة التركيز 3px solid #78592a.
- **الـ nav:** لكل `<nav>` `aria-label` فريد.
- **الـ head:** يُولَّد من `head(title,{file,desc})` في `build.mjs` (description، Open Graph، twitter card، favicon، preload للخطوط). مرّر `desc` لكل صفحة جديدة.
- **بدون JS:** `<noscript>` يظهر المحتوى كله؛ والرئيسية فيها قائمة روابط ثابتة.
- **الجداول:** `.tbl-sm` تتلف تلقائياً في `.scroll-x`؛ والنصوص الطويلة (مسارات الملفات) تنكسر بـ `overflow-wrap:anywhere`.
- **الاختبار المصغر:** خيارات متقاربة الطول (الصحيح ليس الأطول)، والشرح لا يشير لرقم الخيار (الخيارات تُخلط)، و«إعادة المحاولة» تحفظ أفضل نتيجة (`best`).

## التصميم
نمط Atelier Solenne: خلفية كريمية `#efe6dc`، ذهبي `#b08a4a`، طيني `#c4673f`، خط Amiri للعربي و Cormorant Garamond للإنجليزي، قوس (arch) مرسوم بـ SVG، وحركات fade/rise خفيفة (تحترم prefers-reduced-motion). الستايل في `lessons-src/style.css`.

## المحفوظات المحلية (localStorage)
`kaust_s2_lessons_v1` (آخر نتيجة وأفضل نتيجة `best` للاختبار المصغر لكل درس)، `kaust_s2_explain_<id>` (مسودة «اشرحها بكلامك»). كلها داخل try/catch لأن بعض المتصفحات الداخلية تمسحها.
