# تهيئة git
git init

# إضافة الملفات
git add .

# عمل أول commit
git commit -m "init: lumia store project"

# ربط المستودع البعيد (بدّل USER و REPO)
git remote add origin https://github.com/USER/lumia-store.git

# تحديد الفرع الرئيسي
git branch -M main

# دفع الملفات إلى GitHub
git push -u origin main
