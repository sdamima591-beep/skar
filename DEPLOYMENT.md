# 🚀 دليل نشر موقع sker على الاستضافة

## ✅ الموقع جاهز للنشر!

تم تحديث جميع معلومات الاتصال ورقم الهاتف: **07854284295**

---

## 📋 طرق النشر

### 1️⃣ النشر على Vercel (موصى به - مجاني)

**الخطوات:**

1. **إنشاء حساب على Vercel**
   - اذهب إلى: https://vercel.com
   - سجل باستخدام GitHub

2. **رفع المشروع**
   ```bash
   # في مجلد المشروع
   npm install -g vercel
   vercel login
   vercel
   ```

3. **إعداد متغيرات البيئة**
   - في لوحة تحكم Vercel → Settings → Environment Variables
   - أضف المتغيرات من ملف `.env.local`

4. **انتهى!** 🎉
   - سيتم نشر الموقع على رابط مجاني مثل: `sker-store.vercel.app`
   - يمكنك ربط دومين خاص لاحقاً

---

### 2️⃣ النشر على Netlify (بديل مجاني)

1. اذهب إلى: https://netlify.com
2. اسحب مجلد المشروع وأفلته
3. أضف متغيرات البيئة من `.env.local`
4. انتشر الموقع تلقائياً

---

### 3️⃣ النشر على استضافة خاصة (cPanel / VPS)

#### المتطلبات:
- Node.js 18+
- pm2 (لإدارة العمليات)

#### الخطوات:

1. **رفع الملفات**
   ```bash
   # ارفع جميع ملفات المشروع عبر FTP
   # أو استخدم git clone
   ```

2. **تثبيت التبعيات**
   ```bash
   npm install
   ```

3. **بناء المشروع**
   ```bash
   npm run build
   ```

4. **تشغيل المشروع**
   ```bash
   # باستخدام pm2
   npm install -g pm2
   pm2 start npm --name "sker-store" -- start
   pm2 save
   pm2 startup

   # أو مباشرة
   npm start
   ```

5. **إعداد Nginx (اختياري)**
   ```nginx
   server {
       listen 80;
       server_name yourdomain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

---

## 🔧 إعدادات مهمة قبل النشر

### 1. تحديث ملف `.env.local` على الاستضافة

```bash
PEXELS_API_KEY=YPNSYvN3hUzroEFryN4iwFWqYImR11cwr8pCLhebteAejoDyyEC8mEpx
NEXT_PUBLIC_BASE_URL=https://yourdomain.com  # ⚠️ هام: غيّر هذا
NEXT_PUBLIC_SITE_NAME=sker
NEXT_PUBLIC_SITE_DESCRIPTION=متجرك للأمان الذكي
NEXT_PUBLIC_CONTACT_EMAIL=info@sker.store
NEXT_PUBLIC_CONTACT_PHONE=07854284295
NEXT_PUBLIC_WHATSAPP_NUMBER=9647854284295
```

### 2. تحديث الدومين في metadata

في ملف `src/app/layout.tsx`:
```typescript
metadataBase: new URL("https://yourdomain.com")
```

---

## 📦 ملفات المشروع

```
sker-store/
├── .env.local          ← متغيرات البيئة (لا ترفعه لـ git)
├── .env.example        ← نموذج المتغيرات
├── src/                ← كود التطبيق
├── public/             ← الملفات الثابتة
├── package.json        ← التبعيات
└── next.config.ts      ← إعدادات Next.js
```

---

## 🔍 التحقق من الجاهزية

✅ **تم إنجازها:**
- [x] تحديث رقم الهاتف في جميع الصفحات
- [x] إعداد متغيرات البيئة
- [x] تكوين next.config.ts
- [x] إنشاء جميع الصفحات (30 منتج، 6 فئات)
- [x] دعم RTL كامل
- [x] تصميم Responsive
- [x] SEO Optimization

⏳ **ما يحتاج إعداد لاحقاً:**
- [ ] ربط قاعدة بيانات (للطلبات الحقيقية)
- [ ] إضافة بوابة دفع (Stripe/PayPal)
- [ ] إعداد لوحة Admin
- [ ] ربط نظام المصادقة

---

## 🌐 بعد النشر

### الصفحات المتاحة:
- `/` - الصفحة الرئيسية
- `/products` - قائمة المنتجات
- `/products/[slug]` - تفاصيل المنتج
- `/cart` - السلة
- `/checkout` - إتمام الطلب
- `/wishlist` - المفضلة
- `/account` - الحساب
- `/about` - من نحن
- `/contact` - التواصل (رقمك: 07854284295)
- `/privacy-policy` - سياسة الخصوصية
- `/terms` - الشروط والأحكام
- `/returns` - سياسة الإرجاع

---

## 📞 معلومات الاتصال المحدثة

- **الهاتف:** 07854284295
- **واتساب:** https://wa.me/9647854284295
- **البريد:** info@sker.store

---

## 🎯 نصائح للنشر الناجح

1. **استخدم HTTPS دائماً** للأمان
2. **فعّل CDN** لسرعة أفضل
3. **راقب الأداء** باستخدام Google Analytics
4. **اعمل Backup دوري** للبيانات
5. **حدّث التبعيات** بانتظام

---

## 🆘 حل المشاكل الشائعة

### الصور لا تظهر؟
تأكد من إضافة Pexels في `next.config.ts`:
```typescript
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 'images.pexels.com' }
  ]
}
```

### خطأ في البناء؟
```bash
# امسح cache وأعد البناء
rm -rf .next
npm run build
```

### الموقع بطيء؟
- فعّل Image Optimization
- استخدم ISR للصفحات الثابتة  
- فعّل Caching

---

## 📧 الدعم

لأي استفسارات، تواصل على:
- واتساب: 07854284295
- البريد: info@sker.store

---

**تم بناء الموقع بنجاح! 🎉**

جاهز للنشر والاستخدام الفوري.
