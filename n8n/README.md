# تثبيت n8n على Termux باستخدام Ubuntu

في هذا الدليل سنتعلم كيفية تثبيت وتشغيل **n8n** على نظام Android باستخدام تطبيق **Termux** وبيئة **Ubuntu**.

---

## 1. تثبيت proot-distro

نقوم أولاً بتثبيت أداة `proot-distro` التي تسمح لنا بتثبيت توزيعات Linux وتشغيلها داخل Termux.

```bash
pkg install proot-distro -y
```

---

2. تثبيت Ubuntu

نستخدم الأمر التالي لتحميل وتثبيت توزيعة Ubuntu:

```bash
proot-distro install ubuntu
```

---

3. الدخول إلى Ubuntu

بعد انتهاء التثبيت، ندخل إلى بيئة Ubuntu باستخدام:

```bash
proot-distro login ubuntu
```

---

4. تثبيت NVM

نستخدم NVM (Node Version Manager) لإدارة إصدارات Node.js وتثبيتها بسهولة.

لتثبيت NVM، ننفذ الأمر التالي:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

---

5. تحديث إعدادات Bash

نقوم بتحميل إعدادات Bash حتى يصبح أمر nvm متاحاً في الجلسة الحالية:

```bash
source ~/.bashrc
```

---

6. تثبيت Node.js

نقوم بتثبيت الإصدار 24.0.0 من Node.js باستخدام NVM:

```bash
nvm install 24.0.0
```

---

7. تفعيل إصدار Node.js

نحدد الإصدار 24 لاستخدامه:

```bash
nvm use 24
```

---

8. تثبيت n8n

بعد تثبيت Node.js، نقوم بتثبيت n8n بشكل عام (Global) باستخدام npm:

```bash
npm install -g n8n
```

---

9. التحقق من إصدار n8n

```bash
n8n --version
```

---

10. تحديث n8n مستقبلاً

```bash
npm install -g n8n@latest
```

---

11. تشغيل n8n

بعد انتهاء التثبيت، يمكن تشغيل n8n باستخدام:

```bash
n8n
```

افتراضياً، ستجد واجهة n8n على العنوان التالي:

```text
http://localhost:5678
```

---

كيفية إيقاف تشغيل n8n من Termux

لكي لا يستهلك n8n موارد الهاتف، يمكن إيقافه عن طريق الأوامر الموجودة في الصورة:

<p align="center">
  <img src="images/ctrl-c.png" alt="" width="100%">
</p>

وهناك خطوتان إضافيتان:

1. إطفاء Ubuntu عن طريق كتابة exit ثم الضغط على Enter.
2. إطفاء Termux بنفس الطريقة، أو إغلاقه من الخلفية.

---

إعادة تشغيل n8n

من أجل الرجوع، فقط ادخل إلى Termux واكتب:

```bash
proot-distro login ubuntu
```

ثم شغّل n8n:

```bash
n8n
```

سيتم تشغيله على نفس المنفذ Port

```text
http://localhost:5678
```
---

ملاحظة: يجب تنفيذ الأوامر بالترتيب، والتأكد من أنك داخل Ubuntu قبل تنفيذ أوامر تثبيت NVM وNode.js وn8n.
