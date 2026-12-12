<div dir="rtl">

<div align="center">

# EasyVouch Mini

**إيزي فوش ميني** — إدارة احترافية لسيرفرات MikroTik وتوليد كروت الهوتسبوت من ويندوز

[![الموقع](https://img.shields.io/badge/%D8%A7%D9%84%D9%85%D9%88%D9%82%D8%B9-musalem.github.io%2Feasyvouch-38bdf8)](https://musalem.github.io/easyvouch/mini.html)
[![الإصدار](https://img.shields.io/badge/%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1-1.21-22c55e)](https://musalem.github.io/easyvouch/mini.html)
[![النظام](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6)](#المتطلبات)
[![MikroTik](https://img.shields.io/badge/MikroTik-RouterOS-2A428C)](#المتطلبات)
[![التجربة](https://img.shields.io/badge/%D8%AA%D8%AC%D8%B1%D8%A8%D8%A9%20%D9%85%D8%AC%D8%A7%D9%86%D9%8A%D8%A9-7%20%D8%A3%D9%8A%D8%A7%D9%85-f59e0b)](#الترخيص)

</div>

---

> **هذا الريبو هو صفحة المنتج العامة.**
> الكود المصدري لـ EasyVouch Mini خاص وغير منشور هنا. الريبو مخصص للتعريف بالبرنامج، صور من الواجهة، المتطلبات، طريقة التثبيت، والترخيص.

## نبذة

**EasyVouch Mini** برنامج سطح مكتب لويندوز لإدارة سيرفرات **MikroTik RouterOS** وتوليد كروت الدخول (Vouchers) وطباعتها. يتصل بالراوتر مباشرة بدون سيرفر وسيط، ويدير ثلاث بيئات عمل:

| البيئة | الاستخدام |
| --- | --- |
| Hotspot | كروت دخول لشبكات الواي فاي والكافيهات والمشاريع الصغيرة |
| User Manager | مستخدمون وباقات على يوزرمانجر المايكروتك |
| Broadband / PPPoE | اشتراكات إنترنت منزلية ومشتركو البرودباند |

## لمن هذا البرنامج

- مزودو خدمة الإنترنت (ISP) الصغار والمتوسطون الذين يديرون أكثر من راوتر.
- فنيو شبكات المايكروتك الذين يولّدون كروتًا بالكميات ويطبعونها للعملاء.
- أصحاب الكافيهات والمشاريع والفنادق التي تعمل بنظام Hotspot.
- مديرو الشبكات الذين يحتاجون إدارة مركزية لكل راوتراتهم من مكان واحد.

## المميزات

### اتصال مرن مع MikroTik
- دعم الاتصال عبر **LAN** أو **VPS / سيرفرات سحابية** أو **IP عام**.
- تنفيذ مباشر على الراوتر بدون أي سيرفر وسيط بين البرنامج والمايكروتك.
- إدارة مركزية لعدد غير محدود من السيرفرات والراوترات.
- دعم جميع إصدارات **RouterOS**.

### توليد الكروت وطباعتها
- إنشاء الكروت دفعة واحدة بكميات كبيرة.
- طباعة متسلسلة مع تنظيم تلقائي للكروت داخل صفحة الطباعة.
- ضبط حجم الكارت وأبعاده وعدد الكروت في الصفحة.
- إعدادات توزيع متقدمة: ترتيب عادي أو معكوس، طباعة على وجه واحد أو وجهين (Duplex)، وطباعة طويلة (Long Flip).
- توليد باركود و QR لكل كارت.

### تصميم الكروت
- محرر تصميم يعتمد على محرك **SkiaSharp**.
- تحريك العناصر بحرية وسحبها بالماوس، وتكبير وتصغير مباشر.
- تحكم دقيق في النصوص والخطوط.
- إخراج بجودة عالية جاهز للطباعة.

### إدارة الباقات والصلاحيات
- إنشاء وتعديل الباقات: السرعة، المدة، سعر البيع، عدد المستخدمين المتزامنين.
- تعطيل الكروت بعد مدة محددة أو بعد استهلاك حد معين.
- التحكم في حد التحميل لكل باقة.
- منع أو تفعيل مشاركة الاتصال (Tethering) لشبكة المستخدم.

### إدارة صفحات الدخول (Hotspot)
- 5 قوالب مجانية جاهزة وقابلة للتعديل.
- استيراد قوالب جاهزة وإضافة قوالب خاصة.
- استعراض ملفات الصفحة (HTML / CSS / الصور) داخل البرنامج قبل النشر.

### أدوات تشغيلية
- **لوحة تحكم** تعرض أعداد مستخدمي Hotspot و User Manager و PPPoE وحالة الراوتر والذاكرة والترافيك.
- **تشخيص السيرفر**: 11 فحصًا تلقائيًا للراوتر (Hotspot، PPP، User Manager، الحزم المثبتة، الموارد، الـ DNS، قواعد الفايروول، الساعة، مساحة القرص وغيرها).
- **إعداد راوتر جديد**: معالج ينشئ إعدادات الراوتر الأساسية تلقائيًا (Bridge، IP، DNS، NAT، Hotspot، Pool).
- **تنبيهات تلجرام**: إشعارات على بوت تلجرام عند مراقبة تسجيل الدخول أو الأحداث المهمة.

## لقطات من البرنامج

| شاشة الاتصال بالسيرفر | قائمة السيرفرات المحفوظة |
| --- | --- |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m1.png" width="420" alt="شاشة الاتصال بسيرفر MikroTik في EasyVouch Mini"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m2.png" width="420" alt="قائمة السيرفرات المحفوظة في EasyVouch Mini"> |
| **لوحة التحكم** | **تنبيهات تلجرام** |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m3.png" width="420" alt="لوحة تحكم EasyVouch Mini"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m4.png" width="420" alt="إعداد تنبيهات تلجرام في EasyVouch Mini"> |
| **إنشاء الكروت وتصميم الكارت** | **إعدادات التسلسل والتوزيع للطباعة** |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m5.png" width="420" alt="إنشاء كروت Hotspot وتصميم الكارت"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m6.png" width="420" alt="إعدادات تسلسل وتوزيع الكروت داخل صفحة الطباعة"> |
| **الباقات والبروفايلات** | **صلاحيات الكروت المتقدمة** |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m7.png" width="420" alt="إدارة باقات Hotspot في EasyVouch Mini"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m8.png" width="420" alt="صلاحيات وتعطيل كروت Hotspot"> |
| **تحديث حدود التحميل** | **تشخيص السيرفر** |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m9.png" width="420" alt="تحديث حدود التحميل للباقات"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m10.png" width="420" alt="أداة تشخيص السيرفر في EasyVouch Mini"> |
| **إعداد راوتر جديد** | **محرر صفحات الدخول** |
| <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m11.png" width="420" alt="معالج إعداد راوتر MikroTik جديد"> | <img src="https://raw.githubusercontent.com/musalem/easyvouch/main/screenshot/m12.png" width="420" alt="محرر صفحات دخول الهوتسبوت مع القوالب"> |

## المتطلبات

| المتطلب | الحد الأدنى |
| --- | --- |
| نظام التشغيل | Windows 7 / 8 / 10 / 11 |
| .NET Framework | 4.8 (مطلوب تثبيته قبل التشغيل) |
| دقة الشاشة | 1024×768 أو أعلى |
| الراوتر | أي جهاز MikroTik RouterOS يدعم Hotspot |

## التثبيت

1. حمّل النسخة التجريبية من صفحة المنتج: <https://musalem.github.io/easyvouch/mini.html>
2. فك ضغط الملف في مجلد على الجهاز.
3. تأكد من تثبيت **.NET Framework 4.8**.
4. شغّل البرنامج، ثم أدخل عنوان السيرفر وبورت الـ API (الافتراضي 8728) واسم المستخدم وكلمة المرور، واضغط اتصال.

## الترخيص

**EasyVouch Mini برنامج مدفوع** ومحمي بنظام ترخيص رقمي خاص بـ MusaleM for Software.

- **تجربة مجانية 7 أيام** بكل خصائص البرنامج قبل الشراء.
- الترخيص مرتبط بجهاز الكمبيوتر، ولا يُنقل لجهاز آخر إلا بمراجعة الدعم.
- يُصدر مفتاح تفعيل خاص بعد الشراء لفتح النسخة الكاملة بشكل دائم.
- يُحظر إعادة التوزيع أو الهندسة العكسية أو تزوير مفاتيح التفعيل.

© 2026 مصطفى شاهين — MusaleM for Software. جميع الحقوق محفوظة.

## الدعم والتواصل

| القناة | الرابط |
| --- | --- |
| واتساب | <https://wa.me/201223084810> |
| تلجرام | <https://t.me/EasyVouch> |
| البريد الإلكتروني | <m.shaheenx@gmail.com> |
| صفحة المنتج | <https://musalem.github.io/easyvouch/mini.html> |

## روابط

- الموقع الرسمي: <https://musalem.github.io/easyvouch/>
- متجر MusaleM for Software: <https://musalem.github.io/store/>
- EasyVouch Lite (نسخة الهوتسبوت الخفيفة): <https://musalem.github.io/easyvouch/lite.html>
- MikroVault (حماية وتشفير صفحات الهوتسبوت): <https://musalem.github.io/easyvouch/mikrovault.html>

---

## English

**EasyVouch Mini** is a Windows desktop application for managing **MikroTik RouterOS** servers and generating, designing and printing hotspot vouchers. It connects to the router directly, with no intermediate server, and works with Hotspot, User Manager and Broadband (PPPoE) setups.

**Highlights**

- Direct connection over LAN, public IP, or a VPS / cloud server. No middleman server.
- Batch voucher generation with sequential, duplex and long-flip printing layouts.
- Card designer built on SkiaSharp, with drag and resize editing and print-quality output.
- Package and profile management: speed, duration, price and concurrent users per profile.
- Card permissions: time-based disabling, download limits, and tethering control.
- Hotspot login page editor with 5 free templates and template import.
- Server diagnostics with 11 automated checks, a one-click new-router setup wizard, and Telegram notifications.

**Requirements:** Windows 7 / 8 / 10 / 11, .NET Framework 4.8, any MikroTik RouterOS device with hotspot support.

**License:** Commercial software by MusaleM for Software. A 7-day full-featured trial is available. Licenses are bound to the machine and issued as activation keys after purchase.

**Product page:** <https://musalem.github.io/easyvouch/mini.html>

*This repository is the public product page. The source code is proprietary and not published here.*

</div>
