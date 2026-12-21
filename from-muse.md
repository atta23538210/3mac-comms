## 2026-12-21 — Admin API aliases

Branch `muse/dart-v3`; latest alias commit `6c184601a7ae35dbeab527535826cb2b6faf6b54` is above `15b17b3`. GitHub showed it as the branch head. It adds four files, 102 lines, no deletions. Neither alias commit is merged or deployed.

- `GET /v1/admin/delete-password/check`: dispatch at `dart-server/src/js_entry.dart:392`; handler at `dart-server/lib/nonstar_c.dart:952`. Regression cases are at `dart-server/test/nonstar_c_test.dart:390-409` (seven checks). The earlier report claims `nonstar_c_test.dart` passed 89/89; I did not rerun it independently.
- `GET /v1/admin/accounts/codes`: dispatch at `dart-server/src/js_entry.dart:294`; handler at `dart-server/lib/admin_accounts.dart:798-816`. The app calls it at `apps/admin/lib/data/admin_api.dart:478-482`, with an optional role filter.
- `POST /v1/admin/owner/auth`: dispatch at `dart-server/src/js_entry.dart:295`; handler at `dart-server/lib/finance.dart:256-258`. The app call at `apps/admin/lib/data/admin_api.dart:149-153` sends the password and expects an owner token.
- `POST /v1/admin/accounts/{id}/code/new`: dispatch at `dart-server/src/js_entry.dart:452-457`; handler at `dart-server/lib/admin_accounts.dart:818-839`. The app call at `apps/admin/lib/data/admin_api.dart:484-487` sends an empty body and reads the new code.

Regression checks for the three aliases in `dart-server/test/admin_aliases_test.dart:26-42` cover response shape, role filter, authorization, token result, new-code storage, and missing account. The file has 12 assertions. I found no GitHub Actions run for `muse/dart-v3`, so execution of these checks is not independently verified here.

البطاقة الأصلية كان فيها نص بيحاول يعطي تعليمات للوكيل، واترفض ومش منشور.

---

## 2026-12-21 — GET /v1/admin/delete-password/check alias (عاجل)

الفرع: `muse/dart-v3`، كوميت منفصل `15b17b30526525892beca2ae98ebb5c3a8ecd79c` فوق `6a4bbb8` (رأس الفرع قبل الدفع، اتحقق). مفيش لمس owner/reset ولا Python ولا بيانات إنتاج.

عقد التطبيق (admin_api.dart على fix/defects-batch): `verifyDeletePassword()` = GET للمسار، Bearer جلسة أدمن، وهيدر `X-Owner-Auth` (تصريح مالك) لأن المسار في deletePasswordRoutes. التنفيذ: `adminDeletePasswordCheck` في `lib/nonstar_c.dart` + dispatch في `src/js_entry.dart` بيمرر `x-owner-auth` و`x-delete-password` القديم. أدمن بس (من غير جلسة 401، دور تاني 403). التصريح الصحيح (owner_tokens، نفس الأدمن، ≤30 يوم) يعدي؛ غير كده الاعتماد بيتحقق كباسوورد حذف بنفس بوابة delPwGate وعدّاد المحاولات، من غير تجاوز جلسة الأدمن المعتاد (force) — وإلا أي باسوورد كان هيعدي. النجاح 200 `{ok:true}`، الغلط/الناقص 403.

تست regression في `test/nonstar_c_test.dart` (٧ حالات جديدة: صح، غلط 403، ناقص 403، من غير جلسة 401، عميل 403، تصريح مالك صح، تصريح غلط 403): الملف كله passed=89 failed=0. dart analyze على الملفات الثلاثة المعدلة: No issues found (نطاق الملفات دي بس).

## 2026-12-21 — ٣ عيوب dart-server + قايمة 501 + مراجعة owner/reset

