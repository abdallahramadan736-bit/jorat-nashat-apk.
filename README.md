# جرعة نشاط — مشروع APK (Capacitor)

اللعبة هنا: `www/index.html` (الخطوط مدمجة جواه). أي تعديل على اللعبة يتم في الملف ده بس.

## الطريقة 1: Android Studio (على الكمبيوتر)
1. ثبّت Node.js 22 أو أحدث، وAndroid Studio.
2. افتح الترمنال داخل الفولدر ده:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. في Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. الـAPK هتلاقيه في: `android/app/build/outputs/apk/debug/app-debug.apk`

## الطريقة 2: من غير Android Studio (GitHub)
1. اعمل Repository جديد على GitHub وارفع محتويات الفولدر ده بالكامل (بما فيه فولدر `.github`).
2. افتح تبويب Actions > Build APK > Run workflow.
3. بعد ما يخلص (بضع دقايق) نزّل الملف من Artifacts: `jorat-nashat-apk`.

## مثبّت في المشروع
- تسريع الرسم بكارت الشاشة (hardwareAccelerated) وذاكرة أكبر (largeHeap).
- وضع ملء الشاشة وإبقاء الشاشة شغالة أثناء اللعب.
- اللعبة بتتشغل محليًا من داخل التطبيق، مش لينك.

## بعد تعديل اللعبة
استبدل `www/index.html` ثم شغّل `npx cap sync android` وابني الـAPK من جديد.
