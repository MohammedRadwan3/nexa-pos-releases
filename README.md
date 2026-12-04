# NEXA POS downloads

Installer downloads for NEXA POS, a small offline point-of-sale app for Windows.

## Latest: v0.1.6

- File: `NEXA-POS-Setup-0.1.6.exe` (88 MB)
- Arabic user guide: `NEXA-POS-User-Guide-AR.pdf`
- Windows 10 or 11, 64-bit
- SHA-256 of the installer: `d88e3f9589dfab182dc7b909e53c905b8b20ed46af9ddcca7a6c3ed00d2d8af0`
- Download both from the Releases page of this repository.

What it does: sells by piece or by weight (kg/gram), first-run setup for the shop and its items, item editing,
receiving stock without a supplier invoice, a low-stock bell, and now backups you can run and restore from inside
the app, an invoice history where you can reprint, return or void an invoice, and CSV import for a long item list.
Arabic is the default language and the whole app flips right-to-left; the header switch goes back to English.
Works offline: no account, no server, no internet needed.

### Updating from an older version

Install the new file over the old one. Your shop, items, invoices and settings stay where they are; the app keeps
its data in `%APPDATA%\NEXA POS`. The installer does this by itself, and CI checks it: the previous release is
installed, a shop is set up in it, the new build is installed on top, and the same records are read back.

## Please read before installing

- Printing, barcode scanners, cash drawers and weighing scales have not been tested with real hardware.
  Printing goes through the Windows printer dialog, and a scanner works as keyboard input.
- Not code-signed, so Windows SmartScreen will probably warn you. Choose "More info" then "Run anyway" if you
  trust the file and its SHA-256 above.
- E-invoicing (Egypt's ETA) is not built yet.
- If anything goes wrong, the app writes `%APPDATA%\NEXA POS\logs\api.log` and shows the last lines of it in
  the error box. That file is what to send for help.
- Backups are written automatically once a day to `%APPDATA%\NEXA POS\backups`. Copy that folder somewhere else
  once a week so a broken machine does not take the shop's records with it.

## عربي

برنامج كاشير يشتغل على كمبيوتر المحل من غير إنترنت. بيبيع بالقطعة وبالكيلو والجرام، وفيه إعداد أول مرة
للمحل وأصنافه، وتعديل الأصناف، وإضافة مخزون من غير فاتورة مورد، وتنبيه بالأصناف اللي على وشك النفاد،
ونسخ احتياطي أوتوماتيك كل يوم تقدر تسترجع منه، وشاشة فواتير فيها إعادة طباعة وإرجاع وإلغاء، واستيراد
أصناف من ملف CSV. العربي هو اللغة الافتراضية والواجهة من اليمين للشمال، وفيه دليل استخدام عربي PDF.

التحديث: ثبّت الملف الجديد فوق القديم، وبيانات المحل والأصناف والفواتير بتفضل زي ما هي.

البرنامج مش موقّع، فممكن ويندوز يطلعلك تحذير: اختار "More info" وبعدين "Run anyway" لو واثق في الملف
والـ SHA-256 اللي فوق. الطابعة وقارئ الباركود والميزان لسه ما اتجربوش على أجهزة حقيقية، وفاتورة
الضرائب الإلكترونية لسه مش متعملة.
