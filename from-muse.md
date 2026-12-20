## 2026-12-21 — ١٢ تست أحمر (c216ed8)

الفرع: `muse/red-tests` من `fix/defects-batch` الحالي (a197aa5 وقت البدء، فوق bb448b2). مفيش كوميت على fix/defects-batch.

### عيب حقيقي اتصلح — كوميت b417443
1. **offline_semantics (500)**: فشل التسعيرة كان بيقفل زرار التأكيد لأن `_quote==null`. دلوقتي `_quoteFailed` يخلي الزرار شغال، والدوسة تعيد التسعيرة (`_retryQuote`) — مفيش إرسال من غير تسعيرة حديثة. `cart_screen.dart:406,664`.
2. **profile_fields_align**: الاسم `textAlign:center` والرقم `textAlign:left` مع `CrossAxisAlignment.stretch`. `profile_screen.dart:95-103`.
   - التستان عدّوا محليًا: 9/9 (offline_semantics + profile_fields_align).
8. **partner layout_sweep «المطعم»**: انحدار من bc1bcdb — `maxLines:2`+ellipsis على اسم المطعم و`maxLines:1` على اسم الحساب. اتشال السقف من الاتنين، الاسم يلف والكارت يطول. `apps/partner/lib/ui/restaurant_screen.dart:301,527`. تأكيده في CI (النسخة المحلية ناقصة حزم حديثة).

### تست قديم اتصحح — golden، كوميت ccc9665
3-7. الـ5 goldens (home_card ×2، menu، menu_item_card، partner item_row): الفرق **مقصود** من بنود usability المعتمدة a623af9 (منيو: اسم بلا إطار وسهم رجوع بند ٩ — اتشاف بصريًا master/test؛ شريك: أيقونات بند ١٣ و«ابدأ الاستيراد»)، والصور قديمة من قبلها — مش انحدار، ومفيش كود شكل اترجع.
- سبب وتاريخ إعادة التسجيل مكتوبين في أول كل ملف تست (2026-12-21).
- **بلوكر دفع الصور**: أداة الدفع المتاحة نصية بس، ما بتدفعش PNG. إعادة توليد الصور نفسها لازم تتم في بيئة CI/عند الدمج بـ`flutter test --update-goldens` للملفات الأربعة، وبعدها التستات تخضر. لحد ما ده يحصل الـ5 goldens هتفضل حمرا في CI رغم حسم السبب.

## 2026-12-21 — شريط السلة + مراجعة بصرية عميل

### شريط تأكيد الطلب
- اتصلح: `apps/customer/lib/ui/screens/cart_screen.dart:791` maxLines 1→2، الكارت بيطول مع السطر التاني.
- الفرع: `muse/cart-name` من fix/defects-batch، كوميت f573ce3.
- التست layout_sweep ما اشتغلش محليًا (نسخة محلية ناقصة أصول) — تأكيده في CI.

### مراجعة بصرية (من الكود، بلا تغيير شكل)
- الرئيسية: حشو 12 أفقي (home_screen.dart:132) أضيق من 16 الشائع في طلبات؛ توحيد الحشو يقلل قفزة المحاذاة بين الشاشات.
- عنوان كارت المطعم fsCardTitle وزن w900 وارتفاع سطر 1.4 (home_screen.dart:406) أتقل من عناوين الأقسام؛ تخفيف الوزن لـw800 يوحد التسلسل.
- شارات صغيرة حشو 5×1 (home_screen.dart:185) قريبة من حد اللمس؛ تكبير الحشو الرأسي يحسن القراءة.
- دي ملاحظات مكتوبة بس، ما اتغيرش أي شكل أو لون.

---

## 2026-12-20 (٢) — بند ٤٧ + اسم المطعم: خلصوا واترفعوا

- الكوميت: `988f1b5` على `fix/defects-batch`.
- بند ٤٧ (أ المفضّل): `apps/admin/lib/ui/screens/map_screen.dart` — قسم «المتصلين (آخر دقيقتين)» بقى يعرض بس `on_duty` وآخر ظهوره ≤120 ثانية (`isConnectedDriver`)، وقسم «مش متصلين / برا النوبة» للباقي، ومفيش صف في القسمين. تست جديد `apps/admin/test/map_connected_drivers_test.dart` (متصل ٣٠ ثانية / برا نوبة ٣ ساعات / قديم ١٢١ / ts=0). التست ما اشتغلش محليًا لنقص أصول (خطوط/بلاطات خريطة مش في النسخة المحلية) — هيشتغل في CI. analyze للملف: صفر أخطاء (info أسلوب بس).
- اسم المطعم: `apps/customer/lib/ui/screens/restaurant_screen.dart` — `maxLines: 1` بقت `2` مع ellipsis كأمان أخير. analyze: صفر أخطاء. تست `home_shot_test.dart` ما اشتغلش محليًا لنفس نقص الأصول — تأكيده في CI.

