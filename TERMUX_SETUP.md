# تشغيل SPRIX على Termux (Android)

## تثبيت وتشغيل خدمات البوت الأساسية

من داخل مجلد المشروع:

```bash
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements-termux.txt
python -m compileall -q main.py config.py bot solver
python main.py
```

ملف `requirements-termux.txt` يثبت اعتماديات بوت Telegram وGemini وSQLite، ولا
يثبت Playwright أو Firebase Admin لتجنب اعتماديات Chromium/GRPC غير الملائمة
لبيئة Android. يظل ملف `requirements.txt` الكامل مخصصاً لبيئات Linux وDocker.

## تشغيل حل Qureo بالمتصفح

حل التمارين الذي يتفاعل مع موقع Qureo يحتاج Chromium وPlaywright. لا يدعم المشروع
تشغيل Chromium محلياً داخل Termux. شغّل المشروع الكامل في Linux أو Docker باستخدام
`requirements.txt` وملف `Dockerfile`. عند غياب Playwright محلياً سيظل البوت قادراً
على بدء التشغيل، وستظهر رسالة واضحة عند طلب ميزة المتصفح بدلاً من انهيار استيراد
البوت بالكامل.

يمكن استخدام `PLAYWRIGHT_CDP_URL` للاتصال بمتصفح Chromium بعيد متوافق عبر CDP،
لكن عميل Playwright Python نفسه يجب أن يكون مثبتاً في بيئة تشغيل البوت.

## إعدادات البيئة

ضع إعدادات التشغيل في `.env` محلياً. لا تضع `.env` أو ملفات حساب خدمة Firebase
داخل Git. عند عدم توفر اعتماديات Firebase أو ملف الاعتماد، يستخدم المشروع SQLite
محلياً وفق إعداد `ENABLE_FIREBASE`.
