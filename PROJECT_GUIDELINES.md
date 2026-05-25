# 🏗️ دليل مشروع سدرة - متجر العطور الإلكتروني
# Sedra Perfume Store - Project Guidelines & Critical Rules

> **آخر تحديث:** 2026-05-25
> **الغرض:** مرجع دائم لجميع التعليمات والإجراءات الدقيقة لضمان نجاح المشروع

---

## 📐 هيكل المشروع (Architecture)

```
┌─────────────────────────────────────────────────────┐
│                    العميل (المتصفح)                    │
│              Custom Frontend (HTML/CSS/JS)            │
└──────────────────────┬──────────────────────────────┘
                       │ REST API Calls
                       │ (GET, POST, PUT, DELETE)
                       ▼
┌─────────────────────────────────────────────────────┐
│              WooCommerce REST API                    │
│         https://your-domain.com/wp-json/wc/v3/      │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│     WordPress + WooCommerce (Backend / Dashboard)    │
│         إدارة المنتجات - الطلبات - المخزون           │
└─────────────────────────────────────────────────────┘
```

### النهج المتبع: Headless WooCommerce
- **Backend:** WordPress + WooCommerce (لوحة تحكم العميل فقط)
- **Frontend:** واجهة مخصصة بالكامل (نبنيها نحن)
- **الربط:** عبر WooCommerce REST API v3

---

## 🚨 القواعد الذهبية - لا تُكسر أبداً

### القاعدة 1: لا تلمس ملفات WooCommerce الأساسية
```
⛔ ممنوع تعديل أي ملف داخل:
   - wp-content/plugins/woocommerce/
   - wp-includes/
   - wp-admin/
   
✅ المسموح:
   - إنشاء Child Theme في wp-content/themes/
   - إنشاء Custom Plugin في wp-content/plugins/sedra-custom/
   - استخدام functions.php في Child Theme
   - الكتابة عبر Hooks (Actions & Filters)
```

### القاعدة 2: فصل الواجهة عن الخلفية بالكامل
```
⛔ ممنوع:
   - تعديل قوالب PHP الخاصة بـ WooCommerce للعرض
   - الاعتماد على ثيم WooCommerce للواجهة الأمامية
   
✅ المسموح:
   - جلب البيانات فقط عبر REST API
   - عرض البيانات في واجهتنا المخصصة
   - إرسال الطلبات (Orders) عبر API
```

### القاعدة 3: حماية مفاتيح الـ API
```
⛔ ممنوع:
   - وضع Consumer Secret في كود الـ Frontend المكشوف
   - تخزين مفاتيح API في ملفات JavaScript العامة
   
✅ المسموح:
   - استخدام Proxy Server / Serverless Functions كوسيط
   - تخزين المفاتيح في متغيرات البيئة (.env)
   - استخدام مفاتيح القراءة فقط (Read-Only) للعمليات العامة
```

### القاعدة 4: عدم تخزين بيانات الدفع
```
⛔ ممنوع:
   - تمرير بيانات بطاقات الائتمان عبر سيرفرنا
   - تخزين أي معلومات دفع حساسة
   
✅ المسموح:
   - استخدام بوابات دفع خارجية (Stripe, PayPal, Tap, Moyasar)
   - إعادة التوجيه لصفحة الدفع الآمنة
   - استخدام Tokenization
```

---

## 🔌 إعداد WooCommerce REST API

### الخطوات المطلوبة من جهة WordPress:

#### 1. تفعيل الروابط الدائمة (Permalinks)
```
WordPress Dashboard → Settings → Permalinks → Post name
✅ يجب أن يكون الإعداد على "Post name" وليس "Plain"
⚠️ بدون هذا الإعداد، الـ API لن تعمل!
```

#### 2. إنشاء مفاتيح API
```
WooCommerce → Settings → Advanced → REST API → Add Key
- Description: Sedra Frontend
- User: حساب المدير
- Permissions: Read/Write
- ⚠️ احفظ Consumer Key و Consumer Secret فوراً (يظهران مرة واحدة فقط)
```

#### 3. تفعيل CORS (مهم جداً)
```php
// يُضاف في Child Theme → functions.php
// أو في إضافة مخصصة sedra-custom/sedra-custom.php

add_action('init', 'sedra_handle_cors');
function sedra_handle_cors() {
    // استبدل بدومين الواجهة الأمامية الفعلي
    $allowed_origins = array(
        'https://sedra-store.com',
        'http://localhost:3000', // للتطوير المحلي
    );
    
    $origin = isset($_SERVER['HTTP_ORIGIN']) ? $_SERVER['HTTP_ORIGIN'] : '';
    
    if (in_array($origin, $allowed_origins)) {
        header("Access-Control-Allow-Origin: $origin");
        header("Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS");
        header("Access-Control-Allow-Headers: Content-Type, Authorization");
        header("Access-Control-Allow-Credentials: true");
    }
    
    if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') {
        status_header(200);
        exit();
    }
}
```

