تثبيت n8n على Termux باستخدام Ubuntu

في هذا الدليل سنتعلم كيفية تثبيت وتشغيل n8n على نظام Android باستخدام تطبيق Termux وبيئة Ubuntu.

1. تثبيت proot-distro

نقوم أولاً بتثبيت أداة "proot-distro" التي تسمح لنا بتثبيت توزيعات Linux وتشغيلها داخل Termux.
```
pkg install proot-distro -y
```
2. تثبيت Ubuntu

نستخدم الأمر التالي لتحميل وتثبيت توزيعة Ubuntu:
```
proot-distro install ubuntu
```
3. الدخول إلى Ubuntu

بعد انتهاء التثبيت، ندخل إلى بيئة Ubuntu باستخدام:
```
proot-distro login ubuntu
```
4. تثبيت NVM

نستخدم NVM (Node Version Manager) لإدارة إصدارات Node.js وتثبيتها بسهولة.

لتثبيت NVM، ننفذ الأمر التالي:
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```
5. تحديث إعدادات Bash

نقوم بتحميل إعدادات Bash حتى يصبح أمر "nvm" متاحاً في الجلسة الحالية:
```
source ~/.bashrc
```
6. تثبيت Node.js

نقوم بتثبيت الإصدار 24.0.0 من Node.js باستخدام NVM:

```
nvm install 24.0.0
```
7. تفعيل إصدار Node.js

نحدد الإصدار 24 لاستخدامه:
```
nvm use 24
```
8. تثبيت n8n

بعد تثبيت Node.js، نقوم بتثبيت n8n بشكل عام (Global) باستخدام npm:
```
npm install -g n8n
```
9. تشغيل n8n

بعد انتهاء التثبيت، يمكن تشغيل n8n باستخدام:
```
n8n
```
افتراضياً، ستجد واجهة n8n على العنوان التالي:

```
http://localhost:5678
```
---
كيفية إيقاف تشغيل n8n من على termux لكي لا تستهلك موارد الهاتف عن طريق الاموامر الموجودة في صورة
<p align="center">
  <img src="images/CTRL+C.jpg.png" alt="" width="100%">
</p>
ولكن هناك خطوتين اخرى وهيا اطفاء Ubuntu و termux عن طريق كتابة exit ثم اضغط على enter الإطفاء Ubuntu تكرر نفس العملية على termux الاطفائه من الخليفية
من اجل رجوع فقط ادخل الى termux وكتب proot-distro login ubuntu ثم n8n سيتم تشغيل نفس port
ملاحظة: يجب تنفيذ الأوامر بالترتيب، والتأكد من أنك داخل Ubuntu قبل تنفيذ أوامر تثبيت NVM وNode.js وn8n