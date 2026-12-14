# Filters.home
auto filters
إليك ملف HTML متكامل بتصميم داكن وعصري يحاكي كافة أقسام موقع «سبيشيال بارتس» بنفس الهيكلية والتفاعلية.
قم بنسخ الكود التالي بالكامل واحفظه في ملف باسم index.html، ثم افتحه بأي متصفح أو عدّل النصوص والأرقام والصور بداخله لتناسب شركتك.
html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>اسم شركتك | قطع غيار وفلاتر النقل الثقيل بالجملة</title>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0f172a;
      --bg-card: #1e293b;
      --bg-card-hover: #283548;
      --primary: #f59e0b;
      --primary-hover: #d97706;
      --whatsapp: #25d366;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Cairo', sans-serif;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.6;
      scroll-behavior: smooth;
    }

    a { text-decoration: none; color: inherit; }

    /* الشريط العلوي */
    header {
      background-color: rgba(15, 23, 42, 0.95);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
      padding: 15px 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }

    .logo-area {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .logo-placeholder {
      width: 45px;
      height: 45px;
      background: var(--primary);
      color: #000;
      font-weight: 800;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
    }

    .brand-name h2 { font-size: 1.2rem; font-weight: 800; }
    .brand-name span { font-size: 0.8rem; color: var(--primary); display: block; }

    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }

    nav a {
      font-weight: 600;
      font-size: 0.95rem;
      transition: color 0.3s;
    }

    nav a:hover { color: var(--primary); }

    /* القسم الرئيسي Hero */
    .hero {
      padding: 80px 5% 50px;
      text-align: center;
      background: radial-gradient(circle at top, #1e293b 0%, #0f172a 70%);
    }

    .badge {
      display: inline-block;
      background: rgba(245, 158, 11, 0.15);
      color: var(--primary);
      padding: 6px 16px;
      border-radius: 20px;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 20px;
      border: 1px solid rgba(245, 158, 11, 0.3);
    }

    .hero h1 {
      font-size: 2.8rem;
      font-weight: 800;
      margin-bottom: 15px;
      line-height: 1.2;
    }

    .hero p {
      color: var(--text-muted);
      max-width: 700px;
      margin: 0 auto 30px;
      font-size: 1.1rem;
    }

    .hero-buttons {
      display: flex;
      justify-content: center;
      gap: 15px;
      flex-wrap: wrap;
    }

    .btn {
      padding: 12px 28px;
      border-radius: 8px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.3s;
      border: none;
      font-size: 1rem;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .btn-primary { background: var(--primary); color: #000; }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-whatsapp { background: var(--whatsapp); color: #fff; }
    .btn-whatsapp:hover { opacity: 0.9; }

    /* الإحصائيات */
    .stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      padding: 20px 5% 60px;
      max-width: 1200px;
      margin: auto;
    }

    .stat-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      padding: 25px;
      border-radius: 12px;
      text-align: center;
    }

    .stat-card h3 { font-size: 2rem; color: var(--primary); font-weight: 800; }
    .stat-card p { color: var(--text-muted); font-weight: 600; }

    /* الأقسام العامة */
    section { padding: 60px 5%; max-width: 1200px; margin: auto; }
    .section-title { text-align: center; margin-bottom: 40px; }
    .section-title h2 { font-size: 2rem; font-weight: 800; margin-bottom: 10px; }
    .section-title p { color: var(--text-muted); }

    /* الشبكة والبطاقات */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 25px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 25px;
      transition: transform 0.3s, background 0.3s;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .card:hover {
      transform: translateY(-5px);
      background: var(--bg-card-hover);
    }

    .card img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      border-radius: 8px;
      margin: 15px 0;
      background: #0f172a;
    }

    .card-tag {
      font-size: 0.8rem;
      color: var(--primary);
      font-weight: 700;
      margin-bottom: 5px;
    }

    .card h3 { font-size: 1.3rem; margin-bottom: 8px; }
    .card p { color: var(--text-muted); font-size: 0.95rem; margin-bottom: 15px; }
    .code-badge {
      background: #0f172a;
      color: var(--primary);
      padding: 4px 10px;
      border-radius: 6px;
      font-family: monospace;
      font-size: 0.9rem;
      display: inline-block;
      margin-top: auto;
    }

    /* مناطق التوزيع */
    .regions-list {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 15px;
    }

    .region-item {
      background: var(--bg-card);
      border: 1px solid var(--border);
      padding: 15px 25px;
      border-radius: 10px;
      font-weight: 700;
    }

    .region-item.hq {
      border-color: var(--primary);
      background: rgba(245, 158, 11, 0.1);
    }

    /* نموذج الطلب السريع */
    .order-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 35px;
      max-width: 800px;
      margin: auto;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
      margin-bottom: 20px;
    }

    .form-group label {
      display: block;
      margin-bottom: 6px;
      font-weight: 600;
      font-size: 0.9rem;
    }

    .form-group input, .form-group select, .form-group textarea {
      width: 100%;
      padding: 12px;
      background: var(--bg-dark);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text-main);
      font-size: 0.95rem;
    }

    /* التبويبات داخل النموذج */
    .tabs {
      display: flex;
      gap: 10px;
      margin-bottom: 15px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
      flex-wrap: wrap;
    }

    .tab-btn {
      background: var(--bg-dark);
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 8px 16px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 700;
    }

    .tab-btn.active {
      background: var(--primary);
      color: #000;
      border-color: var(--primary);
    }

    .tab-content { display: none; }
    .tab-content.active { display: block; }

    .item-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px;
      border-bottom: 1px solid var(--border);
      gap: 10px;
    }

    .item-row input[type="number"] {
      width: 80px;
      padding: 6px;
      text-align: center;
      background: var(--bg-dark);
      border: 1px solid var(--border);
      color: #fff;
      border-radius: 6px;
    }

    .live-summary {
      background: var(--bg-dark);
      padding: 15px;
      border-radius: 8px;
      margin: 20px 0;
      border: 1px dashed var(--primary);
      font-size: 0.9rem;
    }

    /* التذييل Footer */
    footer {
      background: #090d16;
      border-top: 1px solid var(--border);
      padding: 50px 5% 20px;
      margin-top: 60px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 30px;
      max-width: 1200px;
      margin: auto;
      padding-bottom: 30px;
      border-bottom: 1px solid var(--border);
    }

    .footer-bottom {
      text-align: center;
      padding-top: 20px;
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    /* زر واتساب العائم */
    .floating-wa {
      position: fixed;
      bottom: 20px;
      left: 20px;
      background: var(--whatsapp);
      color: #fff;
      padding: 12px 20px;
      border-radius: 50px;
      font-weight: 700;
      box-shadow: 0 4px 15px rgba(37, 211, 102, 0.4);
      z-index: 999;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    @media (max-width: 768px) {
      .hero h1 { font-size: 2rem; }
      header { justify-content: center; gap: 15px; }
    }
  </style>
</head>
<body>

  <!-- الشريط العلوي -->
  <header>
    <div class="logo-area">
      <div class="logo-placeholder">ش</div>
      <div class="brand-name">
        <h2>اسم شركتك للتوريدات</h2>
        <span>موزع معتمد لقطع غيار النقل الثقيل</span>
      </div>
    </div>
    <nav>
      <ul>
        <li><a href="#home">الرئيسية</a></li>
        <li><a href="#brands">الماركات</a></li>
        <li><a href="#products">المنتجات</a></li>
        <li><a href="#regions">مناطق التوزيع</a></li>
        <li><a href="#order">اطلب عرض سعر</a></li>
      </ul>
    </nav>
  </header>

  <!-- القسم الرئيسي -->
  <div id="home" class="hero">
    <div class="badge">موزع معتمد في منطقتك</div>
    <h1>قطع غيار النقل الثقيل. بالجملة.</h1>
    <p>تشكيلة متكاملة من الفلاتر وقطع غيار الفتيس للتجار ومحلات قطع الغيار والورش وأساطيل النقل، بتوزيع منتظم وأسعار تنافسية.</p>
    <div class="hero-buttons">
      <a href="#order" class="btn btn-primary">اطلب عرض سعر الآن</a>
Use code with caution.
ابعت رقم القطعة على واتساب

6
محافظات بنغطيها
+160
صنف بالصور والأكواد
3
ماركات – موزع معتمد
المقر
مركز التوزيع الرئيسي
اختار من الماركة
نبدأ بالفلاتر وقطع غيار التروس، ونتوسع باستمرار لتلبية كافة احتياجات الشاحنات.
موزع معتمد
ماركة الفلاتر الأولى
فلاتر زيت ووقود وهواء وتكييف بجودة عالية مخصصة للشاحنات الثقيلة.
اطلب أصناف الماركة


موزع معتمد
ماركة قطع الفتيس
براميل وفرامل وتروس ورمان بلي لصناديق التروس الحديثة.
اطلب أصناف الماركة


موزع معتمد
ماركة الفلاتر الأوروبية
تشكيلة فلاتر متكاملة مصممة خصيصًا لشاحنات مرسيدس أكتروس.
اطلب أصناف الماركة

أصناف مختارة بالأكواد
نماذج من القطع المتوفرة لدينا جاهزة للتسليم الفوري.
فلتر هواء شاحنة
فلتر هواء خارجي بفيبر مقوى للأجواء الشاقة.
CODE: FL-1001



ترس صندوق تروس
ترس سرعة مقوى مطابق للمواصفات القياسية.
CODE: GB-2045



طقم فلتر وقود
فلتر جاز مزدوج المراحل لحماية نظام الحقن.
CODE: FL-3090



غويشة تعشيق
غويشة نحاسية عالية التحمل لناقل الحركة.
CODE: GB-4112

نطاق التغطية والتوزيع
نصل إليك أينما كنت عبر أسطول توزيع منتظم.
1. المنطقة الأولى
2. المنطقة الثانية
3. المقر الرئيسي ومركز التوزيع
4. المنطقة الرابعة
5. المنطقة الخامسة
6. المنطقة السادسة
اطلب عرض سعر في أقل من دقيقة
حدد الكمية أمام كل صنف تحتاجه، وسيتم تجهيز رسالتك وإرسالها عبر واتساب فورًا.
الاسم / اسم المحل *
رقم الموبايل *
المحافظة / المدينة
المقر الرئيسي
المنطقة الأولى
المنطقة الثانية
أخرى


نوع الطلب
طلب عرض سعر
استفسار عن توافر
فتح حساب تاجر


اختار الأصناف والكميات:
الماركة الأولى
الماركة الثانية
الماركة الثالثة
فلتر هواء شاحنة (FL-1001)



فلتر زيت محرك (FL-1002)


ترس صندوق تروس (GB-2045)



غويشة تعشيق (GB-4112)


طقم فلتر وقود (FL-3090)


ملخص طلبيتك: لم يتم تحديد أي كميات بعد.
ملاحظات إضافية أو أكواد غير موجودة بالقائمة
إرسال الطلب على واتساب

اسم شركتك للتوريدات
بيع بالجملة وتوزيع الفلاتر وقطع غيار الشاحنات الثقيلة بأعلى معايير الجودة والالتزام.
مواعيد العمل
السبت – الخميس: 10 صباحًا – 6 مساءً
الجمعة: إجازة أسبوعية
تواصل معنا
العنوان: اكتب عنوان شركتك بالتفصيل
الهاتف: 01000000000
البريد: info@yourcompany.com
© 2026 اسم شركتك للتوريدات العمومية. جميع الحقوق محفوظة.

تواصل معنا واتساب
// التبديل بين تبويبات الماركات
function openTab(evt, tabName) {
let contents = document.getElementsByClassName("tab-content");
for (let i = 0; i < contents.length; i++) {
contents[i].classList.remove("active");
}
let buttons = document.getElementsByClassName("tab-btn");
for (let i = 0; i < buttons.length; i++) {
buttons[i].classList.remove("active");
}
document.getElementById(tabName).classList.add("active");
evt.currentTarget.classList.add("active");
}
// تحديث ملخص الطلبية تلقائيًا
function updateSummary() {
let inputs = document.querySelectorAll('.qty-input');
let selected = [];
inputs.forEach(input => {
let val = parseInt(input.value);
if (val > 0) {
selected.push(${input.dataset.name}: (${val} قطعة));
}
});
let summaryBox = document.getElementById('summaryBox');
if (selected.length > 0) {
summaryBox.innerHTML = <strong>ملخص طلبيتك:</strong><br> + selected.join('
');
} else {
summaryBox.innerHTML = <strong>ملخص طلبيتك:</strong> لم يتم تحديد أي كميات بعد.;
}
}
// إرسال البيانات إلى واتساب
function sendToWhatsApp() {
// ضع رقم واتساب شركتك هنا بصيغة دولية بدون أصفار أو علامة +
const companyPhone = "201000000000";
const name = document.getElementById('custName').value.trim();
const phone = document.getElementById('custPhone').value.trim();
const city = document.getElementById('custCity').value;
const type = document.getElementById('orderType').value;
const notes = document.getElementById('custNotes').value.trim();
if (!name || !phone) {
alert("يرجى إدخال الاسم ورقم الموبايل أولاً.");
return;
}
let itemsText = "";
document.querySelectorAll('.qty-input').forEach(input => {
let val = parseInt(input.value);
if (val > 0) {
itemsText += ▪ ${input.dataset.name} -> الكمية: ${val}\n;
}
});
if (!itemsText && !notes) {
alert("يرجى تحديد كمية لصنف واحد على الأقل أو كتابة ملاحظاتك.");
return;
}
let message = *طلب جديد من الموقع الإلكتروني*\n;
message += ------------------------\n;
message += *الاسم:* ${name}\n;
message += *الموبايل:* ${phone}\n;
message += *المنطقة:* ${city}\n;
message += *نوع الطلب:* ${type}\n\n;
if (itemsText) {
message += *الأصناف المطلوبة:*\n${itemsText}\n;
}
if (notes) {
message += *ملاحظات:* ${notes}\n;
}
const url = https://wa.me{companyPhone}?text=${encodeURIComponent(message)};
window.open(url, '_blank');
}

### أهم التعديلات المطلوبة لتشغيل الموقع باسمك:
*   **رقم الواتساب:** ابحث عن `201000000000` في الكود (موجود في 3 مواضع: الزر الرئيسي، الزر العائم، وداخل دالة `sendToWhatsApp`) واستبدله برقمك مسبوقًا بكود الدولة.
*   **الشعار والصور:** استبدل روابط `https://via.placeholder.com/...` بمسارات صور منتجاتك الحقيقية، ويمكنك وضع وسم `<img src="logo.png">` مكان مربع الحرف `<div class="logo-placeholder">ش</div>`.
*   **إضافة أصناف جديدة:** لتكرار أي صنف داخل قائمة الطلبات، انسخ سطر `<div class="item-row">...</div>` وغيّر اسم الصنف في النص وفي خاصية `data-name`.

<FollowUp>
هل ترغب في إضافة **خاصية البحث الفوري بالأكواد** داخل قائمة الطلبات، أم تود معرفة خطوات **رفع هذا الملف مجانًا على GitHub Pages** ليصبح موقعًا حيًا؟
</FollowUp>
