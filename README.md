# عايز تحميله | 3AEZ TA7MELA

منصة ويب عربية (RTL) تربط **أصحاب الشحنات** بـ **سائقي النقل العائدين من رحلاتهم بدون حمولة**: يوفّر العميل في تكلفة الشحن، ويربح السائق من رحلة كانت ستعود فاضية.

- **الواجهة:** HTML + CSS + JavaScript خالص (بدون إطار عمل)، خط Cairo، ألوان كحلي/أبيض/برتقالي، متجاوبة بالكامل.
- **الخادم:** Node.js + Express.js.
- **قاعدة البيانات:** PostgreSQL / Supabase للإنتاج، و SQLite المدمج في Node للتطوير المحلي (نفس الكود ونفس الـ schema).

## الميزات

| # | الميزة | أين تجدها |
|---|---|---|
| 1 | موقع رئيسي احترافي RTL | `/` |
| 2 | تسجيل الدخول وإنشاء الحساب (عميل / سائق) | `/login` `/register` |
| 3 | حساب العميل: شحناتي، حجوزاتي، إشعارات، حسابي | `/customer` |
| 4 | حساب السائق: رحلاتي، طلبات الحجز، شحنات مناسبة، أرباح، اشتراك، تقييمات | `/driver` |
| 5 | لوحة Admin: إحصائيات، مستخدمون، رحلات، شحنات، حجوزات، اشتراكات، باقات، عمولات، تقييمات، رسائل، بث إشعارات | `/admin` |
| 6 | إضافة رحلة بخط سير (انطلاق + محطات + وصول) وحساب المسافة التقريبية | لوحة السائق ← رحلاتي |
| 7 | طلبات نقل البضائع (مدن، وزن، نوع، تاريخ مرن، ميزانية، مركبة) | لوحة العميل ← شحناتي |
| 8 | **المطابقة**: تحميل وتسليم على نفس خط السير وبالترتيب الصحيح + سعة + مركبة + تاريخ، مع درجة من 100 وأسباب | `GET /api/shipments/:id/matches` و `/api/trips/:id/matches` |
| 8.1 | **المحافظات والمراكز**: اختيار المحافظة ثم المركز/المدينة (مثال: أسوان ← كوم أمبو) عند طلب الشحنة وإضافة الرحلة والبحث؛ المطابقة على مستوى المحافظة والمركز يرفع الترتيب | `GET /api/meta/cities` وحقول `origin_area` / `dest_area` |
| 9 | حجز الرحلات، قبول/رفض/إلغاء/بدء نقل/تسليم، ومنع تجاوز السعة | لوحتا العميل والسائق |
| 10 | تقييم السائق (بعد التسليم فقط، مرة لكل حجز) + ملف عام للسائق | `/driver-profile?id=…` |
| 11 | إشعارات داخلية (جرس + صفحة إشعارات) تُنشأ تلقائيًا لكل حدث | كل اللوحات |
| 12 | عمولات واشتراكات: باقات بنسب عمولة وحدود رحلات، عمولة افتراضية قابلة للتعديل، موافقة المدير على الاشتراكات | `/driver#subscription` و `/admin` |
| 13 | تواصل معنا، سياسة الخصوصية، شروط الاستخدام | `/contact` `/privacy` `/terms` |

| 14 | **التوصيل السريع داخل المدينة** (على طريقة أوبر): اختيار موتوسيكل / سيارة / ربع نقل / فان، سعر فوري، مطابقة مع أقرب مندوب متصل، تتبع حيّ على خريطة، تقييم | `/delivery` |
| 15 | **مندوب توصيل**: تسجيل بدور سائق + مركبة موتوسيكل/سيارة، وضع متصل/غير متصل، قبول الطلبات (أول من يقبل يفوز)، استلام وتسليم، مشاركة GPS اختيارية | `/delivery` |
| 16 | **المساعد الذكي** في كل صفحات الموقع، يجيب في حدود الموقع فقط ويرفض الأسئلة الخارجة عنه | زر عائم أسفل الصفحة |

### التوصيل السريع

