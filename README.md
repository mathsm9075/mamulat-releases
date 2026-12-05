# Mamulat | معمولات

راہِ سلوک قدم بقدم

یہ معمولات اینڈرائیڈ ایپ کی منظور شدہ ریلیز اور اپ ڈیٹس کا سرکاری ذخیرہ ہے۔ ہر ریلیز میں دو فائلیں ہیں: عام ورژن، اور «علیکم بسنتی» والا ورژن۔ دونوں ایپ کے اندر سے اپنی اپنی اپ ڈیٹ لیتے ہیں۔

[تازہ ترین ریلیز / Latest release](https://github.com/mathsm9075/mamulat-releases/releases/latest) · [تمام ورژن / All releases](https://github.com/mathsm9075/mamulat-releases/releases)

## Installation / انسٹالیشن

Download only an approved APK from this repository. Open it and follow Android's installation confirmation. For an update, do not uninstall the existing app. Back up important records before updating.

صرف یہاں سے منظور شدہ APK حاصل کریں۔ فون کی ہدایات کے مطابق انسٹال کریں۔ اپ ڈیٹ کے لیے پرانی ایپ حذف نہ کریں۔ اہم ریکارڈ کا بیک اپ رکھیں۔

## Updates

Two update feeds, one per channel; an installed app reads only its own and accepts only an APK of its own channel, so neither version can replace the other:

- `latest.json` — channel `stable`, the standard app (`Mamulat_X.apk`)
- `latest_alaikum.json` — channel `alaikum`, the version with «علیکم بسنتی» (`Mamulat_X_private_alaikum.apk`)

Test builds (channel `private`) never update themselves. A feed with `status: unavailable` and `release: null` means no update. Only signed, approved APKs are published here; source code and credentials are not.

دو فیڈ ہیں: `latest.json` عام ورژن کے لیے اور `latest_alaikum.json` «علیکم بسنتی» والے ورژن کے لیے۔ ہر ایپ صرف اپنی فیڈ سے اپ ڈیٹ لیتی ہے۔ آزمائشی ورژن خود اپ ڈیٹ نہیں ہوتے۔

## Distribution and rights / حقوق و تقسیم

This repository is an update-distribution endpoint, not an open-source application repository. GitHub's automatic “Source code” archives are repository snapshots, not the Mamulat Flutter source. Future release archives exclude repository files using Git export attributes. The update metadata remains publicly readable so installed apps can update.

Copyright © 2026 Mamulat. All rights reserved in the original application code, original artwork and branding. Official APKs may be downloaded, installed and used as intended. Publication of the APKs does not grant a license to copy, modify or redistribute the proprietary application code or branding. Third-party components and content remain subject to their applicable licenses and rights.

یہ ذخیرہ صرف منظور شدہ ایپ اپ ڈیٹس کے لیے ہے۔ یہاں اصل فلٹر سورس کوڈ موجود نہیں۔ معمولات کی اصل ایپ اور برانڈ کے حقوق محفوظ ہیں۔ تیسرے فریق کے مواد پر ان کے متعلقہ حقوق و لائسنس لاگو ہیں۔
