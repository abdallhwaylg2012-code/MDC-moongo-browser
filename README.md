# <p align="center">🚀 MDC Browser & Moongo Search Engine</p>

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

---

## 🌟 نظرة عامة | Overview
مشروع **MDC Browser** و **Moongo Search Engine** هو محاولة لكسر الروتين في عالم التصفح. يجمع بين قوة **Electron** في تطبيقات سطح المكتب، ومرونة **Next.js 14** في بناء محركات بحث ذكية. تم تصميم الواجهة بأسلوب **Glassmorphism** لتعطي تجربة بصرية فائقة الحداثة.

---

## 🔥 المميزات | Features

### 🖥️ متصفح MDC
- **💎 واجهة زجاجية (Glassmorphism):** تصميم عصري مع تأثيرات شفافية وتوهج نيون.
- **📑 تبويبات متعددة:** نظام إدارة تبويبات سلس يشبه المتصفحات العالمية.
- **🚀 السرعة والتحكم:** مبني على Electron لضمان الوصول الكامل لإمكانيات الجهاز.
- **🛠️ أدوات المطورين:** دعم مدمج لـ DevTools لفحص المواقع وتطويرها.

### 🔍 محرك بحث Moongo
- **🤖 دعم AI:** تلخيص ذكي لنتائج البحث وتقديم إجابات مباشرة.
- **🎙️ البحث الصوتي:** دعم كامل للأوامر الصوتية باللغة العربية.
- **📱 متجاوب بالكامل:** تصميم يعمل بكفاءة على الحواسب والهواتف.
- **⚙️ لوحة تحكم API:** واجهات برمجية سهلة الدمج في مشاريع أخرى.

---

## 🛠️ التقنيات المستخدمة | Tech Stack

| المجال | التقنية |
| :--- | :--- |
| **التطبيقات** | [Electron.js](https://www.electronjs.org/)[cite: 2] |
| **الويب** | [Next.js 14](https://nextjs.org/)[cite: 2] |
| **اللغات** | TypeScript, JavaScript, HTML5, CSS3[cite: 2] |
| **قواعد البيانات** | [Prisma](https://www.prisma.io/) + SQLite[cite: 2] |
| **التنسيق** | [Tailwind CSS](https://tailwindcss.com/)[cite: 2] |

---

MDC-Browser-Moongo/
├── 📂 browser           # تطبيق Electron لسطح المكتب[cite: 2]
│   ├── main.js         # محرك التشغيل الرئيسي[cite: 2]
│   └── 📂 style        # واجهات CSS و HTML المتطورة[cite: 2]
├── 📂 search-engine     # محرك Moongo (Next.js)[cite: 2]
│   ├── 📂 src/app      # منطق البحث والـ API[cite: 2]
│   └── 📂 prisma       # قاعدة بيانات الروابط والنتائج[cite: 2]
└── 📜 README.md         # الملف الحالي[cite: 2]

###⚙️ المتطلبات | Prerequisites
Node.js: الإصدار 18 أو أحدث[cite: 2].

NPM: مثبت تلقائياً مع نود[cite: 2].

مفتاح API: (اختياري) لتفعيل ميزات الذكاء الاصطناعي[cite: 2].

🤝 المساهمة | Contributing
نرحب بكل المساهمات! سواء كانت تحسين في الكود، إضافة ميزة، أو حتى تصحيح لغوي[cite: 2].

Fork للمشروع[cite: 2].

إنشاء فرع جديد git checkout -b feature/AmazingFeature[cite: 2].

عمل Commit للتعديلات[cite: 2].

فتح Pull Request[cite: 2].

📜 الترخيص | License
هذا المشروع مرخص بموجب رخصة MIT[cite: 2]. يمكنك استخدامه وتطويره بحرية[cite: 2].


## 🚀 التشغيل السريع | Quick Start

### أولاً: تشغيل المتصفح (The Browser)
```bash
cd browser/browser
npm install
npm start
cd search-engine/moongo-project
npm install
npx prisma db push
npm run dev
