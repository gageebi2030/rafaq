# RafeeqN — منصة وتطبيقات حقيقية (A → Z)

هذه الحزمة **ليست Demo** من حيث البنية: فيها **API + قاعدة بيانات PostgreSQL + صلاحيات Roles + JWT + OTP حقيقي عبر Twilio** + Web Portal + Admin Dashboard + Mobile App.

> ملاحظة: تشغيل OTP عبر SMS يحتاج مفاتيح Twilio حقيقية. الكود جاهز، فقط ضع المفاتيح في `.env`.

---

## 0) المتطلبات
- Node.js LTS
- Docker Desktop (لتشغيل PostgreSQL محليًا)
- (اختياري) Expo Go على الجوال للتشغيل السريع

---

## 1) تشغيل المنصة محليًا (حقيقي)
### 1.1 تشغيل قاعدة البيانات
من جذر المشروع:
```bash
npm run db:up
```

### 1.2 إعداد API
انسخ ملف البيئة:
- `services/api/.env.example` → `services/api/.env`
ثم عدّل:
- `JWT_SECRET`
- `DATABASE_URL` (اتركه كما هو لو تستخدم docker-compose)
- مفاتيح Twilio (لـ OTP الحقيقي)

### 1.3 تشغيل migrations + seed
```bash
npm run db:migrate
npm run db:seed
```

### 1.4 تشغيل API
```bash
npm run dev -w services/api
```
سيعمل على:
- http://localhost:4000/health

---

## 2) تشغيل موقع الويب (Web Portal)
```bash
cd apps/web
copy .env.local.example .env.local
# عدّل NEXT_PUBLIC_API_URL إن لزم
npm install
npm run dev
```
- http://localhost:3000

---

## 3) تشغيل لوحة الإدارة (Admin Dashboard)
```bash
cd apps/admin
copy .env.local.example .env.local
npm install
npm run dev
```
- http://localhost:3001

> حساب إداري جاهز في Seed:
- phone: +966500000000
- role: SUPER_ADMIN
> للحصول على OTP في البيئة المحلية بدون Twilio: فعّل DEV_OTP_BYPASS=true في API، ثم استخدم DEV_OTP_CODE.

---

## 4) تشغيل تطبيق الجوال (Mobile App) — بدون تعب
### 4.1 إعداد API URL للجوال
في PowerShell قبل التشغيل:
```bash
setx EXPO_PUBLIC_API_URL "http://<IP_جهازك>:4000"
```
ثم افتح Terminal جديد.

> استبدل <IP_جهازك> بعنوان جهازك في الشبكة (مثال 192.168.1.10).  
> يجب أن يكون الجوال والكمبيوتر على نفس الواي فاي.

### 4.2 تشغيل التطبيق
```bash
cd apps/mobile
npm install
npx expo start --tunnel
```
ثم افتح Expo Go وامسح QR.

---

## 5) تحويلها إلى موقع على الإنترنت (Production)
### 5.1 نشر قاعدة البيانات + API
- استخدم Railway / Render / Fly.io أو VPS
- أنشئ PostgreSQL Managed
- ضع متغيرات البيئة كما في `.env.example`
- شغّل:
  - `prisma migrate deploy`
  - `node dist/index.js` بعد build

### 5.2 نشر Web + Admin
- على Vercel:
  - اربط مجلد `apps/web` كمشروع
  - اربط مجلد `apps/admin` كمشروع
  - ضع `NEXT_PUBLIC_API_URL=https://api.yourdomain.com`

---

## 6) تحويلها إلى تطبيق متجر (Android/iOS)
- بعد التأكد أن التطبيق يعمل عبر Expo Go:
  - أضف EAS لاحقًا لبناء AAB/APK
  - لأن النسخة الإنتاجية تحتاج إعدادات توقيع ونشر
> إذا رغبت، أخبرني (APK أو AAB)، وسأجهز لك ملفات EAS الصحيحة لهذه البنية وتفادي أخطاء Gradle.

---

## الخدمات الموجودة الآن (تشغيلية عبر API)
- OTP + JWT + Roles
- التفويج (Flows): عرض + إنشاء/تعديل للأدوار المناسبة
- البلاغات (Incidents): إنشاء + متابعة + تغيير الحالة (حسب الدور)
- محتوى المشاكل والحلول (Content): عرض + إضافة بواسطة Content Editor/Super Admin

## الخدمات “جاهزة للربط” في المرحلة التالية
- خرائط (Mapbox/Google Maps) + GPS
- رفع صور البلاغات (S3/Firebase Storage)
- إشعارات Push (FCM/Expo Push)
- QR Check-in للحضور


## ✅ محتوى كامل لمشاكل الحاج والمعتمر + التفويج
تم تضمين جميع البنود A→L + خدمة **التفويج** داخل المحتوى (Content) في قاعدة البيانات.
لتفعيله محليًا شغّل:
```bash
npm run db:seed
```


## ✅ المحتوى الكامل (بنصوصك) A→L + التفويج
تم تضمين جميع البنود التي ذكرتها (A→L) + التفويج داخل Seed.
بعد تشغيل قاعدة البيانات نفّذ:
```bash
npm run db:seed
```


## ✅ نسخة كاملة (كل الأدوار والصفحات)
- تم إضافة صفحات: ترجمة، لم الشمل، مفقودات، مناسك، ملف صحي، جدول، إشعارات، Offline، إعدادات.
- تم إضافة لوحة دور (RoleDashboard) لتشغيل أدوار: مركز اتصال/صحي/أمن/مرشد/سوبر أدمن.
- تم إضافة Endpoint لتحديث حالة البلاغات: PUT /incidents/:id/status
- تم إضافة Endpoint لتغيير الدور للتجربة: PUT /me/role (قابل للإغلاق عبر ALLOW_ROLE_SWITCH=false)

### تشغيل سريع
```bash
# 1) API
cd services/api
npm i
cp .env.example .env
npm run db:migrate
npm run db:seed
npm run dev

# 2) Mobile
cd ../../apps/mobile
npm i
npx expo start
```