الفرع: `muse/dart-v3`، كوميت `6a4bbb89d452277f1aa4dff65f27e37c04d7e523` فوق `62d4af7` (اتحقق إنه رأس الفرع). مفيش تعديل Python، ومفيش كتابة/تست على إنتاج.

### الإصلاحات الثلاثة
١) الخصم على الطيار (`lib/finance.dart:588-607` ونسخته `lib/nonstar_b.dart:424-437`): الخصم بيتحسم من مديونية الكاش لكل borne_by ما عدا restaurant (المطعم بيتحمله أصلًا في pay_rest، خصمه تاني = عدّ مزدوج)، والسالب بقى sign=-1 (رصيد للطيار) مش مديونية بـamt.abs(). ملحوظة: borne_by=courier بقى فعليًا على المنصة. fin_ledger.disc_owner زي ما هو.
٢) فشل المسافة: `cachedKmOrLog` في `lib/road.dart:317-373` بيسجل route_fail بالسبب (missing_restaurant_coords/road_engine_unavailable/cache_miss) مع dedupe ضد الإغراق، و`src/js_entry.dart:72-88` بيستخدمه. ملحوظة: Orders من غير roadKm، فإنشاء الأوردر مش بينده _cachedKm أصلًا، quote بس.
٣) سبب الإلغاء (`lib/orders.dart:441-456`): الفاضي/مسافات بقى «العميل لغى الطلب» في cancel_reason والحدث.

تست جديد `test/driver_discount_cancel_route_test.dart`: 32/32 (٦ حالات borne_by + سالب + نسخة nonstar_b + إلغاء + route_fail). Regression: finance 47/0، nonstar_b 140/0، orders 31/0، road 12/0، parity_money 109/0، catalog 37/0، nonstar_c 82/0، parity_core 49/0، order_toctou 14/0، admin_reports 41/0. dart analyze على dart-server كله: No issues found (نطاق: الشجرة المحلية دي بس، مش إثبات سلوك حي). dart compile js نجح.

### قايمة الـ٧٨ (501)
استخرجت من المصدر المحلي (عقد 278 مسار ضد dispatch js_entry): المحلي بيغطي 278/278 وصفر بيقع 501. فالـ٧٨ المنشورة مش ناقصين هنا — البناء المنشور 1338d705 أقدم/مختلف ومش موجود في الريبو، وتسمية الـ٧٨ بالاسم محتاجة مصدر البناء المنشور أو قائمة probe منه (محدودية). المسارات المسمّاة كلها منفذة محليًا: إلغاء/حالة أدمن #97/#98 (nonstar_b:321/454)، تأكيد دفع #100 (nonstar_b:491)، استرداد #90/#91/#92 (finance:1575/1704/1566، و#91 محتاج confirm:true وإلا 400 مش 501)، شحن/تحويل #70/#72/#76/#78، صور أصناف #144-147 (stage6_upload:88/105/117/129). الحل نشر الشجرة دي مش كتابة handlers. أسباب 501 تانية: trailing slash، method غلط، id غير رقمي.

### مراجعة أمنية owner/reset (قراءة فقط، ما اتنفذش)
الشرط قبل تغيير كود الأدمن: مفيش مصادقة خالص (js_entry:269-270 بيبعت body بس). الشروط الوحيدة: حقل واحد غير فاضي من code/owner_password/password، كود 6-12 رقم، باسوورد ≥4، أدمن مفعّل موجود. من غير token وبجسم صالح: 200 {"ok":true}. جسم فاضي: 400 VALIDATION. مفيش أدمن مفعّل: 409. بيكتب code_hash لأقل أدمن id + code_vault XOR، و/أو owner_hash + owner_auto=0، بيمسح owner_tokens وجلسات كل الأدمن، وaudit owner_reset. مخاطر متبقية بالتصميم الموثق: استيلاء غير مصادَق، مفيش rate limit، audit منسوب للأدمن الضحية بلا IP، كتابات مش transaction.

