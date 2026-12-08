# ابدأ من هنا — بوابة تسليم كتابة «لعنة فيلمار» لأي نموذج ذكاء اصطناعي (`START HERE`)

**الحالة:** `CANON / MODEL-AGNOSTIC ONBOARDING (Tier 5)` | **آخر تحديث:** `2026-12-08`
**الهدف:** تمكين **أي نموذج ذكاء اصطناعي أو كاتب بشري** من استلام مشروع رواية **«لعنة فيلمار» (`HUKM-Novel`)** وكتابة **أي فصل مستهدف (`008–Final`)** باستمرارية وجودة كاملتين **دون أي اعتماد على ذاكرة محادثات سابقة**.

---

## 1. القاعدة الحاكمة قبل فتح أي ملف (`Authority & Anti-Conflict Rule`)

> **عند وجود أي تعارض بين ملفين، اتبع هرمية السلطة في [`PROJECT/FILE_AUTHORITY_HIERARCHY.md`](../../PROJECT/FILE_AUTHORITY_HIERARCHY.md). لا تدمج نسختين متعارضتين من Canon. لا تستخدم ملفًا تاريخيًا (`HISTORICAL REFERENCE — SUPERSEDED`) لتجاوز ملف معتمد أحدث.**

---

## 2. خطوات الدخول السياقي لكتابة أي فصل `[XXX]` (لا تقرأ المستودع كله!)

1. **حدد رقم الفصل المستهدف `[XXX]` وحالة بطاقته:** افتح [`CHAPTER_DOSSIER_PROGRESS.md`](CHAPTER_DOSSIER_PROGRESS.md) لمعرفة الأرك الذي يتبعه الفصل وهل بطاقته الفردية (`STORY/CHAPTER_DOSSIERS/XXX_DOSSIER.md`) مكتملة أم ناقصة.
2. **تحقق من شرط البطاقة الفردية (إلزامي):**
   - إذا وُجدت بطاقة فردية بحالة `REVIEWED` أو `APPROVED`، اقرأها كاملةً كمرجعك التنفيذي المباشر.
   - **إذا لم توجد بطاقة فردية للفصل (أو كان الفصل مغطىً بكتلة مجمعة فقط):** يُحظر كتابة الفصل مباشرةً! أنشئ أولًا بطاقة فردية وفق [`CHAPTER_DOSSIER_TEMPLATE.md`](CHAPTER_DOSSIER_TEMPLATE.md) من المراجع المعتمدة، وأجرِ مراجعة استمرارية، وإذا تضمنت قرار Canon غير محسوم فأوقف الكتابة وانتظر اعتماد المستخدم.
3. **اقرأ المراجع الأساسية الحاكمة (ترتيب إلزامي):**
   - [`PROJECT/FILE_AUTHORITY_HIERARCHY.md`](../../PROJECT/FILE_AUTHORITY_HIERARCHY.md)
   - [`CANON/DECISIONS.md`](../../CANON/DECISIONS.md) + [`PROJECT/MASTER_NAMING_REGISTRY.md`](../../PROJECT/MASTER_NAMING_REGISTRY.md)
   - [`STORY/MASTER_STORY_ARCHITECTURE.md`](../MASTER_STORY_ARCHITECTURE.md)
   - ملف الأرك المعني فقط في `STORY/ARC_OUTLINE/ARC_0X_*.md`
   - بطاقة الفصل الفردية `STORY/CHAPTER_DOSSIERS/XXX_DOSSIER.md`
   - الفصل السابق المكتوب فعليًا (`STORY/CHAPTERS/[XXX-1].md`)
   - [`STORY/CONTINUITY/CONTINUITY_DATABASE.md`](../CONTINUITY/CONTINUITY_DATABASE.md) + [`STORY/CONTINUITY/CHARACTER_KNOWLEDGE_MATRIX.md`](../CONTINUITY/CHARACTER_KNOWLEDGE_MATRIX.md)
   - [`STORY/WRITING_BIBLE.md`](../WRITING_BIBLE.md) + [`CHAPTER_QA_CHECKLIST.md`](CHAPTER_QA_CHECKLIST.md)
4. **اقرأ المراجع السياقية حسب حاجة الفصل فقط:**
   - ملفات الشخصيات المشاركة فقط (`CHARACTERS/`) + [`RELATIONSHIP_NETWORK.md`](../../CHARACTERS/RELATIONSHIP_NETWORK.md)
   - [`SEEDS_REGISTRY.md`](../SEEDS_AND_ECHOES/SEEDS_REGISTRY.md) + [`MYSTERIES_AND_SUBPLOTS_BIBLE.md`](../SEEDS_AND_ECHOES/MYSTERIES_AND_SUBPLOTS_BIBLE.md) (عند ارتباط سر أو خط فرعي)
   - [`ECONOMY_SYSTEM.md`](../../TECHNOLOGY/ECONOMY_SYSTEM.md) (عند وجود معاملات مالية أو إمداد)
   - ملفات العالم/القوة/الأجناس المتخصصة عند ارتباط الفصل بها (مثل [`NON_HUMAN_SPECIES_BIBLE.md`](../../WORLD/CIVILIZATIONS/NON_HUMAN_SPECIES_BIBLE.md) بدءًا من الأرك `3`).
5. **ماذا تفعل إذا وجدت تعارضًا أو نقصًا؟**
   - طبّق هرمية [`FILE_AUTHORITY_HIERARCHY.md`](../../PROJECT/FILE_AUTHORITY_HIERARCHY.md) لإصلاح المرجع الأدنى فقط.
   - إذا كان النقص/التعارض يمس Canon أو قرارًا إبداعيًا غير معتمد، سجّله كـ `UNRESOLVED` في قسم `15` من البطاقة وتوقف قبل الافتراض.

---

## 3. خريطة ملفات حزمة التسليم (`STORY/AI_WRITING_HANDOFF/`)

| الملف | الوظيفة | متى يُستخدم؟ |
|---|---|---|
| [`START_HERE.md`](START_HERE.md) | خريطة الدخول السياقي لأي فصل | عند بدء أي جلسة جديدة |
| [`MASTER_WRITING_PROMPT.md`](MASTER_WRITING_PROMPT.md) | البرومبت التنفيذي الصالح لأي فصل | لتكليف أي نموذج بكتابة فصل محدد |
| [`CHAPTER_DOSSIER_TEMPLATE.md`](CHAPTER_DOSSIER_TEMPLATE.md) | القالب الموحد (`15` قسمًا) للبطاقة الفردية | لإنشاء أو تدقيق بطاقة أي فصل قبل كتابته |
| [`CHAPTER_DOSSIER_PROGRESS.md`](CHAPTER_DOSSIER_PROGRESS.md) | سجل التقدم وحالة كل فصل (`001–Final`) | لمعرفة الجاهز والناقص والمعلّق |
| [`CHAPTER_CONTEXT_TEMPLATE.md`](CHAPTER_CONTEXT_TEMPLATE.md) | قالب حزمة السياق القابل لأي فصل | لتجهيز بطاقة حقائق الجلسة قبل المسودة |
| [`CHAPTER_QA_CHECKLIST.md`](CHAPTER_QA_CHECKLIST.md) | معايير الجودة (`Quality Before Quantity`) | إلزامي بعد المسودة وقبل اعتماد الفصل |
| [`MODEL_HANDOFF_PROTOCOL.md`](MODEL_HANDOFF_PROTOCOL.md) | بروتوكول التسليم والإغلاق بلا ذاكرة سابقة | إلزامي عند تسليم الراية بعد كل فصل |
