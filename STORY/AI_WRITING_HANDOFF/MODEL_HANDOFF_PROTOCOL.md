# بروتوكول تسليم الراية بين النماذج والعمل المستمر — Model Handoff Protocol

**الحالة:** `CANON / ZERO-MEMORY HANDOFF PROTOCOL (Tier 5)` | **آخر تحديث:** `2026-12-08`
**المبدأ الحاكم:** يجب أن يستطيع أي نموذج جديد استلام المشروع وكتابة أي فصل **من الملفات وحدها دون أي اعتماد على ذاكرة النموذج السابق أو ملخص المحادثة أو افتراضات غير موثقة**.

---

## 1. شرط التسليم الإلزامي قبل كتابة أي فصل (`Individual Chapter Dossier Gate`)
- **قاعدة حاسمة:** يُمنع أي نموذج من كتابة فصل جديد اعتمادًا على كتلة مجمعة في ملف الأرك فقط.
- إذا لم توجد بطاقة فردية للفصل في `STORY/CHAPTER_DOSSIERS/XXX_DOSSIER.md` (أو كانت حالتها `NOT STARTED` / `IN PROGRESS` / `BLOCKED`):
  1. ينشئ النموذج أولًا بطاقة فردية كاملة وفق [`CHAPTER_DOSSIER_TEMPLATE.md`](CHAPTER_DOSSIER_TEMPLATE.md) بالاعتماد على المراجع المعتمدة فقط وفق [`FILE_AUTHORITY_HIERARCHY.md`](../../PROJECT/FILE_AUTHORITY_HIERARCHY.md).
  2. يجري مراجعة استمرارية شاملة للبطاقة مقابل `CONTINUITY_DATABASE.md` و`CHARACTER_KNOWLEDGE_MATRIX.md` و`SEEDS_REGISTRY.md`.
  3. إذا تضمنت البطاقة قرار Canon غير محسوم أو عنصرًا مؤثرًا بحالة `UNRESOLVED`، يتوقف النموذج وينتظر اعتماد المستخدم قبل بدء الكتابة.

---

## 2. خطوات الإغلاق والتسليم بعد اعتماد كل فصل (`Post-Chapter Sync`)

بعد اجتياز الفصل (`STORY/CHAPTERS/XXX.md`) لمراجعة [`CHAPTER_QA_CHECKLIST.md`](CHAPTER_QA_CHECKLIST.md)، يُنفَّذ التحديث التالي قبل إنهاء الجلسة:

1. **[`STORY/CONTINUITY/CONTINUITY_DATABASE.md`](../CONTINUITY/CONTINUITY_DATABASE.md):**
   - تحديث «آخر فصل مُسجَّل»، وجدول الشخصيات، والخط الزمني، والسجل المالي بالمعاملة الواحدة (مع الفصل بين رصيد بن ورصيد سارا والسيولة المجمعة والالتزامات غير المدفوعة)، وتصنيف كل عنصر بحالته (`CONFIRMED / PLANNED / INFERRED / UNRESOLVED`).
2. **[`STORY/CONTINUITY/CHARACTER_KNOWLEDGE_MATRIX.md`](../CONTINUITY/CHARACTER_KNOWLEDGE_MATRIX.md):**
   - تحديث ما عرفته أو جهلته كل شخصية بعد أحداث الفصل.
3. **[`STORY/SEEDS_AND_ECHOES/SEEDS_REGISTRY.md`](../SEEDS_AND_ECHOES/SEEDS_REGISTRY.md) و[`MYSTERIES_AND_SUBPLOTS_BIBLE.md`](../SEEDS_AND_ECHOES/MYSTERIES_AND_SUBPLOTS_BIBLE.md):**
   - تسجيل البذور الجديدة أو المحصودة وتحديث الخطوط الفرعية المتأثرة.
4. **[`CHARACTERS/RELATIONSHIP_NETWORK.md`](../../CHARACTERS/RELATIONSHIP_NETWORK.md) و[`CHARACTER_INDEX.md`](../../CHARACTERS/CHARACTER_INDEX.md):**
   - تحديث العلاقات المتغيرة أو إضافة أي شخصية جديدة ظهرت فعليًا.
5. **[`CHAPTER_DOSSIER_PROGRESS.md`](CHAPTER_DOSSIER_PROGRESS.md):**
   - تحديث حالة بطاقة الفصل وتحديد الفصل التالي الجاهز للتنفيذ.
6. **الفحص الآلي (`Sanity Gate`):**
   - التحقق من عدم وجود قوائم نقطية داخل `STORY/CHAPTERS/*.md`.
   - التحقق من عدم وجود أسماء مهملة من `PROJECT/MASTER_NAMING_REGISTRY.md`.
   - تشغيل `git diff --check` للتأكد من خلو الملفات من أخطاء المسافات.

---

## 3. قواعد حسم التعارض والسيطرة على الصلاحيات
- **هرمية السلطة:** عند أي تعارض بين ملفين، اتبع [`PROJECT/FILE_AUTHORITY_HIERARCHY.md`](../../PROJECT/FILE_AUTHORITY_HIERARCHY.md). لا تدمج نسختين متعارضتين من Canon، ولا تستخدم ملفًا تاريخيًا (`HISTORICAL REFERENCE — SUPERSEDED`) لتجاوز ملف معتمد أحدث.
- **عدم تحويل `PLANNED` إلى `CONFIRMED`:** أي دفعة مالية أو حدث مخطط له في فصل لاحق (مثل دفعة الـ `5` فضيات لأوريان في `ف10` أو نفقة المأوى في `ف9`) يظل `PLANNED` أو `UNRESOLVED` ولا يُخصم من الرصيد المؤكد قبل كتابة فصله الفعلي.
- **حظر القرارات الكانونية المنفردة وعمليات Git غير المصرح بها:** لا تغيّر قرارات Canon دون اعتماد المستخدم، ولا تنفذ `git commit` أو `git push` إلا بطلب صريح.
