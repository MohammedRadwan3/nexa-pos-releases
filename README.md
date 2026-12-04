# NEXA POS downloads

Installer downloads for NEXA POS, a small offline point-of-sale app for Windows.

## v0.1.0 (first build)

- File: `NEXA-POS-Setup-0.1.0.exe` (84 MB)
- Windows 10 or 11, 64-bit
- SHA-256: `fd3f83604ac340298572944270b90faebec8505f8297f78efbd8703b154733f1`
- Download it from the Releases page of this repository.

It runs on the shop PC only. No account, no internet connection and no server are needed.
The shop's data stays in a database file on that PC.

## Please read before installing

- This is a first build. It has not been installed on a real Windows PC yet, so install,
  uninstall, upgrade and printing are untested. Treat the first install as a test.
- The installer is not code-signed, so Windows SmartScreen will probably warn you.
  Choose "More info" then "Run anyway" if you trust the file and its SHA-256 above.
- Barcode scanner, receipt printer, cash drawer and weighing scale are simulated in software.
  They have never been tested with real hardware.
- The first time it opens it asks for the shop name, an owner account, and your first items.
  Items can be sold by piece or by weight (kg/gram).
- Back up the database file (`%APPDATA%\NEXA POS\data\nexa.db`) before updating.

## عربي

دي نسخة أولى من برنامج كاشير يشتغل على الكمبيوتر من غير نت.
نزّل الملف من صفحة Releases. البرنامج مش موقّع، فممكن ويندوز يطلعلك تحذير: اختار
"More info" وبعدين "Run anyway" لو واثق في الملف والـ SHA-256 اللي فوق.
لسه ما اتجربش على ويندوز حقيقي ولا على طابعة أو ميزان، فالتركيب الأول اعتبره تجربة.
