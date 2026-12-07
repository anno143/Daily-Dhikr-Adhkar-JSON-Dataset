# Daily Adhkar & Duas — JSON Dataset

A clean, ready-to-use JSON dataset of **65 adhkar (أذكار)** and **114 authentic duas (دعائیں) in 19 topics**, each in **Arabic, English and Urdu** with transliteration and a **hadith or Quran reference**.

> "Remember Me, and I will remember you." — *Surah Al-Baqarah, 2:152*
>
> "Call upon Me; I will respond to you." — *Surah Ghafir, 40:60*

## Used in the Fajr App

This dataset powers the Dhikr and Dua sections of **[Fajr: Prayer Alarm & Adhan](https://play.google.com/store/apps/details?id=com.alifanalytics.fajr_app)**, an Android app by [Alif Analytics](https://play.google.com/store/apps/details?id=com.alifanalytics.fajr_app).

<a href="https://play.google.com/store/apps/details?id=com.alifanalytics.fajr_app">
  <img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="60">
</a>

**Companion datasets:**
- [99 Names of Allah (Asma ul Husna) JSON Dataset](https://github.com/anno143/99-Names-of-Allah-Asma-ul-Husna-JSON-Dataset)
- [99 Names of Prophet Muhammad ﷺ JSON Dataset](https://github.com/anno143/99-Names-of-Prophet-Muhammad-JSON-Dataset)

## Features

- **65 adhkar**: complete **after-salah**, **morning** and **evening** adhkar as taught in the hadith (each list in recitation order), plus tasbih, tahmid, takbir, istighfar and salawat
- **114 duas** in **19 topics**: sleep, travel, food, prayer, distress, family, health, weather, Quranic duas and more
- Fully vocalized Arabic (with harakat)
- Transliteration for easy reading
- English and **Urdu (اردو)** translations
- Every title, topic name and recitation note in **Arabic, English and Urdu**
- When to recite, with recommended counts for adhkar
- Hadith or Quran reference for every entry
- One file per dua topic, plus a combined file with everything
- Plain UTF-8 JSON: Arabic and Urdu text is stored as readable characters

## Files

```
Adhkar.json               # all 65 adhkar
Duas.json                 # all 114 duas + topic index (source of truth)
duas/
  sleep.json              # one file per topic
  travel.json
  ...
scripts/
  split_duas.py           # regenerates duas/*.json from Duas.json
```

## Adhkar

### Data Structure

`Adhkar.json` is a JSON array:

```json
[
  {
    "id": 1,
    "dhikr": "Tasbih",
    "dhikr_ar": "التسبيح",
    "dhikr_ur": "تسبیح",
    "arabic": "سُبْحَانَ اللَّهِ",
    "transliteration": "SubhanAllah",
    "translation_english": "Glory be to Allah",
    "translation_urdu": "اللہ پاک ہے",
    "recommended_count": "33x after every obligatory prayer / anytime",
    "recommended_count_ar": "33 مرة بعد كل صلاة مفروضة / في أي وقت",
    "recommended_count_ur": "ہر فرض نماز کے بعد 33 مرتبہ / کسی بھی وقت",
    "category": "after_prayer",
    "order": 5,
    "reference": "Sahih Muslim 597"
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | int | Unique ID |
| `dhikr` | string | Common name of the dhikr (English) |
| `dhikr_ar` | string | Name of the dhikr in Arabic |
| `dhikr_ur` | string | Name of the dhikr in Urdu |
| `arabic` | string | Arabic text, vocalized |
| `transliteration` | string | Latin transliteration |
| `translation_english` | string | English translation |
| `translation_urdu` | string | Urdu translation |
| `recommended_count` | string | How many times and when to recite, with its virtue where reported (English) |
| `recommended_count_ar` | string | `recommended_count` in Arabic |
| `recommended_count_ur` | string | `recommended_count` in Urdu |
| `category` | string | One of the categories below |
| `order` | int | Position within its category, in the order the adhkar are usually recited. Sort by it to show a list |
| `reference` | string | Quran or hadith source |

### Categories

| `category` | Meaning | العربية | اردو | Count |
|---|---|---|---|---|
| `after_prayer` | After the obligatory prayers (salah) | أذكار بعد الصلاة | نماز کے بعد کے اذکار | 15 |
| `morning` | Morning adhkar (from Fajr until sunrise or the forenoon) | أذكار الصباح | صبح کے اذکار | 16 |
| `evening` | Evening adhkar (from Asr until Maghrib or the night) | أذكار المساء | شام کے اذکار | 17 |
| `general` | Anytime dhikr | أذكار عامة | عام اذکار | 9 |
| `forgiveness` | Istighfar | الاستغفار | استغفار | 5 |
| `salawat` | Blessings on the Prophet ﷺ | الصلاة على النبي ﷺ | درود شریف | 2 |
| `distress` | In times of worry | أذكار الكرب | پریشانی کے اذکار | 1 |

### Full List

Morning, evening and after-salah adhkar are separate lists. A dhikr that is said at more than one time (e.g. Ayat al-Kursi, the three Quls, Sayyid al-Istighfar) has its own entry in each list, with the count and virtue for that time. The array is grouped by category and sorted by `order`; `id` is unique and stable, but is not the recitation order.

| # | Dhikr | Category | Order |
|---|---|---|---|
| 30 | Istighfar after Salam | `after_prayer` | 1 |
| 27 | Allahumma Antas-Salam | `after_prayer` | 2 |
| 31 | La Mani'a lima A'tayt | `after_prayer` | 3 |
| 32 | Tahlil of Ibn az-Zubayr | `after_prayer` | 4 |
| 1 | Tasbih | `after_prayer` | 5 |
| 2 | Tahmid | `after_prayer` | 6 |
| 3 | Takbir | `after_prayer` | 7 |
| 33 | Completing the Hundred | `after_prayer` | 8 |
| 29 | Ayat al-Kursi | `after_prayer` | 9 |
| 34 | Al-Mu'awwidhat (Al-Ikhlas, Al-Falaq, An-Nas) | `after_prayer` | 10 |
| 28 | Allahumma A'inni | `after_prayer` | 11 |
| 35 | Ta'awwudh of Sa'd after Prayer | `after_prayer` | 12 |
| 36 | Rabbi Qini 'Adhabak | `after_prayer` | 13 |
| 37 | Tahlil after Fajr (10x) | `after_prayer` | 14 |
| 38 | After Fajr: Beneficial Knowledge | `after_prayer` | 15 |
| 39 | Ayat al-Kursi | `morning` | 1 |
| 40 | Al-Mu'awwidhat (Al-Ikhlas, Al-Falaq, An-Nas) | `morning` | 2 |
| 41 | Asbahna wa Asbahal-Mulku Lillah | `morning` | 3 |
| 42 | Allahumma Bika Asbahna | `morning` | 4 |
| 43 | Sayyidul Istighfar (Master Prayer for Forgiveness) | `morning` | 5 |
| 44 | Allahumma 'Alimal-Ghaybi wash-Shahadah | `morning` | 6 |
| 26 | Dua for Well-being and Protection | `morning` | 7 |
| 45 | Allahumma 'Afini fi Badani | `morning` | 8 |
| 24 | Bismillahilladhi La Yadurru | `morning` | 9 |
| 23 | Raditu Billahi Rabban | `morning` | 10 |
| 46 | Ya Hayyu Ya Qayyum | `morning` | 11 |
| 47 | Asbahna 'ala Fitratil-Islam | `morning` | 12 |
| 22 | Hasbiyallahu | `morning` | 13 |
| 48 | Tahlil (Morning) | `morning` | 14 |
| 18 | Tasbih of Juwayriyah | `morning` | 15 |
| 49 | Tasbih wa Bihamdihi (Short) | `morning` | 16 |
| 50 | Ayat al-Kursi | `evening` | 1 |
| 51 | Al-Mu'awwidhat (Al-Ikhlas, Al-Falaq, An-Nas) | `evening` | 2 |
| 52 | Last Two Verses of Al-Baqarah | `evening` | 3 |
| 53 | Amsayna wa Amsal-Mulku Lillah | `evening` | 4 |
| 54 | Allahumma Bika Amsayna | `evening` | 5 |
| 55 | Sayyidul Istighfar (Master Prayer for Forgiveness) | `evening` | 6 |
| 56 | Allahumma 'Alimal-Ghaybi wash-Shahadah | `evening` | 7 |
| 57 | Dua for Well-being and Protection | `evening` | 8 |
| 58 | Allahumma 'Afini fi Badani | `evening` | 9 |
| 59 | Bismillahilladhi La Yadurru | `evening` | 10 |
| 60 | Raditu Billahi Rabban | `evening` | 11 |
| 61 | Ya Hayyu Ya Qayyum | `evening` | 12 |
| 62 | Amsayna 'ala Fitratil-Islam | `evening` | 13 |
| 63 | Hasbiyallahu | `evening` | 14 |
| 64 | Tahlil (Evening) | `evening` | 15 |
| 25 | A'udhu bi Kalimatillah | `evening` | 16 |
| 65 | Tasbih wa Bihamdihi (Short) | `evening` | 17 |
| 4 | Tahlil | `general` | 1 |
| 6 | Hawqalah | `general` | 2 |
| 7 | Tasbih wa Bihamdihi | `general` | 3 |
| 11 | Third Kalima (Tamjeed) | `general` | 4 |
| 12 | Tahlil (Long/Complete) | `general` | 5 |
| 14 | Ta'awwudh | `general` | 6 |
| 15 | Basmalah | `general` | 7 |
| 16 | Kalima Tayyibah (First Kalima) | `general` | 8 |
| 17 | Tasbih wa Bihamdihi (Short) | `general` | 9 |
| 5 | Istighfar | `forgiveness` | 1 |
| 13 | Sayyidul Istighfar (Master Prayer for Forgiveness) | `forgiveness` | 2 |
| 19 | Istighfar with Tawbah | `forgiveness` | 3 |
| 20 | Istighfar (Complete) | `forgiveness` | 4 |
| 21 | Rabbighfir li wa tub 'alayya | `forgiveness` | 5 |
| 9 | Salawat (Short) | `salawat` | 1 |
| 10 | Salawat Ibrahimiyyah | `salawat` | 2 |
| 8 | Hasbunallah | `distress` | 1 |

## Duas

### Topics

| `topic` | English | العربية | اردو | Duas | File |
|---|---|---|---|---|---|
| `sleep` | Sleeping & Waking | النوم والاستيقاظ | سونا اور جاگنا | 5 | [`duas/sleep.json`](duas/sleep.json) |
| `home` | Home | المنزل | گھر | 3 | [`duas/home.json`](duas/home.json) |
| `toilet` | Toilet | الخلاء | بیت الخلاء | 2 | [`duas/toilet.json`](duas/toilet.json) |
| `wudu` | Wudu (Ablution) | الوضوء | وضو | 3 | [`duas/wudu.json`](duas/wudu.json) |
| `mosque_prayer` | Mosque & Prayer | المسجد والصلاة | مسجد اور نماز | 11 | [`duas/mosque_prayer.json`](duas/mosque_prayer.json) |
| `food_drink` | Food & Drink | الطعام والشراب | کھانا پینا | 6 | [`duas/food_drink.json`](duas/food_drink.json) |
| `clothing` | Clothing | اللباس | لباس | 2 | [`duas/clothing.json`](duas/clothing.json) |
| `travel` | Travel | السفر | سفر | 5 | [`duas/travel.json`](duas/travel.json) |
| `distress` | Distress, Anxiety & Debt | الكرب والهم والدَّين | پریشانی، غم اور قرض | 10 | [`duas/distress.json`](duas/distress.json) |
| `forgiveness` | Forgiveness | المغفرة | مغفرت | 5 | [`duas/forgiveness.json`](duas/forgiveness.json) |
| `guidance_knowledge` | Guidance, Knowledge & Decisions | الهداية والعلم واتخاذ القرار | ہدایت، علم اور فیصلے | 10 | [`duas/guidance_knowledge.json`](duas/guidance_knowledge.json) |
| `family` | Parents, Family & Children | الوالدان والأهل والأولاد | والدین، اہل و عیال اور اولاد | 8 | [`duas/family.json`](duas/family.json) |
| `health` | Sickness & Health | المرض والصحة | بیماری اور صحت | 6 | [`duas/health.json`](duas/health.json) |
| `weather` | Rain, Wind & Nature | المطر والريح والطبيعة | بارش، ہوا اور موسم | 6 | [`duas/weather.json`](duas/weather.json) |
| `fasting` | Fasting & Ramadan | الصيام ورمضان | روزہ اور رمضان | 3 | [`duas/fasting.json`](duas/fasting.json) |
| `protection` | Protection | الحفظ والتحصين | حفاظت | 5 | [`duas/protection.json`](duas/protection.json) |
| `social` | Social Etiquette | الآداب الاجتماعية | معاشرتی آداب | 9 | [`duas/social.json`](duas/social.json) |
| `death` | Death, Funeral & Graves | الموت والجنازة والمقابر | موت، جنازہ اور قبرستان | 3 | [`duas/death.json`](duas/death.json) |
| `quranic` | Quranic Duas (Rabbana) | أدعية قرآنية (ربنا) | قرآنی دعائیں (ربنا) | 12 | [`duas/quranic.json`](duas/quranic.json) |

### Data Structure

Each file in `duas/` holds one topic:

```json
{
  "topic": "travel",
  "title_en": "Travel",
  "title_ur": "سفر",
  "title_ar": "السفر",
  "count": 5,
  "duas": [
    {
      "id": 33,
      "topic": "travel",
      "title": "Riding a Vehicle",
      "title_ar": "ركوب المركبة",
      "title_ur": "سواری پر سوار ہوتے وقت",
      "arabic": "سُبْحَانَ الَّذِي سَخَّرَ لَنَا هَٰذَا ...",
      "transliteration": "Subhanal-ladhi sakhkhara lana hadha ...",
      "translation_english": "Glory be to the One who has subjected this to us ...",
      "translation_urdu": "پاک ہے وہ ذات جس نے اسے ہمارے قابو میں کر دیا ...",
      "when": "When riding a car, plane or any vehicle",
      "when_ar": "عند ركوب السيارة أو الطائرة أو أي مركبة",
      "when_ur": "گاڑی، جہاز یا کسی بھی سواری پر سوار ہوتے وقت",
      "reference": "Quran 43:13-14; Sunan Abi Dawud 2602"
    }
  ]
}
```

`Duas.json` contains every dua in one `duas` array, plus a `topics` index (`topic`, `title_en`, `title_ur`, `title_ar`, `file`, `count`) for building menus.

| Field | Type | Description |
|---|---|---|
| `id` | int | Unique ID across all topics |
| `topic` | string | Topic key (matches the file name) |
| `title` | string | Short English title of the dua |
| `title_ar` | string | Title in Arabic |
| `title_ur` | string | Title in Urdu |
| `arabic` | string | Arabic text, vocalized |
| `transliteration` | string | Latin transliteration |
| `translation_english` | string | English translation |
| `translation_urdu` | string | Urdu translation |
| `when` | string | When or how to recite it (English) |
| `when_ar` | string | `when` in Arabic |
| `when_ur` | string | `when` in Urdu |
| `reference` | string | Quran or hadith source |

## Usage

Direct links to the raw files:

```
https://raw.githubusercontent.com/anno143/Daily-Dhikr-Adhkar-JSON-Dataset/main/Adhkar.json
https://raw.githubusercontent.com/anno143/Daily-Dhikr-Adhkar-JSON-Dataset/main/Duas.json
https://raw.githubusercontent.com/anno143/Daily-Dhikr-Adhkar-JSON-Dataset/main/duas/travel.json
```

**JavaScript**

```js
const base = "https://raw.githubusercontent.com/anno143/Daily-Dhikr-Adhkar-JSON-Dataset/main";

// After-salah, morning and evening adhkar, in recitation order
const adhkar = await (await fetch(`${base}/Adhkar.json`)).json();
const byCategory = cat => adhkar.filter(d => d.category === cat).sort((a, b) => a.order - b.order);
const afterPrayer = byCategory("after_prayer");
const morning = byCategory("morning");
const evening = byCategory("evening");

// One dua topic
const travel = await (await fetch(`${base}/duas/travel.json`)).json();
console.log(travel.title_ur, travel.duas[0].arabic);
```

**Python**

```python
import json

with open("Duas.json", encoding="utf-8") as f:
    data = json.load(f)

for t in data["topics"]:
    print(t["title_en"], "-", t["title_ur"], f"({t['count']})")

sleep = [d for d in data["duas"] if d["topic"] == "sleep"]
print(sleep[0]["translation_urdu"])
```

**Dart / Flutter**

```dart
final jsonStr = await rootBundle.loadString('assets/duas/food_drink.json');
final topic = json.decode(jsonStr);
print(topic['title_ur']);
for (final d in topic['duas']) {
  print(d['arabic']);
}
```

> Tip: Urdu and Arabic are right-to-left. Render them with RTL text direction and a font that supports Arabic script (e.g. Noto Nastaliq Urdu, Noto Naskh Arabic, Amiri). Quranic duas include pause marks (ۚ ۖ ۗ), so use a font that supports them.

## About the References

References use the common numbering on [sunnah.com](https://sunnah.com) for hadith and surah:ayah for the Quran. The virtues mentioned in `recommended_count` and `when` are short summaries of what the referenced hadith reports. Some narrations (e.g. in Abu Dawud, Tirmidhi and Ibn Majah) are graded differently by different scholars; check the reference if you need the grading.

## Contributing

Corrections and additions are welcome. Please open an issue or a pull request with the `id`, the field, and a source for the change.

To add or edit a dua, change `Duas.json` only, then run:

```bash
python scripts/split_duas.py
```

This regenerates every file in `duas/` so the per-topic files always match `Duas.json`.

## Credits

Compiled by [Alif Analytics](https://play.google.com/store/apps/details?id=com.alifanalytics.fajr_app).

## License

Free to use in personal and commercial projects. Please keep a link back to this repository.