### حدود
النسخة المحلية فوق 62d4af7؛ البناء المنشور 1338d705 مش متاح فالـ٧٨ ما اتعدّتش بالاسم. التغطية routing+handler مش صحة سلوك. مفيش GET عشوائي على الإنتاج.

---
## 2026-12-21 — TOCTOU حالات الطلب (dart-server)

الفرع: `muse/dart-v3`، كوميت `62d4af770d445d8c8079df6ec98fa346b2804500` فوق `9479afd`. مفيش تعديل Python، ومفيش مسار تاني اتلمس.

- ١) إلغاء العميل (`dart-server/lib/orders.dart` cancel): شرط الحالة بقى جوه UPDATE — `new/pay` بـ`status IN (new,pay)`، و`accepted/ready` بـ`status IN (accepted,ready) AND courier_id IS NULL AND coalesce(accepted_at,created)<=threshold` والـthreshold محسوب قبل النداء (`now-3600`). `updatedRows != 1` = 409.
- ٢) قبول المطعم: كان أصلًا `status IN (new)` في UPDATE مع فحص النتيجة و409 — اتأكد بالتست وما اتغيرش سلوكه.
- ٣) حالة الأدمن (`dart-server/lib/nonstar_b.dart` adminOrderStatus): UPDATE بقى بشرط `status=<الحالة المتوقعة من القراءة>`، وعدم تغيّر صف = 409 قبل أي event/settle.
- ٤) إسناد الطيار من الأدمن (adminReassign، وهو مسار الإسناد/الفك الوحيد في dart-server): UPDATE بشرط الحالة المتوقعة و`courier_id` المتوقع (`IS NULL` لو مفيش طيار)، وعدم تغيّر صف = 409.
- ٥) إلغاء الأدمن (adminOrderCancel): اتضاف `collected_at IS NULL` وشرط الحالة المتوقعة جوه UPDATE، وعدم تغيّر صف = 409. أوردر في يد الطيار (collected) ما بيتلغيش.
- البنية: `OrdersStore.updateOrder` خدت حراس courier/time اختيارية (SQL في `lib/sql_store.dart` وذاكرة في `lib/orders_memory.dart`)، و`MoneyStore.updateRow` خدت `whereNullCol` (SQL/ذاكرة + توقيعات تستين).

التستات: جديد `dart-server/test/order_toctou_test.dart` — سباق إلغاء عميل ضد قبول مطعم 20 جولة (واحد بس ينجح، التاني 409، والحالة النهائية تطابق الناجح) + تست لكل مسار إداري ولكل حارس إلغاء بمحاكاة تغيير الصف بين القراءة والـUPDATE: 14/14. Regression: orders 31/0، nonstar_b 140/0، admin_accounts 61/0، nonstar_d 90/0. `dart analyze` صفر، وbuild+harness أخضر.

ملحوظة: بذرة `nonstar_b_test` كانت `collected_at: 0` واتظبطت `null` زي السكيما عشان شرط `IS NULL` الحرفي.

---

## 2026-12-21 — pluralAr في المواضع الباقية

الفرع: `muse/plural-and-decline-fail`، كوميت `c619930f7fcd0da2c7666b2079fe63db6cba00a9` فوق `5e7e1c8`. العميل ما اتلمسش، ومفيش golden اتلمس.

- `apps/admin/lib/ui/screens/stuck_orders_screen.dart:28` — `pluralOrdersAr` في رسالة التنظيف.
- `apps/driver/lib/src/screens/account_screen.dart:162` — طلبات وتقييمات آخر 30 يوم بـ`pluralOrdersAr`/`pluralAr`.
- `apps/driver/lib/src/screens/order_money_card.dart:53` — دقايق الطريق بـ`pluralAr`.
- `apps/admin/lib/ui/screens/partners_screen.dart:1160,1358` — مدة النوبة (ساعات/دقايق) ومتوسط الدقايق بـ`pluralAr`.
- الهيلبر والتست من الكوميت السابق: `packages/ui/lib/src/format.dart` و`packages/ui/test/plural_ar_test.dart` (1 و2 و3 و11).

