# Special VPN

A Kotlin Android client and a C# desktop client for VPN profiles and subscriptions.

کلاینت اندروید و ویندوز برای اتصال با کانفیگ شخصی یا اشتراک ارائه‌دهندهٔ VPN. هر دو نسخه رابط فارسی راست‌به‌چپ و انگلیسی دارند و از Xray، OpenVPN، Cisco/OpenConnect، WireGuard و L2TP/IPsec با کلید اشتراکی پشتیبانی می‌کنند.

## دانلود نسخهٔ پایدار

| سیستم‌عامل | نیازمندی | نصب نسخهٔ ۲.۰.۰ | جزئیات و تأیید فایل |
| --- | --- | --- | --- |
| ویندوز | Windows 10 یا 11، معماری x64، ‎.NET Framework 4.8 | [دانلود نصب‌کنندهٔ x64](https://github.com/sabialballa/SpecialVPN/releases/download/windows-v2.0.0/SpecialVPN-Windows-2.0.0-x64-Setup.exe) | [یادداشت انتشار](https://github.com/sabialballa/SpecialVPN/releases/tag/windows-v2.0.0) · [SHA-256](https://github.com/sabialballa/SpecialVPN/releases/download/windows-v2.0.0/SHA256SUMS-Windows-2.0.0.txt) |
| اندروید | Android 7.0 یا جدیدتر | [دانلود APK امضاشدهٔ یونیورسال](https://github.com/sabialballa/SpecialVPN/releases/download/v2.0.0/SpecialVPN-2.0.0-universal-release.apk) | [یادداشت انتشار](https://github.com/sabialballa/SpecialVPN/releases/tag/v2.0.0) · [SHA-256](https://github.com/sabialballa/SpecialVPN/releases/download/v2.0.0/SHA256SUMS-2.0.0.txt) |

نسخهٔ ۲.۰.۰ حداقل نسخهٔ پشتیبانی‌شده در هر دو پلتفرم است. کلاینت‌های مجهز به به‌روزرسانی اجباری، پس از بررسی انتشار، نصب نسخهٔ جدید را برای ادامهٔ اتصال درخواست می‌کنند. برای ارتقا می‌توانید فایل رسمی را روی نسخهٔ قبلی نصب کنید. اشتراک‌ها و پروفایل‌های ذخیره‌شده حفظ می‌شوند.

## شروع کار

1. در **اشتراک‌ها** لینک HTTPS ارائه‌دهنده را اضافه کنید. اگر فقط یک کانفیگ دارید، در **سرورها** گزینهٔ افزودن را بزنید.
2. اشتراک و سرور را انتخاب کنید. برای Xray، **Test latency** تأخیر واقعی را اندازه می‌گیرد و **Fastest** سرورها را بر اساس نتیجه مرتب می‌کند.
3. اتصال را برقرار کنید. صفحهٔ خانه IP خروجی، زمان اتصال و حجم ارسال و دریافت را نشان می‌دهد. نمایش سهمیه، سابقهٔ مصرف و تعداد دستگاه‌ها به داده‌های پنل اشتراک بستگی دارد.

در **مسیریابی** می‌توانید عبور مستقیم مقصدهای ایران را بر پایهٔ دامنه، محدودهٔ IP یا هر دو تنظیم کنید. در نسخهٔ ویندوز، بررسی نسخهٔ برنامه و به‌روزرسانی موتورهای Xray، sing-box و WireGuard به‌صورت جداگانه در **تنظیمات** در دسترس است.

## افزودن اشتراک از مرورگر

هر دو کلاینت این دو قالب را باز می‌کنند. آدرس کامل HTTPS را یک بار URL-encode کنید و در پارامتر `url` قرار دهید.

| نوع اشتراک | نمونه با دامنهٔ آزمایشی |
| --- | --- |
| Xray | `specialvpn://install-sub?url=https%3A%2F%2Fexample.org%2Fsub%2Fdemo` |
| OpenVPN، Cisco، WireGuard و L2TP | `specialvpn://import-sub?url=https%3A%2F%2Fexample.org%2Fsub%2Fdemo` |

## توسعه و ساخت

برای بازسازی هر نسخه، آرشیو سورس همان پلتفرم را از انتشارش بگیرید. این آرشیوها ورودی‌های ساخت مربوط به همان فایل نصبی را مشخص می‌کنند.

| پلتفرم | سورس متناظر ۲.۰.۰ | محیط و نقطهٔ شروع |
| --- | --- | --- |
| ویندوز | [سورس Windows](https://github.com/sabialballa/SpecialVPN/releases/download/windows-v2.0.0/SpecialVPN-Windows-2.0.0-source.zip) | C# و WPF روی ‎.NET Framework 4.8. از پوشهٔ اصلی سورس، `scripts/fetch-engines.ps1` و سپس `scripts/build.ps1` را اجرا کنید. تست‌ها با `scripts/test.ps1` اجرا می‌شوند. |
| اندروید | [سورس Android](https://github.com/sabialballa/SpecialVPN/releases/download/v2.0.0/SpecialVPN-2.0.0-source.zip) | Kotlin و Gradle با JDK 21 و Android SDK 37. از پوشهٔ `V2rayNG`، دستور `.\gradlew.bat :app:assembleFdroidDebug` را برای ساخت محلی اجرا کنید. |

برای گزارش مشکل، پلتفرم، نسخهٔ برنامه، نوع اتصال و مراحل بازتولید را بنویسید. لینک اشتراک، کانفیگ و مشخصات ورود را پیش از ارسال از گزارش حذف کنید. [گزارش مشکل](https://github.com/sabialballa/SpecialVPN/issues) · [کانال تلگرام](https://t.me/iSpeedTopVPN)

کد برنامه با مجوز **GPL-3.0** منتشر می‌شود. کلاینت اندروید بر پایهٔ v2rayNG ساخته شده و کلاینت ویندوز پیاده‌سازی مستقل WPF دارد. مجوز و اعتبار مؤلفان وابستگی‌ها همراه سورس هر پلتفرم است. [مجوز پروژه](LICENSE) · [اطلاعات فورک](FORK-NOTICE.md) · [v2rayNG 2.3.14](https://github.com/2dust/v2rayNG/tree/2.3.14)
