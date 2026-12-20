# بريد الفخر – لكل بطل رسالة 💌

ملفات المشروع: `index.html` (المنصة كاملة) · `firestore.rules` (قواعد الأمان) · هذا الملف.

## ١) Firebase (من console.firebase.google.com، مشروع bareed-alfakhr-new)
1. Firestore Database ← Rules ← احذفي القديم والصقي محتوى `firestore.rules` ← Publish.
2. Authentication ← Sign-in method ← فعّلي Email/Password، وتأكدي من وجود حساب المعلمة في Users وأن UID مطابق للموجود في القواعد.
3. بعد النشر: Authentication ← Settings ← Authorized domains ← أضيفي `اسمك.github.io`.

## ٢) GitHub Pages (من الآيفون)
1. افتحي المستودع bareed-alfakhr-new ← Add file ← Upload files (أو Create new file) وأضيفي `index.html` و`firestore.rules` و`README.md` ← Commit.
2. Settings ← Pages ← Deploy from a branch ← main ← /(root) ← Save.
3. بعد دقيقتين يظهر الرابط: `https://اسمك.github.io/bareed-alfakhr-new/`
   دخول المعلمة: الرابط نفسه + `#teacher`

## ٣) اختبار على جهازين
1. الآيفون: ادخلي لوحة المعلمة، أضيفي طالبًا تجريبيًا واحدًا، واكتبي له رسالة وشهادة.
2. الآيباد: افتحي الرابط العام، اختاري الفصل والاسم، وافتحي الظرف.
3. عدّلي الاسم من الآيفون ← يتغير على الآيباد خلال ثوانٍ. ثم احذفيه ← يختفي.
4. أغلقي Safari وافتحيه: تبقى البيانات.