#### 4. تثبيت إضافات مساعدة (اختيارية لكن مفيدة)
```
- JWT Authentication for WP REST API (لتسجيل دخول العملاء)
- WP REST Cache (لتسريع استجابات الـ API)
- Application Passwords (بديل لـ JWT - متوفر افتراضياً من WP 5.6+)
```

---

## 🔗 نقاط الـ API الأساسية (Endpoints)

### المنتجات (Products - العطور)
```
GET    /wp-json/wc/v3/products              → جلب كل العطور
GET    /wp-json/wc/v3/products/{id}         → جلب عطر واحد
GET    /wp-json/wc/v3/products/categories   → جلب التصنيفات
GET    /wp-json/wc/v3/products?category={id} → عطور تصنيف معين
GET    /wp-json/wc/v3/products?search=oud   → البحث في العطور
GET    /wp-json/wc/v3/products?per_page=12&page=1 → تقسيم الصفحات
```

### الطلبات (Orders)
```
POST   /wp-json/wc/v3/orders               → إنشاء طلب جديد
GET    /wp-json/wc/v3/orders/{id}          → حالة طلب معين
PUT    /wp-json/wc/v3/orders/{id}          → تحديث طلب
```

### العملاء (Customers)
```
POST   /wp-json/wc/v3/customers            → تسجيل عميل جديد
GET    /wp-json/wc/v3/customers/{id}       → بيانات عميل
PUT    /wp-json/wc/v3/customers/{id}       → تحديث بيانات عميل
```

### القسائم (Coupons)
```
GET    /wp-json/wc/v3/coupons              → جلب القسائم
POST   /wp-json/wc/v3/coupons             → إنشاء قسيمة
```

### المصادقة (Authentication)
```
# كل طلب API يحتاج مصادقة:

# الطريقة 1: عبر Query Parameters (HTTPS فقط!)
?consumer_key=ck_xxx&consumer_secret=cs_xxx

# الطريقة 2: عبر HTTP Basic Auth (الأفضل)
Authorization: Basic base64(consumer_key:consumer_secret)

# الطريقة 3: JWT Token (للعملاء المسجلين)
Authorization: Bearer <jwt_token>
```

---

## 🛒 إدارة سلة المشتريات (Cart Management)

### ⚠️ تحدٍ مهم: WooCommerce REST API لا يدعم Cart أصلياً!

#### الحل المتبع:
```
الخيار 1 (الموصى به): إدارة السلة في الـ Frontend
- تخزين السلة في localStorage أو sessionStorage
- إرسال الطلب كاملاً دفعة واحدة عند Checkout
- الأسرع والأسهل

الخيار 2: استخدام CoCart Plugin
- إضافة مجانية توفر Cart API كامل
- رابط: https://cocart.xyz
- توفر endpoints لـ: إضافة/حذف/تعديل عناصر السلة

الخيار 3: WooCommerce Store API (الجديد)
- /wp-json/wc/store/v1/cart
- /wp-json/wc/store/v1/cart/add-item
- /wp-json/wc/store/v1/cart/remove-item
- /wp-json/wc/store/v1/checkout
- ⚠️ لا يزال في مرحلة تجريبية ولكنه يتحسن
```

---

## 🎨 هيكل ملفات الـ Frontend

```
sedra/
├── PROJECT_GUIDELINES.md          ← هذا الملف (المرجع الدائم)
├── index.html                     ← الصفحة الرئيسية
├── products.html                  ← صفحة جميع العطور
├── product-detail.html            ← صفحة تفاصيل العطر
├── cart.html                      ← سلة المشتريات
├── checkout.html                  ← إتمام الطلب
├── account.html                   ← حساب العميل
├── contact.html                   ← تواصل معنا
├── about.html                     ← عن سدرة
│
├── css/
│   ├── main.css                   ← الأنماط الرئيسية ومتغيرات التصميم
│   ├── components.css             ← أنماط المكونات المشتركة
│   ├── animations.css             ← الحركات والتأثيرات
│   └── responsive.css             ← التجاوب مع الشاشات المختلفة
│
├── js/
│   ├── config.js                  ← إعدادات الـ API (بدون مفاتيح سرية!)
│   ├── api.js                     ← دوال التواصل مع WooCommerce API
│   ├── cart.js                    ← منطق سلة المشتريات
│   ├── products.js                ← عرض وفلترة المنتجات
│   ├── checkout.js                ← منطق إتمام الطلب
│   ├── auth.js                    ← تسجيل الدخول والتسجيل
│   └── app.js                     ← التهيئة العامة والتنقل
│
├── assets/
│   ├── images/                    ← الصور والأيقونات
│   ├── fonts/                     ← الخطوط المحلية (إن وجدت)
│   └── icons/                     ← أيقونات SVG
│
└── .env.example                   ← نموذج متغيرات البيئة
```