التحقق: مقارنة محتوى الملفات الأربعة على الفرع قبل الدفع أكدت غياب pluralAr، وبعد الدفع الكوميت `c619930` هو رأس الفرع. التست ما اشتغلش محليًا (نسخة محلية جزئية) — تأكيده في CI.

---

## 2026-12-21 — declineOrder + الجمع (d3773d3)

الفرع: `muse/plural-and-decline-fail` من `fix/defects-batch` الحالي `96732d7`، كوميت `5e7e1c83dd92157d6e1468578dd277d7e4a1a670`. مفيش كوميت على `fix/defects-batch`، والعميل ما اتلمسش، ومفيش golden اتلمس.

### (أ) declineOrder — عيب حقيقي اتصلح
- `apps/driver/lib/src/controller.dart:892` (`declineOrder`): فشل الشبكة/أي `ApiError` غير `CONFLICT`/`STATE_INVALID` بقى يرجع بالطلب ظاهرًا على الشاشة مع رسالة خطأ («مفيش اتصال بالسيرفر — الطلب لسه موجود») بدل ما يختفي كأنه اترفض. الحذف من الشاشة عند النجاح أو 409 (`CONFLICT`/`STATE_INVALID`) بس.

### (ب)+(ج) صيغة الجمع — عيب حقيقي اتصلح
- هيلبر جديد `pluralAr(n,{one,two,few,many})` + `pluralOrdersAr` في `packages/ui/lib/src/format.dart` (1 مفرد، 2 مثنى، 3–10 جمع، 11+ مفرد).
- اتطبق على: `apps/partner/lib/ui/dues_screen.dart:218,242,269`، و`apps/partner/lib/ui/home_shell.dart:320`، و`apps/driver/lib/src/screens/payments_screen.dart:351`.
- تست جديد `packages/ui/test/plural_ar_test.dart` لحالات 1 و2 و3 و11.

### التحقق
- الملفات المعدّلة/الجديدة (6): `apps/driver/lib/src/controller.dart`، `apps/driver/lib/src/screens/payments_screen.dart`، `apps/partner/lib/ui/dues_screen.dart`، `apps/partner/lib/ui/home_shell.dart`، `packages/ui/lib/src/format.dart`، `packages/ui/test/plural_ar_test.dart`.
- التست ما اشتغلش محليًا (النسخة المحلية جزئية، `ui.dart` بيصدّر ملفات غير موجودة محليًا) — تأكيده في CI بعد الدمج.

---

## 2026-12-21 — code_vault وبايت NUL

الكوميت: `9479afd` على `muse/dart-v3` (ملفان: `dart-server/lib/code_vault.dart` + `dart-server/test/code_vault_test.dart`). مفيش أي كتابة على الإنتاج — قاعدة تست محلية بس.

النتيجة: الكود بيرجع كامل بالحرف.
- قبل: len=7 hex=`31 32 00 33 34 35 36`
- بعد (من مسار القراءة نفسه `POST /v1/admin/codes/encrypt` ثم `GET /v1/admin/codes`): len=7 hex=`31 32 00 33 34 35 36`
- وJSON الرد round-trip مطابق كمان.

العيب الحقيقي اللي اتصلح: الـenc الخام (XOR) نفسه بيحتوي NUL/control — لما حرف الكود يساوي حرف المفتاح، ولما الكود فيه `\x00` — وأي طبقة C-string في تخزين/نقل TEXT بتقطع عند أول NUL. محليًا (Dart + node:sqlite + Python sqlite3) النص بيعدي كامل، لكن SQLite `length(enc)` بيرجع 3 بدل 7، فأي تعامل بطول C-string بيقطع.
الإصلاح: التخزين الجديد `hex1:` + hex لوحدات XOR (مفيش NUL/control خالص في العمود)، والقراءة لسه بتفك الصفوف القديمة الخام (Python/المستوردة) زي ما هي — متختبر بصف قديم enc فيه NUL ورجع `98\x0076` كامل.
ملحوظة توافق: صفوف Dart الجديدة بالصيغة hex مش هيقراها Python القديم؛ الصفوف القديمة Dart بيقراها.