- الحالات: `searching → accepted → picked_up → delivered` (+ `cancelled` / `expired` بعد 15 دقيقة بلا مندوب).
- التسعير: `max(الحد الأدنى, أساس + سعر_الكم × المسافة) × معامل الازدحام` (حتى +50٪). المسافة = خط مستقيم × 1.3 وبحد أقصى 80 كم، وما فوقها يُوجَّه لخدمة الشحن.
- المطابقة: المندوبون المتصلون (نبض خلال 10 دقائق) بنفس المركبة وفي نطاق 15 كم. الدفع نقدًا، والعمولة تُحتسب وقت القبول بنفس نظام العمولات.
- الهواتف تظهر للطرفين بعد القبول فقط.
- **الخريطة** رسم SVG تخطيطي بلا بلاط خرائط (لا اعتماد على خدمة خارجية). موقع المندوب يُقدَّر من الزمن، ويُستبدل بإحداثيات GPS الحقيقية إن شاركها المندوب من المتصفح (لم تُجرَّب على جهاز حقيقي).
- **وضع العرض:** `npm run demo` يشغّل مناديب تجريبيين يقبلون الطلب تلقائيًا بعد 4 ثوانٍ ويتقدمون بسرعة مضاعفة (حساب المندوب `courier1@demo.3aezta7mela.com` / `Demo@12345`). للتحكم: `DELIVERY_AUTOPILOT` و `DELIVERY_TIME_SCALE`. **لا تفعّله في الإنتاج.**
- متغيرات البيئة: `DELIVERY_MAX_KM` `DELIVERY_ONLINE_WINDOW_MIN` `DELIVERY_SEARCH_TIMEOUT_MIN` `DELIVERY_RADIUS_KM`.

### المساعد الذكي

- `POST /api/assistant/chat` (وحد لمعدل الطلبات `ASSISTANT_RATE_LIMIT_MAX`). المحادثة تُحفظ في `sessionStorage` وتنتقل مع المستخدم بين الصفحات.
- **الوضع الافتراضي (مدمج، بدون مفاتيح):** وكيل قائم على القواعد بالعربية يفهم النية ويستخدم أدوات حقيقية: تقدير سعر التوصيل بين منطقتين، عرض الباقات من قاعدة البيانات، ملخص نشاط المستخدم المسجّل، ويرفض الأسئلة الخارجة عن الموقع.
- **الوضع المتقدم (اختياري):** عيّن `ANTHROPIC_API_KEY` (و`ANTHROPIC_MODEL` / `ANTHROPIC_BASE_URL` عند الحاجة) فيستخدم نموذج Claude عبر Messages API مع نفس الأدوات وتعليمات تقيّد النطاق، ويرجع تلقائيًا للوضع المدمج عند أي خطأ. **هذا المسار اختُبر على خادم وهمي فقط وليس على الـ API الحقيقي.**

### قرارات تصميم مهمة

- **الخصوصية:** رقم الهاتف لا يظهر للطرف الآخر إلا بعد **قبول** السائق للحجز.
- **العمولة:** تُحسب نسبتها وقت الحجز/القبول وتُخزَّن مع الحجز (تغيير النسبة لاحقًا لا يؤثر بأثر رجعي). تُحتسب كإيراد عند اكتمال التسليم.
- **الاشتراكات:** لا يوجد ربط ببوابة دفع. السائق يطلب الباقة ويدخل رقم عملية الدفع، **والمدير يؤكد الاستلام ويفعّل** (30 يومًا). عند انتهاء المدة يعود السائق تلقائيًا للباقة المجانية.
- **الدفع بين العميل والسائق:** مباشرة عند التسليم، المنصة لا تستلم أموال الشحن.

## التشغيل محليًا

المتطلبات: **Node.js 22.13 أو أحدث**.

```bash
npm install                 # يثبّت express و pg
cp .env.example .env        # ثم عدّل القيم (JWT_SECRET على الأقل)
npm start                   # http://localhost:3000
```

بدون ضبط `DATABASE_URL` يعمل المشروع على SQLite تلقائيًا (ملف `backend/database/3aezta7mela.sqlite`). عند أول تشغيل يتم:

1. إنشاء الجداول (`backend/database/schema.sql`) — آمن للتكرار.
2. إنشاء الباقات (مجانية / احترافية 199 ج.م بعمولة 8٪ / أعمال 499 ج.م بعمولة 4٪) والعمولة الافتراضية.
3. إنشاء حساب المدير من `ADMIN_EMAIL` و `ADMIN_PASSWORD`. **في التطوير فقط** إن لم تضبطهما يُنشأ `admin@3aezta7mela.local` / `Admin@12345` ويُطبع تحذير.

