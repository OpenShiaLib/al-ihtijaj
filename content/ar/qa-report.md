# Source QA — al-ihtijaj (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 352 |
| blocks | 15989 |
| source → extracted chars | 1,456,310 → 1,456,323 (-0.001% lost) |
| print page markers | 1457 |
| footnote refs / bodies | 4150 / 4074 |

## Blocking (0)

- none

## Warnings (20)

- duplicate chapter title x2: هوية الکتاب
- duplicate chapter title x14: اشارة
- duplicate chapter title x2: احتجاجه عليه السّلام
- duplicate chapter title x2: الفهارس العامة
- duplicate chapter title x2: سورة البقرة
- duplicate chapter title x2: سورة آل عمران
- duplicate chapter title x2: سورة النّساء
- duplicate chapter title x2: سورة المائدة
- duplicate chapter title x2: سورة الأعراف
- duplicate chapter title x2: سورة التّوبة
- duplicate chapter title x2: سورة الكهف
- duplicate chapter title x2: سورة الإخلاص
- duplicate chapter title x2: فهرس الأشعار
- duplicate chapter title x2: فهرس الموضوعات
- duplicate chapter title x2: تعريف مرکز
- duplicate chapter title x2: «ي»
- 281 paragraph(s) shorter than 12 chars — check for fragments
- 2 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز
- 50 footnote reference(s) with no body (first: ch-009: ['588'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
