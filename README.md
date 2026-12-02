# قالب موقع مدرسة — أكاديمية النيل الدولية
**VIZORA · School Website Template (Arabic, RTL)**

قالب موقع مدرسة كامل بالعربية، جاهز للنشر: ست صفحات تعريفية، لوحة إدارة، وبوابة ولي أمر — بلا أي مكتبة خارجية، وبسرعة تحميل أقل من ثانية.

A complete Arabic (RTL) school website template: six public pages, an admin dashboard, a parent portal, zero external dependencies.

| | |
| --- | --- |
| **معاينة مباشرة / Live preview** | https://volex960.github.io/school/ |
| **ديمو تفاعلي / Interactive demo** | https://volex960.github.io/school/demo/ |
| **لوحة الإدارة / Admin dashboard** | https://volex960.github.io/school/admin/ |
| **بوابة المستخدم / User portal** | https://volex960.github.io/school/portal/ |
| **دليل التركيب** | [`INSTALL-ar.md`](INSTALL-ar.md) |
| **الترخيص** | VIZORA Commercial License v1.0 — [`LICENSE.md`](LICENSE.md) |

## بيانات دخول الديمو
| الدور | البريد | كلمة المرور |
| --- | --- | --- |
| مدير المدرسة | `admin@demo.com` | `demo1234` |
| ولي أمر | `parent@demo.com` | `demo1234` |

الديمو يعمل في المتصفح فقط، ببيانات وهمية، ولا يحتاج خادمًا.

---

## ما يوجد داخل القالب

1. **الصفحة الرئيسية** — واجهة، إحصاءات متحركة، مزايا، المراحل، أخبار بتبويبات، معرض، آراء أهالي، ودعوة لزيارة.
2. **عن الأكاديمية** — القصة، الرسالة والرؤية والقيم، فريق القيادة.
3. **المراحل الدراسية** — أربع مراحل بتفاصيلها، وجدول مقارنة.
4. **التسجيل والقبول** — خطوات القبول، المستندات، جدول المصروفات، أسئلة شائعة، ونموذج تقديم.
5. **الأخبار والفعاليات** — شبكة أخبار مع تصفية.
6. **تواصل معنا** — بيانات التواصل، مواعيد العمل، مكان الخريطة، ونموذج رسالة.
7. **لوحة الإدارة** (`/admin/`) — نظرة عامة، الطلاب (بحث وتصفية وإضافة)، الحضور، الرسوم.
8. **بوابة ولي الأمر** (`/portal/`) — الدرجات، الحضور، المصروفات، رسائل المدرسة.
9. **صفحة الديمو** (`/demo/`) — الدخول إلى اللوحتين بضغطة واحدة.

## الملفات

```
index.html  about.html  stages.html  admissions.html  news.html  contact.html
admin/index.html      لوحة الإدارة (ديمو)
portal/index.html     بوابة ولي الأمر (ديمو)
demo/index.html       صفحة الدخول للديمو
assets/css/style.css  تصميم الموقع
assets/css/dash.css   تصميم اللوحات
assets/js/main.js     حركة الموقع والنماذج
assets/js/dash.js     منطق اللوحات (جلسة، بحث، إضافة، رسم بياني)
assets/img/           صور القالب + الأيقونة
INSTALL-ar.md         دليل التركيب خطوة بخطوة
LICENSE.md            الترخيص
```

## التقنية
HTML5 · CSS3 (متغيّرات، Grid، Flexbox) · JavaScript خالص (ES5 آمن للمتصفحات القديمة). **لا** jQuery، **لا** Bootstrap، **لا** خطوط أو أيقونات خارجية. الأيقونات SVG مضمّنة، والخطوط من نظام الزائر، فتفتح الصفحة فورًا حتى على شبكة ضعيفة.

## التخصيص في دقيقة
- الألوان: أول ٢٠ سطرًا في `assets/css/style.css` (متغيّرات `:root`).
- النصوص: مباشرة في ملفات HTML.
- الصور: استبدل ما في `assets/img/` بنفس الأسماء.
- الشعار: نص «ن» داخل `.brand__mark` — استبدله بصورة أو حرف آخر.
- نموذج التواصل: راجع «ربط النموذج» في `INSTALL-ar.md`.

## ما لا يفعله القالب
- لا يشمل خادمًا أو قاعدة بيانات: اللوحات واجهات ديمو ببيانات في المتصفح.
- نماذج التواصل تتحقق من البيانات وتعرض رسالة نجاح، ولا ترسل بريدًا حتى تربطها بخدمة (الطريقة في دليل التركيب).
- لا يشمل بوابة دفع؛ زر السداد في بوابة ولي الأمر توضيحي.

## الترخيص
الاستخدام بموجب **VIZORA Commercial License v1.0** (ترخيص VIZORA التجاري، الإصدار ١٫٠) — النص الكامل في [`LICENSE.md`](LICENSE.md). للباقة الكاملة (تعديل واستخدام في أعمال العملاء) تواصل معنا.

## الدعم
لا يتضمن الشراء فترة دعم. لأي سؤال قبل الشراء، أو لأي دعم لاحق يُتفق عليه كتابةً: واتساب +44 7426 112003.

---

### English summary
Six-page Arabic RTL school website (home, about, stages, admissions, news, contact) plus an admin dashboard and a parent portal, written in plain HTML/CSS/JS with no frameworks, no external fonts and no icon libraries. Demo logins are on `/demo/`. Install steps are in `INSTALL-ar.md` (Arabic). Licensed under the VIZORA commercial licence.
