# NEXA POS downloads

Installer downloads for NEXA POS, a small offline point-of-sale app for Windows.

## Latest: v0.1.2

- File: `NEXA-POS-Setup-0.1.2.exe` (84 MB)
- Windows 10 or 11, 64-bit
- SHA-256: `22e539efd067f296b377667ae3345dc1d89a8d730a6cacf173b959ec51a0dba7`
- Download it from the Releases page of this repository.

What it does: sells by piece or by weight (kg/gram), first-run setup for the shop and its items, item editing,
receiving stock without a supplier invoice, and a low-stock bell. Arabic is the default language and the
whole app flips right-to-left; the header switch goes back to English. Works offline, no account, no server.

## Please read before installing

- No real shop use yet: printing, barcode scanner, cash drawer and weighing scale have never been tested with hardware.
- Not code-signed, so Windows SmartScreen will probably warn you. Choose "More info" then "Run anyway" if you
  trust the file and its SHA-256 above.
- If anything goes wrong, the app writes `%APPDATA%\NEXA POS\logs\api.log` and shows the last lines of it in
  the error box. That file is what to send for help.
- Back up the database file (`%APPDATA%\NEXA POS\data\nexa.db`) before updating.

## عربي

برنامج كاشير يشتغل على كمبيوتر المحل من غير إنترنت. بيبيع بالقطعة وبالكيلو والجرام، وفيه إعداد أول مرة
للمحل وأصنافه، وتعديل الأصناف، وإضافة مخزون من غير فاتورة مورد، وتنبيه بالأصناف اللي على وشك النفاد.
العربي هو اللغة الافتراضية والواجهة من اليمين للشمال.

البرنامج مش موقّع، فممكن ويندوز يطلعلك تحذير: اختار "More info" وبعدين "Run anyway" لو واثق في الملف
والـ SHA-256 اللي فوق. لسه ما اتجربش على ويندوز حقيقي في محل ولا على طابعة أو ميزان.