---

## 🔒 الأمان - قائمة تفتيش إلزامية

### قبل النشر (Pre-Deployment Checklist):
- [ ] جميع الاتصالات عبر HTTPS
- [ ] مفاتيح API السرية ليست في كود الـ Frontend
- [ ] تفعيل Rate Limiting على API
- [ ] تفعيل CORS بشكل صحيح (دومينات محددة فقط، ليس *)
- [ ] بوابة الدفع تعمل في وضع Live (ليس Sandbox)
- [ ] تعطيل XML-RPC في WordPress (إذا غير مستخدم)
- [ ] تغيير رابط لوحة التحكم الافتراضي (/wp-admin/)
- [ ] تفعيل المصادقة الثنائية (2FA) لحساب المدير
- [ ] تثبيت إضافة أمان (Wordfence أو Sucuri)
- [ ] أخذ نسخة احتياطية تلقائية (UpdraftPlus)
- [ ] مراجعة صلاحيات مفاتيح API (Read-Only حيث أمكن)

---

## ⚡ الأداء - أفضل الممارسات

### Frontend:
```
1. تحميل كسول للصور (Lazy Loading)
   <img loading="lazy" src="..." alt="...">

2. تخزين مؤقت للمنتجات (Cache)
   - تخزين قائمة المنتجات في localStorage مع timestamp
   - تحديث كل 5-10 دقائق
   - مدة صلاحية: يحددها حجم المتجر

3. تصغير الملفات (Minification)
   - CSS و JS مصغرة في الإنتاج
   - ضغط الصور بصيغة WebP

4. تقسيم الطلبات (Pagination)
   - لا تجلب كل المنتجات دفعة واحدة
   - استخدم per_page=12 أو 20
   - Infinite scroll أو أزرار صفحات
```

### Backend (WordPress):
```
1. تثبيت إضافة تخزين مؤقت (WP Super Cache أو W3 Total Cache)
2. تفعيل Object Cache (Redis أو Memcached)
3. استخدام CDN للصور (Cloudflare أو BunnyCDN)
4. تحسين قاعدة البيانات دورياً
```

---

## 🧪 اختبارات ضرورية قبل الإطلاق

### اختبارات وظيفية:
- [ ] عرض المنتجات بشكل صحيح
- [ ] البحث والفلترة يعملان
- [ ] إضافة/حذف/تعديل عناصر السلة
- [ ] عملية الشراء كاملة (من البداية للنهاية)
- [ ] تسجيل دخول/خروج العميل
- [ ] عرض حالة الطلب
- [ ] تطبيق كوبونات الخصم
- [ ] حساب الشحن والضرائب

### اختبارات التوافق:
- [ ] Chrome, Firefox, Safari, Edge
- [ ] iOS Safari, Android Chrome
- [ ] شاشات: موبايل (375px), تابلت (768px), ديسكتوب (1200px+)
- [ ] اتجاه RTL يعمل بشكل صحيح (الموقع عربي)

### اختبارات الأمان:
- [ ] لا يمكن تعديل الأسعار من الـ Frontend
- [ ] لا يمكن الوصول لبيانات عملاء آخرين
- [ ] XSS Protection (تعقيم المدخلات)
- [ ] CSRF Protection

### اختبارات الأداء:
- [ ] زمن تحميل الصفحة الرئيسية < 3 ثوانٍ
- [ ] حجم الصفحة الإجمالي < 3 MB
- [ ] Google Lighthouse Score > 80

---

## 🌐 اعتبارات خاصة بمتجر العطور

### تصنيفات العطور المقترحة:
```
- حسب النوع: عود، مسك، زهري، خشبي، شرقي، فواكه
- حسب الجنس: رجالي، نسائي، يونيسكس
- حسب المناسبة: يومي، مسائي، رسمي، خاص
- حسب الحجم: 5ml, 12ml, 25ml, 50ml, 100ml
- حسب التركيز: بارفان، أو دو بارفان، أو دو تواليت
```

