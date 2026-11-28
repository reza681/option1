# option1 — دیتابیس ابری برنامهٔ تحلیل اختیار معامله

این ریپو فقط یک **دیتابیس ابری** برای برنامهٔ «تحلیل استراتژی اختیار معامله» است.

- فایل `data.json` آخرین وضعیت پوزیشن‌ها را نگه می‌دارد.
- خودِ برنامه به‌صورت خودکار این فایل را می‌خواند و به‌روز می‌کند — **لطفاً آن را دستی ویرایش نکنید.**
- هر کسی برنامه را باز کند، همین داده‌ها را می‌بیند.

## برای اجازهٔ نوشتن از داخل برنامه

یک Personal Access Token با دسترسی محدود به همین ریپو بسازید:

1. به [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new) بروید.
2. **Repository access** → گزینهٔ «Only select repositories» → ریپوی `option1` را انتخاب کنید.
3. **Permissions → Repository permissions → Contents** → مقدار **Read and write**.
4. توکن را بسازید و در تنظیمات «همگام‌سازی ابری» داخل برنامه وارد کنید.

> توکن فقط در مرورگر خودتان (localStorage) ذخیره می‌شود و به هیچ سروری ارسال نمی‌شود.

---

# option1 — cloud database for the option strategy panel

This repository is only a **cloud database** for the option strategy panel app.
`data.json` is read and updated automatically by the app — do not edit it manually.
To allow writes from the app, create a fine-grained Personal Access Token scoped to
this repository with **Contents: Read and write** permission.
