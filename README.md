<div dir="rtl">

# افزونهٔ فارسی Argus

با این افزونه می‌توانید رابط کاربری [Argus](https://github.com/Ray-lea/Argus) را در ویندوز به فارسی و با چیدمان راست‌به‌چپ ببینید. این ترجمه را کاربران پروژه تهیه کرده‌اند. فایل افزونه فقط متن دارد و برای نصب آن به فایل اجرایی جداگانه نیاز ندارید.

**[دانلود افزونهٔ فارسی](https://github.com/hosseinjalili/Argus-Persian/releases/latest/download/Argus-fa-IR.argusplugin)** · [English guide](#english)

> **پیش از دانلود** در تنظیمات برنامه دنبال گزینهٔ «Language plugins» بگردید. نسخهٔ رسمی ۰٫۹٫۲ این گزینه را ندارد. اگر آن را نمی‌بینید، منتظر [نسخهٔ رسمی دارای این قابلیت](https://github.com/Ray-lea/Argus/releases) بمانید.

## پیش‌نمایش ترجمه

این تصاویر از نسخهٔ آزمایشی قبلی با داده‌های نمونه گرفته شده‌اند. در آن نسخه فارسی داخل برنامه بود، بنابراین ظاهر تنظیمات و متن بعضی پیام‌ها با نسخهٔ دارای افزونه فرق دارد.

![صفحهٔ راه‌اندازی با چیدمان راست‌به‌چپ](Argus-startup.png)

<details>
<summary>نمایش تنظیمات با قلم درشت در پنجرهٔ کوچک</summary>

![پیش‌نمایش تنظیمات با قلم درشت](Argus-minimum-large-text.png)

</details>

## نصب و فعال‌سازی

۱. فایل `Argus-fa-IR.argusplugin` را از پیوند بالا ذخیره کنید. اگر مرورگر پسوند `.txt` یا `.json` به انتهای نام اضافه کرد، آن پسوند اضافی را بردارید.

۲. در تنظیمات Argus بخش زبان و ظاهر را باز کنید و در قسمت افزونه‌های زبان روی **Add…** بزنید.

<div dir="ltr">

**Settings → Language and appearance → Language plugins → Add…**

</div>

۳. فایل را انتخاب کنید. نام «فارسی» و نویسندهٔ `hosseinjalili` را بررسی کنید و **Use** را بزنید.

۴. اگر نوشته‌ها درست نمایش داده می‌شوند، ظرف **۱۵ ثانیه** روی **Keep** بزنید. اگر تأیید نکنید، برنامه خودکار به زبان قبلی برمی‌گردد.

## به‌روزرسانی و بازگشت

- برای به‌روزرسانی، فایل جدید را از همان مسیر اضافه کنید. برنامه نسخهٔ قبلی افزونه را جایگزین می‌کند.
- برای بازگشت، یک زبان داخلی را از فهرست زبان‌ها انتخاب کنید یا روی **Stop using** بزنید.
- برنامه یک کپی از افزونه نگه می‌دارد. پس از نصب می‌توانید فایل دانلودشده را جابه‌جا کنید.

## چرا بعضی پیام‌ها هنوز انگلیسی‌اند؟

Argus متن‌های حساس، از جمله تأیید مجوزها، پایان دادن به پردازش، اجرای وظایف و به‌روزرسانی را با متن داخلی خودش نشان می‌دهد. زبان جایگزین این افزونه انگلیسی است. نصب‌کننده، تاریخچهٔ تغییرات و پنجره‌های خود ویندوز هم خارج از پوشش افزونه‌اند.

اگر ترجمه‌ای نیاز به اصلاح دارد، [گزارش بدهید](https://github.com/hosseinjalili/Argus-Persian/issues/new). نام صفحه، عبارت فعلی و پیشنهادتان را بنویسید. پیش از فرستادن تصویر، اطلاعات شخصی را بپوشانید.

</div>

## English

This community-maintained Persian (فارسی, `fa-IR`) plugin adds a right-to-left interface to [Argus for Windows](https://github.com/Ray-lea/Argus). It is a text-only JSON file. The Argus project does not review third-party translations.

**Compatibility** — You need a build with **Language plugins**. The official v0.9.2 release does not include this feature. If the option is missing, wait for a [compatible official release](https://github.com/Ray-lea/Argus/releases).

1. [Download Argus-fa-IR.argusplugin](https://github.com/hosseinjalili/Argus-Persian/releases/latest/download/Argus-fa-IR.argusplugin). Keep the original extension.
2. Open **Settings → Language and appearance → Language plugins → Add…** and choose the file.
3. Check that the plugin is **فارسی** by **hosseinjalili** and select **Use**.
4. Select **Keep** within **15 seconds**. Otherwise Argus restores your previous language.

To update, add the new file with the same plugin ID. To switch back, choose a built-in language or select **Stop using**. Argus stores its own copy of the plugin.

Protected prompts use Argus’s own wording. The plugin’s fallback is English. The installer, release notes and Windows dialogs are outside its scope. [Report translation issues here](https://github.com/hosseinjalili/Argus-Persian/issues/new).

## Verification

The official Argus plugin checker at [`d0b2cde`](https://github.com/Ray-lea/Argus/commit/d0b2cde1e01593b53fc82116d837f223a056379c) accepted all 2,555 translatable messages in v1.0.0. It reported no missing, stale, refused, protected or unknown entries. The screenshots above show an earlier built-in Persian translation with sample data. The plugin itself was checked with the CLI and has not been tested interactively in this build.

SHA-256 of `Argus-fa-IR.argusplugin` in v1.0.0

```text
d25e4e758b0ae29762089c4f6dbd108ce01ea37693c5e1798594585e44eaeb07
```

To check the plugin yourself, run these commands from the [Argus source tree](https://github.com/Ray-lea/Argus) with the plugin file in the current directory.

```powershell
cargo run --locked -p argus-plugin-cli -- check Argus-fa-IR.argusplugin
cargo run --locked -p argus-plugin-cli -- stats Argus-fa-IR.argusplugin
```

## Credits and license

Persian translation by [hosseinjalili](https://github.com/hosseinjalili), adapted from [Argus PR #864](https://github.com/Ray-lea/Argus/pull/864) with AI assistance. English source strings and the application shown in the screenshots are by the [Argus contributors](https://github.com/Ray-lea/Argus). Screenshots use simulated data.

Licensed under [AGPL-3.0-or-later](LICENSE). See the upstream [plugin guide](https://github.com/Ray-lea/Argus/blob/main/docs/guide/settings/language-plugins.md) and [authoring guide](https://github.com/Ray-lea/Argus/blob/main/docs/development/plugins.md) in Chinese.
