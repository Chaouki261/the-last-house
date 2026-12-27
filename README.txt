# THE LAST HOUSE — حزمة تجهيز APK

الملفات المرفقة داخل هذا الأرشيف:
- `www/index.html`: النسخة الجاهزة من اللعبة (3 مراحل، حفظ تلقائي، تحكم لمس ولوحة مفاتيح، بطارية مصباح، مطاردة الظل).
- `capacitor.config.json`: إعدادات Capacitor الأساسية.

## خطوات بناء APK:
1. فك ضغط المجلد `the_last_house_apk_project`.
2. افتح الطرفية داخل المجلد ونفّذ:
   npm init -y
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap add android
   npx cap sync android
3. افتح المشروع في Android Studio عبر:
   npx cap open android
4. من القائمة العلوية اختر Build > Build Bundle(s) / APK(s) > Build APK(s).