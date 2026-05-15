<p align="center">🚀 MDC Browser & Moongo Search Engine</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-61dafb?style=for-the-badge&logo=electron" alt="Version">
  <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/UI-High--End-ff69b4?style=for-the-badge" alt="UI">
  <img src="https://img.shields.io/badge/Language-Arabic/English-blue?style=for-the-badge" alt="Language">
</p>

<p align="center">
  <b>المتصفح الذكي المتكامل ومحرك البحث المتطور القائم على الذكاء الاصطناعي</b>
  <br>
  <i>A fully-featured Desktop Browser and AI-powered Search Engine.</i>
</p>
> **مشروع شامل يجمع بين محرك بحث ذكي ومتصفح سطح مكتب قوي مدعوم بتقنيات الويب الحديثة**

---

## 📋 جدول المحتويات

- [🚀 الميزات الرئيسية](#-الميزات-الرئيسية)
- [🏗️ بنية المشروع](#️-بنية-المشروع)
- [⚡ المتطلبات](#-المتطلبات)
- [📦 التثبيت والتشغيل](#-التثبيت-والتشغيل)
- [🔧 الإعدادات المتقدمة](#-الإعدادات-المتقدمة)
- [🌐 APIs المتاحة](#-apis-المتاحة)
- [🎨 التخصيص والتطوير](#-التخصيص-والتطوير)
- [🔍 استكشاف الأخطاء](#-استكشاف-الأخطاء)
- [📚 الوثائق والدعم](#-الوثائق-والدعم)

---

## 🚀 الميزات الرئيسية

### 🌐 **متصفح سطح المكتب (Electron)**

- ✅ **تصميم عالي الدقة** - واجهة مستوحاة من Edge مع تأثيرات زجاجية
- ✅ **إدارة التبويبات المتقدمة** - إنشاء، إغلاق، وإدارة متعددة التبويبات
- ✅ **شريط تنقل كامل** - زر الرجوع، التقدم، والتحديث
- ✅ **شريط العناوين الذكي** - بحث تلقائي مع محرك البحث المدمج
- ✅ **إدارة الإشارات المرجعية** - حفظ وتنظيم المواقع المفضلة
- ✅ **أدوات المطور** - DevTools، عرض المصدر، طباعة
- ✅ **دعم النوافذ المنبثقة** - فتح جميع الروابط في نفس النافذة
- ✅ **وضع داكن/فاتح** - تبديل تلقائي حسب النظام

### 🔍 **محرك البحث Moongo**

- ✅ **بحث ذكي في الويب** - نتائج شاملة ودقيقة
- ✅ **إجابات الذكاء الاصطناعي** - تلخيصات ذكية للنتائج
- ✅ **بحث صوتي بالعربية** - دعم كامل للغة العربية
- ✅ **تبويبات متخصصة** - فيديوهات، صور، روابط، أخبار
- ✅ **روابط URL دائمة** - مشاركة نتائج البحث
- ✅ **واجهة متجاوبة** - تصميم مثالي لجميع الأجهزة
- ✅ **وضع داكن/فاتح** - تجربة مريحة للعينين

### 🛠️ **التقنيات المستخدمة**

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Next.js 14, TypeScript, Prisma
- **Desktop**: Electron.js
- **UI/UX**: Tailwind CSS, Radix UI, Lucide Icons
- **Database**: SQLite (Prisma ORM)
- **AI/ML**: تكامل مع نماذج الذكاء الاصطناعي

---

## 🏗️ بنية المشروع

```
MDC Browser & Moongo/
├── browser/                    # تطبيق المتصفح (Electron)
│   ├── browser/               # ملفات المتصفح الرئيسية
│   │   ├── main.js           # نقطة دخول Electron
│   │   ├── package.json      # تبعيات المتصفح
│   │   └── styele/          # واجهة المتصفح
│   │       ├── index.html    # صفحة HTML الرئيسية
│   │       ├── renderer.js   # منطق الواجهة
│   │       └── style.css     # التصميم والأنماط
│   └── standers/             # ملفات إضافية
├── search engan/             # محرك البحث (Next.js)
│   ├── moongo-project/       # مشروع Next.js
│   │   ├── src/              # كود المصدر
│   │   │   ├── app/          # صفحات Next.js
│   │   │   ├── components/   # مكونات React
│   │   │   ├── hooks/        # React Hooks
│   │   │   └── lib/          # مكتبات مساعدة
│   │   ├── prisma/           # قاعدة البيانات
│   │   ├── public/           # الملفات الثابتة
│   │   ├── skills/           # مهارات الذكاء الاصطناعي
│   │   ├── package.json      # تبعيات المشروع
│   │   └── next.config.ts    # إعدادات Next.js
│   └── README-INSTALL.md     # دليل التثبيت
└── .md                       # هذا الملف (README)
```

---

## ⚡ المتطلبات

### للمتصفح (Electron)

- **Node.js**: الإصدار 16 أو أحدث
- **npm**: مدير الحزم الافتراضي
- **مساحة تخزين**: 200MB على الأقل

### لمحرك البحث (Next.js)

- **Node.js**: الإصدار 18 أو أحدث
- **npm/yarn/pnpm**: مدير حزم
- **قاعدة بيانات**: SQLite (مدمجة)
- **مساحة تخزين**: 500MB على الأقل

### أنظمة التشغيل المدعومة

- ✅ **Windows 10/11** (موصى به)
- ✅ **macOS 10.15+**
- ✅ **Linux** (Ubuntu 18.04+)

---

## 📦 التثبيت والتشغيل

### 🚀 **الطريقة السريعة - تشغيل كل شيء**

#### 1. فك ضغط المشروع

```bash
# افتح مجلد المشروع
cd "مسار_المجلد_MDC_Browser"
```

#### 2. تشغيل المتصفح (Electron)

```bash
cd browser/browser
npm install
npm start
```

#### 3. تشغيل محرك البحث (Next.js)

```bash
cd ../../search\ engan/moongo-project
npm install
npx prisma generate
npx prisma db push
npm run dev
```

#### 4. الوصول للتطبيقات

- **المتصفح**: يفتح تلقائياً
- **محرك البحث**: http://localhost:3000

---

### 🔧 **التثبيت التفصيلي**

#### إعداد المتصفح

```bash
# انتقل لمجلد المتصفح
cd browser/browser

# تثبيت التبعيات
npm install

# تشغيل المتصفح
npm start
```

#### إعداد محرك البحث

```bash
# انتقل لمجلد محرك البحث
cd search\ engan/moongo-project

# تثبيت التبعيات
npm install

# إعداد قاعدة البيانات
npx prisma generate
npx prisma db push

# تشغيل الخادم للتطوير
npm run dev

# أو لبناء الإنتاج
npm run build
npm start
```

---

## 🔧 الإعدادات المتقدمة

### ⚙️ **إعدادات المتصفح**

```javascript
// browser/browser/main.js
const WINDOW_OPTIONS = {
  width: 1400, // عرض النافذة
  height: 900, // ارتفاع النافذة
  minWidth: 900, // الحد الأدنى للعرض
  minHeight: 640, // الحد الأدنى للارتفاع
  backgroundColor: "#05070a", // لون الخلفية
};
```

### 🔍 **إعدادات محرك البحث**

```bash
# متغيرات البيئة
cp .env.example .env

# تحرير الإعدادات
nano .env
```

```env
# قاعدة البيانات
DATABASE_URL="file:./dev.db"

# مفاتيح API (اختياري)
OPENAI_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here

# إعدادات الخادم
PORT=3000
NODE_ENV=development
```

### 🎨 **تخصيص التصميم**

```css
/* browser/browser/styele/style.css */
:root {
  --cosmic-bg: #05070a; /* خلفية كونية */
  --glass-bg: rgba(255, 255, 255, 0.05); /* خلفية زجاجية */
  --accent-glow: rgba(156, 39, 176, 0.3); /* توهج */
}
```

---

## 🌐 APIs المتاحة

### 🔍 **APIs البحث**

```bash
# بحث في الويب
GET /api/moongo/web-search?q=كلمة البحث

# قراءة صفحة
GET /api/moongo/web-read?url=https://example.com

# إجابة ذكية
POST /api/moongo/ai-answer
{
  "query": "سؤالك هنا"
}

# بحث محلي
GET /api/moongo/search?q=بحث

# اقتراحات
GET /api/moongo/suggest?q=حرف

# إدارة المستندات
GET /api/moongo/documents

# إحصائيات
GET /api/moongo/stats
```

### 🔐 **المصادقة**

```bash
# إرسال مفتاح API
Header: X-Moongo-Key: mg_XXXX
Header: Authorization: Bearer mg_XXXX
Query: ?api_key=mg_XXXX
```

### 📱 **أمثلة الاستخدام**

```javascript
// بحث بسيط
fetch("/api/moongo/web-search?q=javascript")
  .then((res) => res.json())
  .then((data) => console.log(data));

// إجابة ذكية
fetch("/api/moongo/ai-answer", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ query: "ما هو React?" }),
});
```

---

## 🎨 التخصيص والتطوير

### 🖌️ **تخصيص الواجهة**

```css
/* تخصيص ألوان المتصفح */
.chrome-row-tabs {
  background: linear-gradient(to bottom, #1a2a44, #121d30);
}

.address-bar {
  border-color: rgba(59, 130, 246, 0.4);
  box-shadow: 0 0 10px rgba(59, 130, 246, 0.15);
}
```

### ⚡ **إضافة ميزات جديدة**

```javascript
// إضافة زر جديد في المتصفح
function addCustomButton() {
  const button = document.createElement("div");
  button.className = "util-btn";
  button.innerHTML = "⭐";
  button.onclick = () => navigateTo("https://github.com");
  // إضافته لشريط الأدوات
}
```

### 🔧 **تطوير محرك البحث**

```typescript
// إضافة API جديد
// src/app/api/custom/route.ts
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const query = searchParams.get("q");

  // منطق البحث المخصص
  const results = await searchCustom(query);

  return Response.json({ results });
}
```

---

## 🔍 استكشاف الأخطاء

### 🚫 **مشاكل شائعة في المتصفح**

#### المتصفح لا يفتح

```bash
# تحقق من Node.js
node --version

# إعادة تثبيت التبعيات
cd browser/browser
rm -rf node_modules package-lock.json
npm install
```

#### خطأ في الشبكة

```javascript
// تحقق من إعدادات الـ webview
webview.setAttribute("useragent", "Mozilla/5.0...");
webview.setAttribute("partition", "persist:main");
```

### 🚫 **مشاكل شائعة في محرك البحث**

#### قاعدة البيانات لا تعمل

```bash
# إعادة إنشاء قاعدة البيانات
npx prisma migrate reset
npx prisma db push
```

#### الخادم لا يبدأ

```bash
# تحقق من المنفذ
netstat -ano | findstr :3000

# قتل العملية المستخدمة للمنفذ
taskkill /PID <PID> /F
```

#### خطأ في البناء

```bash
# تنظيف الملفات المؤقتة
rm -rf .next node_modules/.cache
npm run build
```

---

## 📚 الوثائق والدعم

### 📖 **الوثائق التقنية**

- [Electron Documentation](https://www.electronjs.org/docs)
- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)

### 🆘 **الحصول على المساعدة**

- **Issues**: أبلغ عن المشاكل في GitHub
- **Discussions**: شارك الأفكار والاقتراحات
- **Wiki**: وثائق مفصلة للمطورين

### 📞 **التواصل**

- **Email**: ebrahimraya7@gmail.com

---

## 📄 الترخيص

هذا المشروع مرخص تحت رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

---

## 🙏 الشكر والتقدير

شكراً لجميع المساهمين والمطورين الذين ساهموا في بناء هذا المشروع!

**تم تطوير بواسطة**: فريق Moongo Development Team 🚀

---

> **نصيحة**: للحصول على أفضل تجربة، استخدم أحدث إصدار من Node.js وتأكد من وجود اتصال إنترنت مستقر.
