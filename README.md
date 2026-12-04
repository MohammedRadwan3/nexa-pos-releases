# NEXA POS downloads

Installer downloads for NEXA POS, a small offline point-of-sale app for Windows.

## Latest: v0.1.1

- File: `NEXA-POS-Setup-0.1.1.exe` (84 MB)
- Windows 10 or 11, 64-bit
- SHA-256: `0397b3023149d300e50ccc48c44c4aa51f3e03599ff4a647ce21616cd2a452af`
- Download it from the Releases page of this repository.

Fixed in this version: v0.1.0 installed but stopped with "The local API stopped (exit 1)" because the
bundled SQLite driver was built for plain Node.js instead of Electron. This build starts normally, and it
has been installed and launched on a real Windows machine (screenshot in the release).

It runs on the shop PC only. No account, no internet connection and no server are needed.
The shop's data stays in a database file on that PC.

## Please read before installing

- Nobody has used it on a shop PC for real work yet. Printing, barcode scanner, cash drawer and weighing
  scale have never been tested with hardware.
- The installer is not code-signed, so Windows SmartScreen will probably warn you.
  Choose "More info" then "Run anyway" if you trust the file and its SHA-256 above.
- If anything goes wrong, the app writes a log to `%APPDATA%\NEXA POS\logs\api.log` and shows the last
  lines of it in the error box. That file is what to send for help.
- The first time it opens it asks for the shop name, an owner account, and your first items.
  Items can be sold by piece or by weight (kg/gram).
- Back up the database file (`%APPDATA%\NEXA POS\data\nexa.db`) before updating.

## عربي

دي نسخة أولى من برنامج كاشير يشتغل على الكمبيوتر من غير نت.
نزّل الملف من صفحة Releases. البرنامج مش موقّع، فممكن ويندوز يطلعلك تحذير: اختار
"More info" وبعدين "Run anyway" لو واثق في الملف والـ SHA-256 اللي فوق.
لو حصلت مشكلة، البرنامج بيكتب ملف log في `%APPDATA%\NEXA POS\logs\api.log` وبينوّر آخر سطور منه في رسالة الخطأ.
