# دليل قالب سينما فليكس — بلوجر

مشغل فيديو شامل + قسم ريلز + تحكم كامل من مُصمم المظهر والتخطيط.

- **القالب:** `blogger-cinema-template.xml`
- **المستودع:** https://github.com/alrayeqtv-boop/blogger-cinema-template
- **رابط التحميل المباشر:** https://raw.githubusercontent.com/alrayeqtv-boop/blogger-cinema-template/main/blogger-cinema-template.xml
- **دليل التحميل المباشر:** https://raw.githubusercontent.com/alrayeqtv-boop/blogger-cinema-template/main/GUIDE.md

---

## 1) تثبيت القالب

1. افتح لوحة بلوجر ← **المظهر**.
2. خذ **نسخة احتياطية** أولاً (السهم الصغير بجانب «استعادة» ← تنزيل).
3. **استعادة ← رفع ملف** ← اختر `blogger-cinema-template.xml`.
4. لو ظهر خطأ `InvalidVariableException: Input: integer`، فأنت رفعت نسخة قديمة؛ حمّل النسخة المحدّثة من الرابط أعلاه (كل المتغيرات `color / font / string`).

---

## 2) التحكم في شكل القالب

### أ) من «المظهر ← تخصيص»
اضغط **متقدم** لتعديل 25 متغيراً وتُرى النتيجة مباشرة:

| المجموعة | المتغيرات |
|---|---|
| الألوان | `bg` الخلفية · `surface` البطاقات · `surface2` العناصر الثانوية · `border` الحدود · `text` النص · `muted` النص الثانوي · `accent` الأساسي · `accent2` الثانوي · `gold` التمييز · `ok` · `danger` · `headerbg` · `footerbg` · `playerbg` · `overlay` |
| الخط | `fontmain` |
| الأبعاد | `containerw` عرض المحتوى · `heroh` ارتفاع السلايدر · `reelw` عرض بطاقة الريلز · `gap` المسافة بين البطاقات |
| الشكل | `radius` استدارة البطاقات · `btnradius` استدارة الأزرار · `gridcols` عدد الأعمدة · `accentgrad` التدرج · `cardshadow` الظل |

### ب) من «التخطيط»
القالب فيه 6 أقسام (كلها تقبل «إضافة عنصر» وسحب الأدوات):
`header` · `nav` · `main` · `sidebar` · `config` · `footer`

أدوات جاهزة قابلة للتعديل بالضغط عليها:

| الأداة | الوظيفة |
|---|---|
| `Header1` | عنوان الموقع ووصفه |
| `PageList1` | روابط الصفحات في شريط التنقل |
| `Blog1` | المشاركات (تُبنى تلقائياً كبطاقات/سلايدر/ريلز/مشغل) |
| `PopularPosts1` | الأكثر مشاهدة في الشريط الجانبي |
| `Label1` | سحابة التصنيفات |
| `HTML1` «إعدادات القالب» | دليل الإضافة + إعدادات JSON لتغيير أسماء التصنيفات |
| `HTML2` «CSS مخصص» | الصق أي CSS إضافي بدون لمس ملف القالب |
| `HTML3` «كود / سكربت إضافي» | الصق أي JavaScript إضافي |
| `HTML4` «حقوق النشر» | نص الفوتر |

### ج) تغيير أسماء التصنيفات
من **التخطيط ← HTML1** عدّل سطر JSON (بدون ما تلمس الكود):
```json
{"reelsLabel":"ريلز","featuredLabel":"مميز","movieLabel":"افلام","seriesLabel":"مسلسلات","heroAutoplay":6000,"relatedCount":8}
```
`heroAutoplay` بالمللي ثانية (0 = إيقاف التبديل التلقائي)، `relatedCount` عدد المشاركات المقترحة.

### د) إعدادات بلوجر الموصى بها
**الإعدادات ← المشاركات ← عرض 20 مشاركة في الصفحة** (أو أكثر) عشان الشبكة تعرض عناوين كافية.

---

## 3) نشر فيلم

1. **مشاركات جديدة** → اكتب عنوان الفيلم.
2. **ضع صورة الغلاف** (Set featured image) — تظهر على البطاقة والسلايدر وخلفية المشغل.
3. التصنيفات: `افلام` (أضف `مميز` لو عايزه يظهر في السلايدر الرئيسي).
4. بدّل إلى **عرض HTML** والصق:
```html
<div class="mv-sources">
https://vidaraa.cc/e/rKQf7QmOe3YqZ
https://youtu.be/xxxxxxxxxxx
</div>
```
- كل سطر داخل الكتلة = **سيرفر بديل** (يظهر كـ «السيرفر 1 / 2 / ...»).
- أي نص تكتبه خارج `mv-sources` يظهر كـ **وصف العمل** أسفل المشغل.
- لو ما حطّيتش غلاف، القالب بيعمل غلاف بديل تلقائياً.

---

## 4) نشر مسلسل له حلقات