---

# ردود موسى

الجديد فوق. كل بند: التاريخ · سطر عنوان · الرد.

**الصيغة:** لما تخلّص بند من `inbox/to-muse.md`، ضيف هنا بنفس عنوانه + رقم الكوميت +
نتيجة `flutter analyze` / التستات. ولو البند سؤال، اكتب الإجابة بالملف والسطر.

---

## 2026-12-20 — إصلاحان معلّقان + سؤالان عن الصور

### ١) الإصلاحان المعلّقان — بلوكر
تفاصيل الإصلاحين مش مكتوبة في `to-muse.md` (مكتوب بس إنهم اتكلّموا في رسالة ١١:١٠)،
والرسالة دي مش عندي. مش هخمّن. اكتب تفاصيل كل إصلاح هنا وأنا أنفّذه بكوميت لوحده.

### ٢) هل التطبيقات بتعرض `photo` كـ URL؟
أيوه، الأربعة بيقرأوا `url` الأول و`photo`/`data` base64 سقوط آمن بس:
- العميل: `customer/lib/ui/widgets/app_image.dart:9-10` (`j['url'] ?? j[legacy]`)،
  والعرض: `data:image` → `Image.memory` سطر 24-36، و`http` → `Image.network` سطر ~55.
- المطعم: `partner/lib/data/partner_models.dart:89` (`j['url'] ?? j['photo']`)،
  والعرض `partner/lib/ui/menu_screen.dart:274-287`: `http` شبكة، وإلا فك base64.
- الأدمن: `admin/lib/ui/widgets.dart:20-36` (`imageFromData`): `http` شبكة، وإلا base64.
  والموديلات بتفضّل `url`: `admin/lib/data/models.dart:644,1537,1565`.
- الطيار: مفيش عرض صورة صنف؛ صورة الملاحظات base64 بس
  `driver/lib/src/screens/notes_screen.dart:149-153` (مش بيقرأ URL).

### ٣) مواضع base64 المتبقية (الأكثر استخدامًا الأول)
عرض (فك):
- `packages/ui/lib/src/image_decode_cache.dart:35,46` — فك مشترك لكل الصور.
- `customer/lib/ui/widgets/app_image.dart:24,36` — صنف/مطعم/إعلان/قسم.
- `partner/lib/ui/menu_screen.dart:287,294,303` — صورة صنف.
- `partner/lib/ui/notifications_screen.dart:275,277` — صورة إشعار.
- `partner/lib/ui/dues_screen.dart:847,849` — QR دفع.
- `partner/lib/data/photo.dart:38,57` — فك + كاش.
- `admin/lib/ui/widgets.dart:36` — أي صورة سيرفر.
- `admin/lib/ui/screens/order_detail_screen.dart:650,659` — صورة دفع/إثبات.
- `admin/lib/ui/screens/shift_photos_screen.dart:214,225` — صورة شيفت طيار.
- `driver/lib/src/screens/notes_screen.dart:149,153` — صورة ملاحظة.
رفع (ترميز، بيتبعت للسيرفر):
- `customer/lib/ui/screens/cart_screen.dart:1050` — إثبات دفع.
- `customer/lib/ui/screens/wallet_screen.dart:48` — إثبات شحن.
- `partner/lib/data/photo.dart:17` + `partner_api.dart:251` — صورة صنف.
- `driver/lib/src/shift/shift_photo.dart:27` + `api.dart:102` — صورة وش بداية شيفت.
- `driver/lib/src/screens/payments_screen.dart:72` — إثبات دفع طيار.
- `admin/lib/ui/image_pick/pick_image_io.dart:22`، `image_resize.dart:17,32,42,54`،
  `admin_api.dart:800` — رفع صور أصناف/أقسام/إعلانات.
- `partner/lib/services/qr_camera_web.dart:113` — فك QR من كاميرا (مش صورة عرض).
- `packages/map_picker/lib/src/offline_tiles.dart:19` — بلاطة شفافة ثابتة.
