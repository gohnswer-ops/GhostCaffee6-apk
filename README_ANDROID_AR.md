# Ghost Caffee 7.7.6 — Kotlin / Jetpack Compose + WebView

## إعداد البناء المعتمد

- Android Gradle Plugin: `8.7.2`
- Gradle: `8.9`
- Kotlin Android Plugin: `2.1.20`
- Kotlin Compose Compiler Plugin: `2.1.20` (مطابق لإصدار Kotlin)
- JDK المستخدم لتشغيل Gradle: `17` أو أحدث متوافق
- compileSdk / targetSdk: `35`
- minSdk: `24`
- Java/Kotlin bytecode target: `11`
- applicationId / namespace: `com.ghostcaffee.app`

تم اختيار الإصدارات بحيث تتوافق مجموعة AGP/Kotlin/Gradle مع مصفوفة التوافق الرسمية. لا ترفع إصدار واحد منها منفرداً دون مراجعة التوافق.

## البناء عبر Gradle

من مجلد المشروع الجذري، على بيئة تحتوي JDK 17 وAndroid SDK Platform 35:

```bash
gradle --version
gradle --no-daemon --stacktrace clean assembleDebug
```

إذا كانت بيئة البناء تستخدم Gradle Wrapper، يجب أن تحتوي الحزمة أيضاً على ملفات تشغيل الـ Wrapper (`gradlew` و`gradlew.bat` و`gradle/wrapper/gradle-wrapper.jar`). هذه النسخة تحتفظ بملف `gradle-wrapper.properties` فقط لأن بيئة إعداد الحزمة الحالية لا تحتوي ملف الـ Wrapper التنفيذي؛ لا تستخدم `./gradlew` مع هذه الحزمة قبل إضافة الملفات الثلاثة من عملية `gradle wrapper` موثوقة. استخدم Gradle المثبت في بيئة البناء أو اجعل منصة البناء تنشئ الـ Wrapper.

ناتج Debug المتوقع:
`app/build/outputs/apk/debug/app-debug.apk`

## نقاط فنية مهمة

- `ComposeView.setContent { ... }` دالة عضو داخل `ComposeView`؛ لذلك لا يجب استيراد `androidx.compose.ui.platform.setContent` كدالة top-level. أزيل هذا الاستيراد الخاطئ من `MainActivity.kt`.
- `MainActivity` ترث من `ComponentActivity` لتوفير Lifecycle وSavedState owners اللازمة لـ ComposeView.
- واجهة المنتج الحالية ما زالت WebView معروضة داخل AndroidView؛ هذه ليست إعادة كتابة كاملة للشاشات إلى Compose أصلي.
- لم يتغير `applicationId` أو Firebase config أو قواعد RTDB أو مخطط البيانات.
- لا تستخدم هذه الحزمة Firebase Storage أو Firestore أو Cloud Functions.
- الاهتزازات معطلة ولا يوجد إذن `VIBRATE`.

## ملاحظة عن الاختبار

تم إجراء فحوصات ساكنة للملفات والتبعيات وXML وJSON وJavaScript وسلامة الأرشيف. لم يتم تشغيل Gradle Sync أو `assembleDebug` في بيئة إعداد هذه الحزمة لعدم توفر Android SDK أو Gradle تنفيذي؛ نجاح البناء النهائي يجب تأكيده في بيئة Android SDK فعلية.