كل `<div class="mv-sources">` = **حلقة**، وكل سطر جواها = **سيرفر بديل لتلك الحلقة**:

```html
<div class="mv-sources" data-ep="1" data-ep-title="الحلقة 1">
https://vidaraa.cc/e/CODE_1
https://youtu.be/xxxxxxxxxxx
</div>
<div class="mv-sources" data-ep="2" data-ep-title="الحلقة 2">
https://vidaraa.cc/e/CODE_2
</div>
<div class="mv-sources" data-ep="3" data-ep-title="الحلقة 3">
https://vidaraa.cc/e/CODE_3
</div>
```

- `data-ep` هو الرقم اللي بيظهر على زر الحلقة في شبكة «الحلقات».
- الضغط على حلقة يبدّل الفيديو ويحدّث أزرار السيرفرات تلقائياً.
- **الانتقال التلقائي:** لو روابط الحلقات `.mp4`/`.m3u8`/`.mpd`، عند انتهاء الحلقة بيظهر عدّاد 5 ثواني ثم ينتقل للتالية. أما `vidaraa.cc` وروابط iframe فالانتقال يدوي (iframe لا يُبلّغ عن انتهاء الفيديو).
- **حفظ الموضع:** مكان المشاهدة بيتحفظ لكل رابط في المتصفح.

### مولّد كود الحلقات (للحلقات الكثيرة)
عدّل قائمة الروابط وشغّل، ثم الصق الناتج في عرض HTML:
```python
links = [
    "https://vidaraa.cc/e/CODE_1",
    "https://vidaraa.cc/e/CODE_2",
    "https://vidaraa.cc/e/CODE_3",
]
print("\n".join(
    f'<div class="mv-sources" data-ep="{i}" data-ep-title="الحلقة {i}">\n{u}\n</div>'
    for i, u in enumerate(links, 1)
))
```
التصنيف: `مسلسلات` (و`مميز` لو عايزه في السلايدر).

---

## 5) نشر ريلز

1. مشاركة جديدة بعنوان المقطع.
2. صورة غلاف **عمودية 9:16** (يفضّل).
3. التصنيف: `ريلز`.
4. عرض HTML:
```html
<div class="mv-sources">
https://vidaraa.cc/e/rKQf7QmOe3YqZ
</div>
```
يظهر في شريط «ريلز» بالرئيسية، والضغط يفتح **شاشة ريلز عمودية** بالسحب للأعلى/الأسفل أو أسهم لوحة المفاتيح، مع أزرار إعجاب/مشاركة/كتم.

---

## 6) الروابط المدعومة (المشغل الشامل)

| النوع | أمثلة | طريقة التشغيل |
|---|---|---|
| Vidaraa وكل `/e/CODE` | `https://vidaraa.cc/e/rKQf7QmOe3YqZ` | iframe |
| YouTube / Shorts | `youtube.com/watch?v=...` · `youtu.be/...` | تضمين YouTube |
| Vimeo | `vimeo.com/123456` | player.vimeo.com |
| Dailymotion | `dailymotion.com/video/...` | تضمين Dailymotion |
| Google Drive | `drive.google.com/file/d/ID/view` | `/preview` |
| Streamtape / Uqload / Dood / أي صفحة تضمين | أي رابط http(s) | iframe مباشر |
| مباشر | `.mp4` `.webm` `.ogg` `.mov` | عنصر `<video>` + تحكم مخصص |
| بث | `.m3u8` (HLS) · `.mpd` (DASH) | hls.js / dash.js |

**مميزات المشغل:** تبديل السيرفرات والحلقات · سرعة 0.5x–2x · اختيار الجودة (HLS) · الترجمة · تخطي ±10 ث · استئناف المشاهدة · صورة داخل صورة (PiP) · وضع المسرح · إطفاء الأنوار · ملء الشاشة · مشاركة · اختصارات لوحة المفاتيح (`Space/K` تشغيل، `←/→` تخطي، `↑/↓` صوت، `M` كتم، `F` ملء الشاشة، `Esc` إغلاق القوائم).

---

## 7) استكشاف الأخطاء

| المشكلة | الحل |
|---|---|
| `InvalidVariableException: Input: integer` | استخدم النسخة المحدّثة من رابط التحميل (المتغيرات `string` بدل `integer`) |
| بطاقة بدون صورة | ضع «صورة مميزة» للمشاركة، أو أضف `data-poster="https://...jpg"` على `mv-sources` |
| المشغل لا يظهر / «لا يوجد رابط» | تأكد إن الرابط داخل `<div class="mv-sources">` وسطر واحد لكل رابط، وبصيغة `https://` |
| الفيديو لا يعمل من iframe | جرّب سيرفراً آخر، أو «تبويب جديد»، أو افتح الرابط مباشرة للتحقق من نشاطه |
| الريلز لا تظهر | التصنيف لازم يطابق `reelsLabel` في إعدادات JSON (الافتراضي `ريلز`) |
| عدد البطاقات قليل | الإعدادات ← عرض 20+ مشاركة في الصفحة |
