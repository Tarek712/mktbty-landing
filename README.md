# مكتبتي — صفحة الهبوط

صفحة هبوط تطبيق «مكتبتي» (قارئ كتب عربي لأندرويد)، منشورة على https://mktbty.tartech.cv

## البنية
- `index.html` — الصفحة كاملة (اللقطات مضمّنة).
- `mktbty.apk.b64` — ملف التطبيق بصيغة base64؛ زر التحميل في الصفحة يفكّه في المتصفح وينزّله باسم `mktbty.apk`.
- `CNAME` — النطاق المخصص.
- `.github/workflows/pages.yml` — نشر GitHub Pages تلقائياً عند كل دفع.

## تحديث إصدار التطبيق
1. استبدل `mktbty.apk.b64` بترميز base64 للملف الجديد: `base64 -w 76 mktbty.apk > mktbty.apk.b64`
2. حدّث رقم الإصدار والحجم وبصمة SHA-256 في `index.html` (كائن `APK` أعلى السكربت + قسم التحميل).
3. ادفع — النشر يتم تلقائياً.

الإصدار الحالي: 1.4 · SHA-256: `645d54cd114133b74f81d9df848bc7e872ac319d5cc953402303236b2922d5d4`

<!-- deploy trigger: Pages branch deployment enabled 21 Dec 2026 -->
