# -ZA-Pro-OTA-

## تغيير أيقونة البرنامج باستخدام صورة مخصّصة

إذا تريد تخلي صورة معيّنة (مثل الصورة اللي أرسلتها) هي أيقونة التطبيق، اتبع أبسط طريقة حسب نوع مشروعك:

### Flutter (الطريقة الأسهل)
1. حط الصورة داخل المشروع، مثل:
   - `assets/icon.png`
2. أضف الحزمة في `pubspec.yaml`:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.13.1

flutter_launcher_icons:
  android: true
  ios: true
  image_path: assets/icon.png
```

3. نفّذ الأوامر:

```bash
flutter pub get
flutter pub run flutter_launcher_icons
```

> ملاحظة: يفضّل تكون الصورة مربعة (مثلاً 1024x1024) حتى تطلع الأيقونة واضحة.

---

### Android Native (Java/Kotlin)
1. افتح المشروع في Android Studio.
2. كلك يمين على `app` > `New` > `Image Asset`.
3. اختَر الصورة المصدر.
4. فعّل `Adaptive and Legacy` حتى تنبني كل المقاسات.
5. اضغط `Next` ثم `Finish`.

بعدها راح تتولّد ملفات `mipmap` تلقائياً وتتحول أيقونة التطبيق للصورة الجديدة.
