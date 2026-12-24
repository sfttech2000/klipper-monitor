# KlipperMon web installer

Installs KlipperMon (a touch screen for 3D printers running Klipper + Moonraker, over Wi-Fi) on the
LCDwiki / Hosyond 2.8" ESP32-S3 Display (ES3C28P) from a browser over USB: computers with Chrome or Edge
(Web Serial), Android phones with Chrome and an OTG cable (WebUSB).

firmware/boot.bin goes to 0x0 and firmware/app.bin to 0xe000, so the settings (NVS 0x9000-0xDFFF) are kept;
"erase" wipes the whole chip first. The page refuses boards that are not ESP32-S3 or have less than 16MB
flash. Installs go through this page only, so each one is counted. ota-s3.json and klippermon-s3-<version>.bin
are the screens' own Wi-Fi update.

Demo: a 1-day free trial from the first start, then the screen locks until unlocked (LINE: https://lin.ee/SjUh1ct).
Not open source. Uses esptool-js 0.6.1 (Apache-2.0), vendored in mobile/esptool-js/ with its licence.
Made by tee & claude.
