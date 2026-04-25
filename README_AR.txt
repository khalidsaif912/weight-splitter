نسخة GitHub Pages PWA Style

طريقة الرفع:
1) ارفع جميع الملفات في نفس مجلد الريبو على GitHub Pages.
2) افتح الرابط بصيغة HTTPS، مثل: https://USER.github.io/REPO/
3) افتح DevTools > Application:
   - Manifest يجب أن يظهر بدون أخطاء.
   - Service Worker يجب أن يظهر Activated and running.
4) إذا كانت نسخة قديمة موجودة: Unregister للـ Service Worker القديم ثم Clear site data.
5) افتح الصفحة من جديد. إذا لم يظهر زر التثبيت داخل الصفحة، استخدم قائمة Chrome/Edge > Install app.

مهم:
- لا تفتح الملف محلياً file:// لأن PWA لن تعمل.
- استخدم index.html من مسار الريبو وليس رابط ملف خام.
- ملف pwa-check.html موجود فقط للفحص.