### بيانات المنتج المطلوبة في WooCommerce:
```
- اسم العطر (عربي + إنجليزي)
- الوصف التفصيلي (المكونات العطرية: القمة، القلب، القاعدة)
- السعر والسعر بعد الخصم
- صور عالية الجودة (3-5 صور لكل عطر)
- التصنيفات والوسوم
- المخزون المتاح
- الأحجام المتوفرة (كمتغيرات - Variations)
- الوزن والأبعاد (للشحن)
- منتجات مشابهة (Upsells & Cross-sells)
```

### ميزات خاصة بمتجر العطور:
```
- ❤️ قائمة المفضلة (Wishlist)
- 🔍 فلتر متقدم (حسب النوع، السعر، الحجم)
- ⭐ تقييمات ومراجعات العملاء
- 🎁 تغليف هدايا (كخدمة إضافية)
- 📦 تتبع الشحن
- 💬 واتساب للتواصل السريع
- 🏷️ عروض وخصومات موسمية
- 📱 إشعارات للعروض الجديدة
```

---

## 🚀 خطوات الإطلاق (Deployment)

### 1. إعداد الاستضافة:
```
Backend (WordPress):
- استضافة تدعم PHP 8.0+ و MySQL 5.7+
- SSL Certificate (Let's Encrypt مجاني)
- الحد الأدنى: 2GB RAM, 20GB Storage

Frontend:
- Vercel أو Netlify (مجاني ومناسب)
- أو استضافة تقليدية مع نفس الدومين
- أو subdomain: shop.sedra.com (Frontend) + admin.sedra.com (Backend)
```

### 2. ربط الدومين:
```
الخيار A: نفس الدومين
- sedra.com → Frontend
- sedra.com/wp-admin → Backend (WordPress)
- يحتاج إعداد Reverse Proxy

الخيار B: نطاقات فرعية (الأسهل)
- www.sedra.com → Frontend
- api.sedra.com → WordPress + WooCommerce API
```

### 3. الإطلاق التدريجي:
```
المرحلة 1: إعداد WordPress + WooCommerce + إدخال منتجات تجريبية
المرحلة 2: بناء الواجهة الأمامية وربطها بالـ API
المرحلة 3: اختبار عملية الشراء كاملة (Sandbox Payment)
المرحلة 4: إدخال المنتجات الحقيقية + تفعيل الدفع الحقيقي
المرحلة 5: الإطلاق الرسمي + مراقبة الأداء
```

---

## 📋 ملاحظات مهمة للمطور (أنا)

> [!CAUTION]
> ### أخطاء قاتلة يجب تجنبها:
> 1. **لا تعدل ملفات WooCommerce الأساسية مطلقاً** - ستُحذف عند التحديث
> 2. **لا تضع Consumer Secret في JavaScript** - سيراه أي شخص
> 3. **لا تثق ببيانات الأسعار القادمة من Frontend** - تحقق دائماً من Backend
> 4. **لا تعطل التحديثات التلقائية** - هذا يعرض الموقع لثغرات أمنية
> 5. **لا تنسَ النسخ الاحتياطي** - قبل أي تعديل كبير

> [!IMPORTANT]
> ### قبل كل جلسة تطوير:
> 1. راجع هذا الملف
> 2. تأكد من أنك تعمل على الملفات الصحيحة (Frontend فقط)
> 3. اختبر التغييرات محلياً قبل رفعها
> 4. لا تنسَ التجاوب مع الموبايل (Mobile-First)
> 5. اتجاه الموقع RTL (اللغة العربية)

> [!TIP]
> ### أولويات التصميم:
> 1. **الفخامة** - متجر عطور يحتاج تصميم فاخر وأنيق
> 2. **السرعة** - العميل لن ينتظر تحميل بطيء
> 3. **البساطة** - تجربة شراء سلسة بأقل خطوات
> 4. **الثقة** - عرض الشهادات والتقييمات وسياسات الإرجاع
> 5. **الهوية** - تصميم يعكس هوية العلامة التجارية "سدرة"

---

## 📞 معلومات التواصل والحسابات

```
🔗 رابط لوحة التحكم:  [يُملأ لاحقاً]
🔗 رابط الموقع:       [يُملأ لاحقاً]
🔑 API Consumer Key:   [يُحفظ في مكان آمن - ليس هنا!]
💳 بوابة الدفع:       [يُحدد لاحقاً]
📧 بريد الدعم:        [يُملأ لاحقاً]
```

---

*هذا الملف مرجع حي - يُحدَّث باستمرار مع تقدم المشروع* ✨
