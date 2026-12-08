# الدليل النهائي لبيئة الإنتاج الروائي — FINAL PRODUCTION BLUEPRINT (`لعنة فيلمار`)

**الحالة:** `PRODUCTION READY` | **التاريخ:** `2026-12-08`  
**الهدف:** المرجع الموحّد الذي يمكّن أي كاتب أو نموذج ذكاء اصطناعي من فهم المشروع فورًا وبدء كتابة الفصل التالي (`STORY/CHAPTERS/006.md`) دون الحاجة لقراءة المستودع كاملًا.

---

## 1. خريطة المراجع السريعة (اقرأ هذه قبل كتابة أي فصل)
1. **القرارات والمحظورات:** [CANON/DECISIONS.md](../CANON/DECISIONS.md) (`C-001`–`C-033`) + [CANON/CANON_RULES.md](../CANON/CANON_RULES.md).
2. **أين توقفنا الآن (الحالة الحية):** [STORY/CONTINUITY/CONTINUITY_DATABASE.md](../STORY/CONTINUITY/CONTINUITY_DATABASE.md) (اليوم 5، مع بن 130 فضية، متبقي `4` أيام لاختبار أركس، الهدف التالي: لقاء **لين** في كاليبرا).
3. **مخطط الفصل التالي والأركات:** [STORY/ARC_OUTLINE/FIRST_20_CHAPTERS_DETAILED.md](../STORY/ARC_OUTLINE/FIRST_20_CHAPTERS_DETAILED.md) (الفصل 6: *تاجرة كاليبرا*) + [FIRST_100_CHAPTERS_ROADMAP.md](../STORY/ARC_OUTLINE/FIRST_100_CHAPTERS_ROADMAP.md) + [FACTIONS_AND_CHARACTERS_ARC_MATRIX.md](../STORY/ARC_OUTLINE/FACTIONS_AND_CHARACTERS_ARC_MATRIX.md).
4. **أسلوب الكتابة الموحّد:** [STORY/WRITING_BIBLE.md](../STORY/WRITING_BIBLE.md).
5. **الموسوعة المرجعية عند الحاجة:**
   - العالم: `WORLD/` (`THE_GREAT_VEIL_MATRIX.md`, `01_YOUNG_BELT.md`, `02_MIDDLE_BELT.md`, `03_ANCIENT_BELT.md`, `GALACTIC_GEOGRAPHY_MAP.md`, `SIRIS_ENCYCLOPEDIA.md`, `COSMIC_TIMELINE.md`, `RESOURCES_DATABASE.md`).
   - القوة: `POWER_SYSTEM/` (`RANKS_DEEP_DIVE.md`, `FIVE_PATHS_ENCYCLOPEDIA.md`, `ENGINEERING_AND_MATRICES.md`, `FAST_PATHS_AND_TRADEOFFS.md`, `COMBAT_DESIGN_SYSTEM.md`).
   - الشخصيات والمؤسسات: `CHARACTERS/CHARACTER_INDEX.md` (`140+` شخصية) + `FACTIONS/` (`47` مؤسسة في `FIVE_SHADOW_FACTIONS.md`, `REGIONAL_DOSSIERS/01–03`, `FACTION_RELATIONSHIP_MATRIX.md`) + `EMPIRE/` + `TECHNOLOGY/`.

---

## 2. النموذج الموحّد لكتابة الفصل (Chapter Writing Template)
```markdown
# الفصل [الرقم]: [العنوان]

[النص الأدبي: 1,800 – 2,800 كلمة، فصحى معاصرة، Third-Person Limited، زمن ماضٍ ثابت]
[فاصل المشاهد عند تغيير المكان أو المنظور: ---]
```

---

## 3. نظام ضمان الجودة الدائم (16-Step QA Pipeline)
لا يُعتمد أي فصل جديد قبل اجتياز الخطوات الـ 16 التالية:
1. مراجعة مخطط الفصل في `FIRST_20_CHAPTERS_DETAILED.md` أو `FIRST_100_CHAPTERS_ROADMAP.md`.
2. مراجعة قواعد `CANON/DECISIONS.md` والمحظورات في `CANON/CANON_RULES.md`.
3. كتابة المسودة وفق `STORY/WRITING_BIBLE.md`.
4. مراجعة المنطق والسببية (لا مصادفات منقذة، لكل نجاح ثمن).
5. مراجعة أصوات الشخصيات واستقلاليتها (عدم تشابه الحوار).
6. مراجعة الحوار (إزالة الشرح المصطنع للمعلومات المعروفة).
7. مراجعة الإيقاع وتنوع المشاهد.
8. مراجعة الوصف الحسي وتجنب المحاضرات الموسوعية.
9. مراجعة الاستمرارية (الأعمار، الميزانية، الإصابات، المسافات، الرتب).
10. مراجعة المعلومات الجديدة التي اكتسبتها كل شخصية.
11. تحديث `Character Tracking` في `STORY/CONTINUITY/CONTINUITY_DATABASE.md`.
12. تحديث `Timeline Tracking` في `CONTINUITY_DATABASE.md`.
13. تحديث `Power Tracking` (إن حدث تطور أو اختراع جديد في `SCIENCE_AND_INVENTIONS.md`).
14. تحديث `STORY/SEEDS_AND_ECHOES/SEEDS_REGISTRY.md`.
15. إضافة سطر الفصل إلى `Chapter Ledger` في `CONTINUITY_DATABASE.md`.
16. مراجعة نهائية وCommit على Git.

---

## 4. نقطة البداية الفورية للكتابة
- **الملف التالي المطلوب إنشاؤه:** `STORY/CHAPTERS/006.md` — **«الفصل السادس: تاجرة كاليبرا»**.
- **المدخل الدقيق:** مساء اليوم الخامس؛ يتسلل بن وكيران من حي المنبوذين نحو سوق كاليبرا لمقابلة التاجرة **لين** ومحاسبتها **ميراي** وعقد صفقة ندية تمنحهما كفالة تجارية لاختبارات أكاديمية أركس (المتبقي لها 4 أيام).
