# تحديثات برامج محمد سعيد

مستودع عام واحد لكل البرامج. البرامج بتسأل عن التحديث من هنا، والملفات نفسها بتتحمّل من صفحة الإصدارات (Releases).

## إزاي البرنامج بيسأل

كل برنامج له ملف بيان (manifest) باسمه في جذر المستودع:

```
https://raw.githubusercontent.com/mohamedsaeed-eg/updates/main/<program>.json
```

مثال: `islami.json` للبرنامج الإسلامي، و`radio-tv.json` لبرنامج راديو وتلفزيون الكمبيوتر.

البرنامج بيقرأ الملف ده عند الفتح (ومع زرار "تحقق من التحديثات")، ويقارن `versionCode` بالنسخة اللي عنده. لو اللي في الملف أكبر، بيعرض للمستخدم إن فيه تحديث، ويحمّل من `url`، ويتأكد من `sha256` قبل التثبيت.

## شكل ملف البيان

```json
{
  "program": "islami",
  "name": "البرنامج الإسلامي",
  "platform": "android",
  "version": "3.0",
  "versionCode": 21,
  "published": "2026-12-02T03:10:00Z",
  "size": 356408328,
  "sha256": "2704beb1f29c6b49fc15ccdc1f7a7709",
  "url": "https://github.com/mohamedsaeed-eg/updates/releases/download/islami-v3.0/Islami-3.0.apk",
  "notes": "إيه الجديد في النسخة دي",
  "mandatory": false
}
```

- `versionCode`: رقم صحيح بيزيد في كل نسخة، وهو اللي البرنامج بيقارن بيه.
- `size`: حجم الملف بالبايت.
- `sha256`: بصمة الملف بعد التحميل.
- `url`: رابط تحميل مباشر من صفحة الإصدارات.
- `mandatory`: لو `true` البرنامج يلزم المستخدم بالتحديث.

## إزاي تنشر نسخة جديدة

1. اعمل إصدار (Release) جديد في المستودع، والوسم (tag) اسمه `<program>-v<version>`، مثال: `islami-v3.0`.
2. ارفع ملف البرنامج في الإصدار ده كأصل (asset)، واسم الملف يبقى `<program>-<version>.<ext>`.
3. عدّل ملف البيان `<program>.json` بالقيم الجديدة: `version`, `versionCode`, `published`, `size`, `sha256`, `url`, `notes`.
4. حدّث ملف البيان في الفرع `main`.

رابط التحميل دايمًا بالشكل ده:

```
https://github.com/mohamedsaeed-eg/updates/releases/download/<tag>/<asset>
```

ملحوظة: ما تستخدمش `releases/latest/download/...` لأن المستودع فيه أكتر من برنامج، و"latest" بيرجع آخر إصدار في المستودع كله مش آخر إصدار للبرنامج.

## حدود

- ملفات المستودع العادية أقصاها 100 ميجا، فملفات البرامج بتتحمّل في الإصدارات (كل أصل لحد 2 جيجا).
- ملف البيان بيتقرأ من `raw.githubusercontent.com` من غير أي مصادقة، ومن غير حدود طلبات زي الـ API.