### بيانات تجريبية

```bash
SEED_DEMO=true npm start
```

تُنشئ حسابات جاهزة (كلمة المرور للجميع `Demo@12345`): `customer1@demo.3aezta7mela.com`، `driver1@demo.3aezta7mela.com`، `driver2@demo.3aezta7mela.com` مع رحلات وشحنة تطابق إحداها. **لا تفعّلها في الإنتاج.**

## قاعدة البيانات: Supabase / PostgreSQL

1. أنشئ مشروعًا على [Supabase](https://supabase.com) (أو أي PostgreSQL 13+).
2. من *Project Settings → Database* انسخ **Connection string (URI)** وضعه في `DATABASE_URL`، وفعّل `PG_SSL=true`.
3. شغّل التطبيق؛ سيُنشئ الجداول تلقائيًا. أو نفّذ يدويًا: `npm run migrate` أو الصق محتوى `backend/database/schema.sql` في *SQL Editor*.

> التطبيق يتصل بقاعدة البيانات من الخادم فقط (لا يستخدم Supabase Auth ولا مفاتيح الواجهة)، والمصادقة ببريد/كلمة مرور مشفّرة (scrypt) وJWT موقّع. إن كنت تستخدم Supabase فيُفضّل تفعيل RLS على الجداول دون سياسات حتى لا يصل إليها أحد عبر واجهة Supabase العامة؛ الخادم يتصل بدور `postgres` ولا يتأثر بذلك.

## النشر

يلزم `NODE_ENV=production` و `JWT_SECRET` (32+ حرفًا) و `DATABASE_URL`، ويُنصح بـ `TRUST_PROXY=true` خلف أي وكيل عكسي و `ADMIN_EMAIL`/`ADMIN_PASSWORD` لإنشاء المدير.

- **Render:** ملف `render.yaml` جاهز (Blueprint) — أضف `DATABASE_URL` و `ADMIN_*` من لوحة Render.
- **Railway / Heroku:** يكفي `Procfile` (`web: node backend/server.js`) وضبط المتغيرات.
- **Docker / VPS:** `docker build -t 3aez-ta7mela .` ثم `docker run -p 3000:3000 --env-file .env 3aez-ta7mela`. ضع Nginx/Caddy أمامه لـ HTTPS.
- فحص الصحة: `GET /api/health`.

ملاحظات إنتاجية: تُقدَّم الواجهة من نفس الخادم (لا حاجة لـ CORS). محدد المعدل للدخول/التسجيل/التواصل يعمل في ذاكرة العملية (مناسب لنسخة واحدة؛ لعدة نسخ استخدم محددًا مشتركًا). خط Cairo يُحمَّل من Google Fonts (يتطلب إنترنت عند المستخدم؛ يمكنك استضافته محليًا وتعديل وسم `<link>` وسياسة CSP في `backend/middleware/security.js`).

## هيكل المشروع

```
3aez-ta7mela/
├── backend/
│   ├── server.js            نقطة التشغيل (migrate → seed → listen)
│   ├── app.js               تجميع Express: الأمان، الـ API، الملفات الثابتة
│   ├── config/              env.js (الإعدادات) و db.js (PostgreSQL/SQLite موحّدة)
│   ├── database/            schema.sql, migrate.js, seed.js
│   ├── routes/              تعريف المسارات لكل مورد
│   ├── controllers/         منطق كل مورد (auth, trips, shipments, bookings, admin, …)
│   ├── services/            matching.js (المطابقة), commission.js, notify.js, queries.js
│   ├── middleware/          auth/الأدوار, error, rateLimit, security (CSP وترويسات)
│   ├── utils/               validate, security (scrypt + JWT), errors, helpers
│   ├── data/                المحافظات (27) ومراكزها وإحداثيات عواصمها، أنواع المركبات والبضائع
│   ├── lib/mini-express.js  محرك احتياطي يعمل فقط إن لم تُثبَّت حزمة express
│   └── tests/               api.test.js (اختبارات تكامل (بما فيها التوصيل والمساعد)) و e2e-smoke.js (متصفح)
└── frontend/
    ├── pages/               صفحات HTML (index, login, register, search, customer, driver, admin, …)
    ├── css/                 base.css, layout.css, dashboard.css
    ├── js/                  api.js (العميل), ui.js (أدوات), pages/*.js (منطق كل صفحة)
    ├── components/          navbar, footer, cards, forms, notifications, dashboard-shell
    └── assets/              logo.svg
```

## واجهة الـ API (مختصر)

كل المسارات تحت `/api`، والمصادقة بترويسة `Authorization: Bearer <token>`.

| المورد | أهم المسارات |
|---|---|
| auth | `POST /auth/register` `POST /auth/login` `GET/PUT /auth/me` `PUT /auth/password` |
| trips | `GET /trips` (بحث عام) `POST /trips` `GET /trips/mine` `PUT /trips/:id` `POST /trips/:id/{cancel,complete,offer}` `GET /trips/:id/matches` |
| shipments | `POST /shipments` `GET /shipments/mine` `PUT /shipments/:id` `POST /shipments/:id/cancel` `GET /shipments/:id/matches` |
| bookings | `POST /bookings` `GET /bookings/mine` `POST /bookings/:id/{accept,reject,start,complete,cancel}` |
| reviews | `POST /reviews` `GET /reviews/driver/:id` · `GET /drivers/:id` |
| notifications | `GET /notifications` `GET /notifications/unread-count` `POST /notifications/read-all` `POST /notifications/:id/read` |
| subscriptions | `GET /subscriptions/mine` `POST /subscriptions` · `GET /meta/plans` |
| delivery | `GET /delivery/config` `POST /delivery/quote` `POST /delivery/orders` `GET /delivery/orders/mine` `POST /delivery/orders/:id/{cancel,rate}` · مندوب: `/delivery/courier/{me,activate,status,location}` `/delivery/available` `/delivery/orders/:id/{accept,pickup,deliver}` |
| assistant | `GET /assistant/mode` `POST /assistant/chat` |
| admin | `/admin/{stats,users,trips,shipments,bookings,reviews,plans,settings,subscriptions,messages,broadcast}` |

## الاختبارات

```bash
npm test            # 21 اختبار تكامل على الخادم الحقيقي وقاعدة بيانات مؤقتة
npm run test:e2e    # اختبار متصفح كامل (يتطلب: npm i -D playwright && npx playwright install chromium)
```

`npm test` يغطي: التسجيل والتحقق، الأدوار والصلاحيات، رحلات بخط سير، البحث، الشحنات، المطابقة بالاتجاه والسعة والتاريخ، الحجز والقبول والرفض والإلغاء، منع تجاوز السعة، بدء النقل والتسليم، التقييم وتحديث المتوسط، الإشعارات، الاشتراكات والعمولات وحدود الباقات، كل عمليات المدير، الأمان (JWT معدّل، JSON فاسد، حجم كبير، حقن) وتقديم الصفحات.

لتشغيل الاختبارات على PostgreSQL: `TEST_PG=1 DATABASE_URL=postgresql://… npm test` (استخدم قاعدة فارغة مخصصة للاختبار).

## الأمان

كلمات المرور بـ scrypt، JWT (HS256) بمدة قابلة للضبط، التحقق من حالة الحساب في كل طلب (الإيقاف فوري)، صلاحيات حسب الدور على كل مسار، استعلامات مُعاملة (parameterized) بالكامل، تهريب HTML في كل عرض بالواجهة، سياسة CSP صارمة (`script-src 'self'` — لا سكربتات inline)، ترويسات أمان، وحد لمعدل الطلبات على الدخول والتسجيل والتواصل.

## تنبيهات قبل الإطلاق

- نصوص **سياسة الخصوصية وشروط الاستخدام** نموذجية؛ راجعها مع مختص قانوني قبل الإطلاق.
- لا يوجد ربط ببوابة دفع إلكتروني (انظر قسم الاشتراكات). يمكن إضافة بوابة لاحقًا في `controllers/subscriptions.js` و `controllers/admin.js` (دالة `approveSubscription`).
- غيّر كلمة مرور المدير الافتراضية فورًا وعطّل `SEED_DEMO` في الإنتاج.