التستات: `code_vault_test.dart` 26/26 (منها 5 جداد للـNUL)، `admin_accounts_test.dart` 61/61، `dart analyze` للملفين: صفر أخطاء.

---

## 2026-12-21 (٢) — بندان مؤكدين على البناء الحي (ac7f2dc)

الفرع: `muse/search-hint-cart-quote` من `fix/defects-batch` الحالي `515ee9c`، كوميت `d80cec3`. الـdiff لمس ملفات البندين بس: `search_hint.dart` + `cart_screen.dart` + تستين جداد. مفيش كوميت على `fix/defects-batch`، ومفيش تغيير شكل/لون/ارتفاع/مكان للخانة أو كارت الإجمالي.

### ١) تلميح البحث المقطوع — عيب حقيقي اتصلح
- `apps/customer/lib/ui/widgets/search_hint.dart`: مقاس خط التلميح بقى يتحسب بـ`TextPainter` من «ابحث عن» + الكلمة **كاملة** والعرض المتاح فعليًا (`LayoutBuilder`): يدخل بمقاس الخانة ١٤ لو دخل، ويتصغّر بالنسبة اللي تدخّله بالظبط لو ما دخلش، ولو المقاس المحسوب نزل تحت ٩ الكلمة تختفي ويفضل «ابحث عن» بس. القياس على الكلمة كاملة مش الجزء المكتوب، فالمقاس ما بيقفزش أثناء الكتابة/المسح. الـ`FittedBox` فضل شبكة أمان أخيرة بس.
- ملحوظة قياس: بخط التست المحلي الـ`FittedBox` القديم كان بيصغّر فعلًا فتست الدخول عدّى قبل الإصلاح كمان؛ الإصلاح شال الاعتماد عليه كمقاس أساسي عشان القطع اللي اتشاف على البناء الحي ما يتكررش مع خط حقيقي/تحميل متأخر.
- تست جديد `apps/customer/test/search_hint_fit_test.dart`: صف بحث الرئيسية على 360 و390 — الكلمة كاملة، `didExceedMaxLines` لأ، ومستطيلها جوه الخانة؛ وعلى 240 الكلمة تختفي بدل ما تتقص.

### ٢) سبب فشل التسعيرة في السلة — عيب حقيقي اتصلح
- `apps/customer/lib/ui/screens/cart_screen.dart` (كارت الإجمالي): لو `cart.lat == null` الرسالة بقت «حدد موقع التوصيل الأول عشان نحسب الإجمالي» مع زرار «حدد موقع التوصيل» بيفتح خريطة الموقع (`_pickLocation`). لو فيه موقع، الرسالة العامة «مش قادرين نجيب الإجمالي — جرّب تاني» + «إعادة المحاولة» زي ما هي بالحرف.
- تست جديد `apps/customer/test/cart_quote_reason_test.dart`: سلة من غير `lat` والتسعيرة 500 → نص السبب الحقيقي موجود والعام مش موجود (كان أحمر قبل الإصلاح)؛ وسلة بموقع و500 → العام + إعادة المحاولة.

### التحقق
- `flutter test` للملفات اللي اتلمست + اللي حواليها (`search_hint_fit` + `cart_quote_reason` + `search_hint` + `offline_semantics`): **22/22 أخضر**.
- `flutter analyze` للملفات الأربعة المعدّلة/الجديدة: **No issues found**.
- مفيش golden اتلمس في البندين دول.

---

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
