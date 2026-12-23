<div dir="rtl" align="center">

# تعريب PUKEY GODDESS SHOT TRICK

تعريب عربي لِـ PUKEY GODDESS SHOT TRICK (Drunken Goddess Reflux): 1,447 نصًا — القوائم والإعدادات، وأسماء المشروبات والسمات والأدوات والحيل والجوائز، وحوارات البار، وأحداث القصة ونهاياتها، ونداءات المعركة — كحزمة لغة تُضاف داخل `Content\Paks` بلا تعديل أي ملف أصلي.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Pukey-Goddess-Shot-Trick-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.2**](https://github.com/yumorgan34-netizen/Pukey-Goddess-Shot-Trick-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Pukey-Goddess-Shot-Trick-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Pukey-Goddess-Shot-Trick-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## المحتويات

- [عن التعريب](#عن-التعريب)
- [ما الذي يشمله](#ما-الذي-يشمله)
- [قبل التثبيت](#قبل-التثبيت)
- [التثبيت](#التثبيت)
- [لماذا تظهر «العربية» في خانة التركية؟](#لماذا-تظهر-العربية-في-خانة-التركية)
- [التحقق من الحزمة](#التحقق-من-الحزمة)
- [لقطات من اللعبة](#لقطات-من-اللعبة)
- [الإزالة والاستعادة](#الإزالة-والاستعادة)
- [أسئلة شائعة](#أسئلة-شائعة)
- [حدود التعريب](#حدود-التعريب)
- [سجل التغييرات](#سجل-التغييرات)
- [الاعتمادات والحقوق](#الاعتمادات-والحقوق)

## عن التعريب

اللعبة مبنية على Unreal Engine وتقرأ حزم اللغة من `Content\Paks`، فيضيف التعريب ثلاثة ملفات `PUKEY_GODDESS_SHOT_TRICK-Windows_P.{utoc,ucas,pak}` داخل ذلك المجلد. لا يُستبدل ولا يُحذف أي ملف من ملفات اللعبة الأصلية، لذلك يبقى التعريب صالحًا بعد تحديثات Steam العادية (إلا إذا غيّرت اللعبة بنية النصوص نفسها).

| | |
|---|---|
| **اللعبة** | PUKEY GODDESS SHOT TRICK — Drunken Goddess Reflux |
| **المعرّف على Steam** | [4150720](https://store.steampowered.com/app/4150720) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.2 — 2026-12-23 |
| **حجم التعريب** | 0.7 م.ب — حزمة التحميل |
| **صيغة التوزيع** | حزمة ZIP — ثلاثة ملفات حزمة + أداة تثبيت |

## ما الذي يشمله

**نصوص اللعبة**

- 1,447 نصًا: القوائم والإعدادات وشاشات الشرح.
- أسماء المشروبات والسمات والأدوات والحيل والجوائز.
- حوارات البار (100 تبادل)، وأحداث القصة ونهاياتها، ونداءات المعركة.
- ترجمة بالمعنى تحافظ على شخصية فيم سول وأسلوبها.

**التركيب**

- ثلاثة ملفات فقط داخل `Content\Paks` — لا تعديل لأي ملف أصلي.
- «العربية» تظهر في قائمة اللغة داخل اللعبة.
- خط نسخ عربي (Noto Naskh) مضمّن داخل الحزمة، لأن خطوط اللعبة الأصلية بلا محارف عربية.
- نسخة احتياطية تلقائية لأي تثبيت سابق، وتُستعاد عند الإزالة.

## قبل التثبيت

- نسخة أصلية من **PUKEY GODDESS SHOT TRICK** على Steam (رقم اللعبة 4150720) — Windows.
- إغلاق اللعبة قبل التثبيت (الأداة ترفض التثبيت واللعبة مفتوحة، لأن ملفات `Paks` تكون مقفلة).
- **Python 3.10 أو أحدث** لتشغيل أداة التثبيت (من python.org). لا تحتاج اتصالًا بالإنترنت.
- صلاحيات مدير مطلوبة فقط إذا كانت اللعبة مثبتة داخل `Program Files`.

## التثبيت

1. أغلق اللعبة.
2. فك ضغط الحزمة، وانقر نقرًا مزدوجًا على `TML_Launcher.pyw`.
3. اختر مجلد اللعبة (المجلد الذي فيه `PUKEY_GODDESS_SHOT_TRICK.exe`، وغالبًا `...\steamapps\common\PUKEY_GODDESS_SHOT_TRICK`).
4. اضغط **تثبيت التعريب**. تنسخ الأداة الملفات ثم تتحقق من بصمة كل ملف (SHA-256).
5. شغّل اللعبة ← الإعدادات (Settings) ← اللغة (Language) ← **العربية**.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
python apply_patch.py "مسار مجلد اللعبة"
```

## لماذا تظهر «العربية» في خانة التركية؟

قائمة اللغات في اللعبة ثابتة في الكود، وأقرب خانة ترسم الحروف العربية متصلة ومن اليمين إلى اليسار هي التركية (`tr`). لذلك كُتبت نصوص التعريب داخل ملفات اللغة التركية، وأُعيدت تسمية عنصر القائمة إلى «العربية» ليظهر بالاسم الصحيح. لا تختر «Türkçe» في أي نسخة أخرى من اللعبة؛ اختر **«العربية»**.

## التحقق من الحزمة

قد يصل التحميل ناقصًا إذا انقطع الاتصال. قارن البصمة قبل التشغيل:

```bat
certutil -hashfile PukeyGoddess_Arabic_v1.2.zip SHA256
```

البصمة الصحيحة لهذا الإصدار:

```text
d114b3d1a22fe32a2abc704b2a6ecb81470c2bc659b8d530609e749dde69ced8
```

وللتحقق من الملفات بعد فك الضغط:

```bat
python verify_patch.py
```

وللملفات الثلاثة بعد التثبيت (كما في `manifest.json`):

| الملف | الحجم | SHA-256 |
|---|---|---|
| `...-Windows_P.utoc` | 2,423 | `e1880eae6b400c2a80c003e75a275022a6c0e73f5dcd756d5c4a0df98569008b` |
| `...-Windows_P.ucas` | 1,710,834 | `b8ae805bd2db277ebb0c236a074766f53e10dedb4f17f58529381a7773b6e1c8` |
| `...-Windows_P.pak` | 440,835 | `be30a1fb8e6cf3516d8d81f1e90202f4140ad8017ea37e1e43aef5ba0d479a71` |

## لقطات من اللعبة

الصور من داخل اللعبة بعد تثبيت التعريب. اضغط على أي صورة لعرضها بالحجم الكامل.

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-demon-offer.webp"><img src="docs/screenshots/01-demon-offer.webp" width="420"></a><br><sub>عرض الروح المتكبّرة: «ابتلع / لا تبتلع»</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-main-menu.webp"><img src="docs/screenshots/02-main-menu.webp" width="420"></a><br><sub>القائمة الرئيسية</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-difficulty.webp"><img src="docs/screenshots/03-difficulty.webp" width="420"></a><br><sub>اختيار الصعوبة</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-story-scene.webp"><img src="docs/screenshots/04-story-scene.webp" width="420"></a><br><sub>مشهد من القصة</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-challenge-board.webp"><img src="docs/screenshots/05-challenge-board.webp" width="420"></a><br><sub>طاولة التحدي ومكافأته</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/06-score-board.webp"><img src="docs/screenshots/06-score-board.webp" width="420"></a><br><sub>لوحة النقاط: أنت / فيم</sub></td>
</tr>
</table>

## الإزالة والاستعادة

طريقتان، كلتاهما تحذف ملفات الحزمة فقط:

1. من الأداة نفسها: زر **إزالة التعريب**، أو `python remove_patch.py "مسار مجلد اللعبة"`.
2. يدويًا: احذف الملفات الثلاثة من `Content\Paks`:
   `PUKEY_GODDESS_SHOT_TRICK-Windows_P.utoc` · `..._P.ucas` · `..._P.pak`.

> الإزالة تحذف هذه الملفات فقط وتستعيد أي نسخة احتياطية سابقة. لا تُلمس أي ملفات أخرى ولا ملفات الحفظ.

## أسئلة شائعة

| السؤال | الجواب |
|---|---|
| هل يُعدَّل أي ملف أصلي في اللعبة؟ | لا. تُضاف ثلاثة ملفات حزمة فقط، وتبقى كل ملفات اللعبة الأصلية كما هي. |
| هل التحديث من Steam يحذف التعريب؟ | لا، لأنه ملفات إضافية لا يتبعها Steam؛ لكن التحديث قد يغيّر النصوص، فأعد التثبيت بعد التحديثات الكبيرة. |
| هل تتأثر ملفات الحفظ؟ | لا. الحفظ وملفات اللعبة الأخرى لا تُلمس. |
| لماذا خانة اللغة تركية؟ | لأنها أقرب خانة في الكود ترسم العربية متصلة ومن اليمين إلى اليسار، وقد أُعيدت تسميتها إلى «العربية». |
| هل هناك نسخة احتياطية؟ | نعم؛ إن وُجد تثبيت سابق تأخذ الأداة نسخة منه وتستعيدها عند الإزالة. |

## حدود التعريب

- الخط عربي بديل (Noto Naskh) مضمّن في الحزمة، لأن خطوط اللعبة الأصلية بلا محارف عربية؛ الشكل يختلف عن باقي اللغات.
- خانة اللغة في القائمة هي خانة التركية مُعاد تسميتها، لأن اللعبة لا تقبل لغة إضافية في الكود.
- الترجمة غير رسمية، أُعدّت لهذه النسخة من اللعبة؛ وأي تحديث كبير من المطوّر قد يحتاج حزمة جديدة.
- الصوت الياباني يبقى كما هو؛ التعريب للنصوص والواجهة فقط.

## سجل التغييرات

### v1.2 — 2026-12-23

- حزمة جديدة بعد تحديث اللعبة: 1,447 نصًا (أُضيفت النصوص الجديدة إلى التعريب السابق).
- أداة تثبيت تعمل بـ Python 3.10+، وحجم أصغر (0.7 م.ب).

### v1.1 — 2026-12-13

- بناء جديد للحزمة والمثبّت، وبصمات محدَّثة في `SHA256SUMS.txt`.

### v1.0 — 2026-12-08

- أول إصدار: 1,422 نصًا في حزمة من ثلاثة ملفات داخل `Content\Paks`.
- القوائم والإعدادات، المشروبات والسمات والأدوات والحيل والجوائز، حوارات البار، أحداث القصة ونهاياتها، نداءات المعركة.
- خط Noto Naskh مضمّن، نسخة احتياطية تلقائية، و`manifest.json` و`SHA256SUMS.txt` للتحقق الذاتي.

## الاعتمادات والحقوق

- **اللعبة:** PUKEY GODDESS SHOT TRICK — تطوير Alliance Arts وWHO YOU، نشر Alliance Arts
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع حزمة لغة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة، ولا يتجاوز أي حماية تقنية. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for PUKEY GODDESS SHOT TRICK (Drunken Goddess Reflux): 1,447 strings covering menus, settings, drinks, traits, tools, tricks and rewards, bar dialogue, story events and endings, and battle callouts — shipped as three Unreal Engine language-pack files added to `Content\Paks` with no original game file modified.

- **Requirements:** an original Steam copy of PUKEY GODDESS SHOT TRICK (app id 4150720) on Windows, and Python 3.10 or newer.
- **Install:** close the game, unzip the pack, double-click `TML_Launcher.pyw`, pick the game folder, press **تثبيت التعريب** (install), then pick **العربية** under Settings → Language.
- **Language slot:** the game's language list is hard-coded, and the Turkish slot is the one that renders connected right-to-left Arabic, so the pack lives in the Turkish files and the entry is relabelled «العربية».
- **Uninstall:** press uninstall in the tool, run `python remove_patch.py "game folder"`, or delete the three `PUKEY_GODDESS_SHOT_TRICK-Windows_P.{utoc,ucas,pak}` files.
- **Integrity:** `certutil -hashfile PukeyGoddess_Arabic_v1.2.zip SHA256` should give `d114b3d1a22fe32a2abc704b2a6ecb81470c2bc659b8d530609e749dde69ced8`.
- **Font:** the pack carries Noto Naskh, because the game's own fonts have no Arabic glyphs.

Download the latest pack from [Releases](https://github.com/yumorgan34-netizen/Pukey-Goddess-Shot-Trick-Arabic/releases).
This repository distributes a localization pack only — no game assets. The game and its assets belong to their owners.
