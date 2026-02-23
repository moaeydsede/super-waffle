رفع المشروع على GitHub Pages (بدون مشاكل)

1) افتح GitHub > New repository
   - Repository name: أي اسم (مثلاً: joodkids)
   - Public
   - Create repository

2) ارفع الملفات مباشرة في جذر الريبو (Root)
   - ارفع كل الملفات الموجودة داخل هذا الـ ZIP كما هي (index.html + باقي الملفات)
   - لا تضعهم داخل مجلد إضافي

3) تفعيل GitHub Pages
   - Settings > Pages
   - Build and deployment:
     Source = Deploy from a branch
     Branch = main
     Folder = /(root)
   - Save

4) الرابط بيكون عادة:
   https://USERNAME.github.io/REPO/

ملاحظات مهمة:
- هذا المشروع يحتوي .nojekyll (مهم جداً) حتى لا يصير مشاكل بالملفات.
- إذا كنت مركّب Service Worker من نسخة قديمة: افتح الموقع ثم اعمل Refresh مرتين، أو امسح كاش المتصفح.
- لوحة الإدارة مخفية من الواجهة (للاستخدام المباشر فقط):
  admin.html
  import.html

إذا لم تظهر المنتجات:
- تأكد أن مجموعة المنتجات موجودة في Firestore داخل Collection اسمها: products
- تأكد أن قواعد Firestore تسمح بالقراءة (allow read: if true;)
