# Content Review: Translations, Arabic Text and References

A full pass over all 29 adhkar and 114 duas: Arabic text, transliteration, English and Urdu translations, recitation notes and references. Hadith numbers follow sunnah.com; Quran references use surah:ayah.

## Fixed

### Arabic text

| Entry | Problem | Fix |
|---|---|---|
| Adhkar 13 (Sayyid al-Istighfar) | Missing `لَكَ` in the second phrase. Bukhari 6306 reads `وَأَبُوءُ لَكَ بِذَنْبِي` | Added `لَكَ` to the Arabic and transliteration |
| Adhkar 11 (Third Kalima) | Different vocalization from the rest of the file (`اللهِ`, `للهِ`, `إِلَهَ`) | Standardised to `اللَّهِ`, `لِلَّهِ`, `إِلَٰهَ` |
| Dua 28 (After eating) | `حَمْدًا` is not in Bukhari 5458, which reads `الْحَمْدُ لِلَّهِ كَثِيرًا طَيِّبًا…` | Removed it |
| Dua 8 (Entering the home) | The opening of the narration, `اللَّهُمَّ إِنِّي أَسْأَلُكَ خَيْرَ الْمَوْلِجِ وَخَيْرَ الْمَخْرَجِ`, was missing | Added in all four text fields |
| Dua 97 (Mirror) | The wording didn't match the cited source. Ahmad 3823 reads `اللَّهُمَّ أَحْسَنْتَ خَلْقِي فَأَحْسِنْ خُلُقِي` | Changed to match the source |
| Duas 52, 53, 63, 89, 111 | Began with `رَّبِّ` / `رَّبَّنَا`. The shadda only exists in the Mushaf because of the word before it (e.g. `وَقُل رَّبِّ`). A dua read on its own starts with `رَبِّ` | Removed the leading shadda |

### English

| Entry | Problem | Fix |
|---|---|---|
| Dua 76 | Diseases mistranslated: *baras* (برص) is vitiligo/leucoderma, not leprosy, and *judham* (جذام) is leprosy, not elephantiasis | "vitiligo (baras), madness, leprosy (judham)…" |
| Adhkar 13 | "my covenant and my promise to You". The Arabic `عَهْدِكَ وَوَعْدِكَ` means **Your** covenant and promise | "I abide by Your covenant and Your promise" |
| Dua 28 | "which cannot be sufficed, nor bid farewell to" didn't make sense in English | Rewritten |

### Urdu

| Entry | Problem | Fix |
|---|---|---|
| Dua 41 | `عاجزی` means humility (a virtue) in Urdu, but `العجز` here means helplessness/incapacity | `بے بسی` |
| Dua 88 | `ہم تجھے ان کے مقابلے میں کرتے ہیں` is not a complete Urdu sentence | `ہم تجھے ان کے مقابلے میں (ڈھال) بناتے ہیں` |
| Dua 45 | `مجھے… کافی ہو جا` is awkward Urdu | `…بچا کر کفایت فرما` |
| Adhkar 7 | Word order was awkward: `اللہ عظمت والا پاک ہے` | `پاک ہے اللہ اپنی تعریف کے ساتھ، پاک ہے اللہ عظمت والا` |
| Dua 34 | `بے شک` (for `إِنَّا`) was missing, though Dua 33 (same verse) has it | Added |
| Dua 47 | `میں ہی` adds an emphasis that isn't in the Arabic | Removed `ہی` |
| Dua 65 | `بیویوں` narrows `أَزْوَاجِنَا` (spouses) to "wives". The English says "spouses" | `جیون ساتھیوں` |
| Dua 72 | `تجھے` is used to address Allah, but this line is said **to a sick person** | `تمہیں` |

### Recitation notes and virtues

| Entry | Problem | Fix |
|---|---|---|
| Adhkar 4 (Tahlil) | "100x daily" isn't in Tirmidhi 3383. The 100x virtue belongs to the long tahlil (Adhkar 12) | "Anytime (the best dhikr)" |
| Adhkar 13 | "Guarantees Paradise" overstated the hadith | Now says what the hadith says: whoever says it with conviction and dies that day or night is among the people of Paradise |
| Adhkar 20 | "3x" isn't in Abu Dawud 1517 or Tirmidhi 3577 | Replaced with the reported virtue |
| Dua 97 | The mirror context comes only from a weaker narration (Ahmad 3823 has no mirror) | Noted in `when` |
| Dua 101 | `فَلْتَصْبِرْ وَلْتَحْتَسِبْ` is third person ("let her be patient"), because it was a message to the Prophet's ﷺ daughter | Noted in `when` how to say it directly |

## References added

| Entry | Added |
|---|---|
| Adhkar 3 | Sahih Muslim 596 (the 34x takbir after prayer, which 597 doesn't cover) |
| Adhkar 9 | Sunan Abi Dawud 1047 (Friday); at-Tabarani for 10x morning/evening (grading disputed) |
| Adhkar 11 | Sunan Abi Dawud 832 (all five phrases together) |
| Adhkar 21 | Note that Tirmidhi's wording ends *at-Tawwabul-Ghafur* |
| Dua 8 | Grading note: weak chain (al-Albani) |
| Dua 14 | Sahih al-Bukhari 426 (preferring the right) |
| Dua 17 | Sahih Muslim 399 |
| Duas 18, 20 | Sunan Abi Dawud 886, Jami' at-Tirmidhi 261 (source of "3x") |
| Dua 90 | Sunan Ibn Majah 3509 (invoking blessing against the evil eye; the title mentions it but only a Quran verse was cited) |
| Dua 97 | Sahih Ibn Hibban 959 |
| Dua 101 | Sahih Muslim 923 |

All other references were checked and match their entries.

## Not changed (owner's decision)

1. **Transliteration is inconsistent for ظ.** Sometimes it's `dh` (*'Adheem*, *hifdhuhuma*), which is also the spelling for ذ (*dhikr*, *dhanbi*). Elsewhere it's `z` (*zalamtu*, *zalimin*, *manzar*). Choose one scheme, for example `z` or `ẓ` for ظ, and apply it everywhere.
2. ~~Counts inside the text fields.~~ Fixed in the second review (Duas 34 and 74).
3. **Dua 75** starts with `أَنِّي`, which is the Quran's wording after `إِذْ نَادَىٰ رَبَّهُ`. As a standalone dua it is usually said as `رَبِّ أَنِّي مَسَّنِيَ الضُّرُّ…` or kept as a quotation.
4. **Weak or disputed narrations** (Abu Dawud 5096, the at-Tabarani salawat count, the mirror context) are kept but labelled. Remove them if the app should list only sahih/hasan material.

---

# Second Review: Checked Against the Source Texts

Every entry's Arabic was compared word for word against the full Arabic text of the Quran and of Bukhari, Muslim, Abu Dawud, Tirmidhi, Ibn Majah, Nasa'i, Malik and al-Adab al-Mufrad. Hadith numbers that needed confirming were checked on sunnah.com and dorar.net.

**Quran:** all 41 Quranic entries match the Mushaf (Hafs) letter for letter. The only differences are Mushaf spelling conventions, which are correct.

## Arabic changed to match the cited source

| Entry | Problem | Fix |
|---|---|---|
| Dua 2 (Lying down) | Read `بِاسْمِكَ رَبِّي … فَإِنْ أَمْسَكْتَ`, a mix of narrations. Bukhari 6320 reads `بِاسْمِكَ رَبِّ … إِنْ أَمْسَكْتَ` | Matched Bukhari 6320. Noted that Muslim 2714 has `فَاغْفِرْ لَهَا` |
| Dua 6 (Leaving home) | `وَلَا حَوْلَ`: Abu Dawud 5095 and Tirmidhi 3426 have no `وَ` | `لَا حَوْلَ` |
| Dua 23 (Four things) | Grave first, then Hell: matches neither source exactly. Muslim 588 has Hell first | Muslim 588 order, all four text fields |
| Dua 30 (For the one who feeds you) | `وَاسْقِ مَنْ سَقَانِي`. Muslim 2055 reads `وَأَسْقِ مَنْ أَسْقَانِي` | Matched Muslim |
| Dua 31 (Wearing clothes) | Abu Dawud 4023 reads `كَسَانِي هَٰذَا الثَّوْبَ` | Added `الثَّوْبَ` |
| Dua 73 (Ruqyah) | `اللَّهُمَّ رَبَّ النَّاسِ، أَذْهِبِ الْبَأْسَ، اشْفِ أَنْتَ الشَّافِي` is not found in any one narration. Bukhari 5743 says `اشْفِهِ` (heal *him*) | Bukhari 5750 / Muslim 2191 wording: `أَذْهِبِ الْبَاسَ رَبَّ النَّاسِ، وَاشْفِ أَنْتَ الشَّافِي…` |
| Dua 74 (Pain) | `(ثَلَاثًا)` / `(سَبْعًا)` inside the recitable Arabic | Moved the counts to `when` |
| Dua 82 (New moon) | Tirmidhi 3451 reads `أَهْلِلْهُ` | `أَهْلِلْهُ` (*ahlilhu*) |
| Dua 102 (Graves) | `بِكُمْ` isn't in Muslim 975 (it's in Aisha's narration, Muslim 974, which has other differences) | Removed `بِكُمْ` |
| Adhkar 20 (Istighfar, complete) | The wording with `الْعَظِيمَ` is Tirmidhi 3577's, which reads `الْحَيَّ الْقَيُّومَ`. Abu Dawud 1517 has no `الْعَظِيمَ` | Tirmidhi's vowelling. Reference notes the Abu Dawud difference and adds Tirmidhi 3397 (3x before sleep) |
| Adhkar 23 (Raditu billahi) | `صَلَّى اللَّهُ عَلَيْهِ وَسَلَّمَ` was inserted into the narrated wording | Removed from the Arabic and transliteration (the English keeps it in parentheses) |

## References corrected

| Entry | Problem | Fix |
|---|---|---|
| Adhkar 7 | Bukhari 6406 has the phrases in reverse order (`سُبْحَانَ اللَّهِ الْعَظِيمِ` first) | Bukhari 6682, 7563; Muslim 2694 |
| Adhkar 11 | Abu Dawud 832 ends at `إِلَّا بِاللَّهِ`, without `الْعَلِيِّ الْعَظِيمِ` | Added Ibn Majah 3878, which has it |
| Adhkar 22 | This is Abu ad-Darda's own statement (mawquf). It also contains "whether sincere or not", which scholars flag. Al-Albani grades it mawdu' | Grading noted in `recommended_count` and `reference` |
| Adhkar 23 | Abu Dawud 5072 reads `رَضِينَا … رَسُولًا`, and "3x" comes from neither cited source | Tirmidhi 3389 first; added Ibn Majah 3870 and Musnad Ahmad 18967 (3x) |
| Adhkar 25 | "3x evening" had no source | Tirmidhi 3604 |
| Dua 37 | Ibn Majah 2825 is the Prophet ﷺ saying `أَسْتَوْدِعُكَ` **to** a traveller. The traveller's `أَسْتَوْدِعُكُمُ` is in Ahmad | Musnad Ahmad 9230 |
| Dua 41 | Bukhari 6369 has `الْجُبْنِ وَالْبُخْلِ` (reverse order) | Bukhari 6363, which matches the text |
| Dua 48 | Printed Tirmidhi 3513 adds `كَرِيمٌ`, which the text here (correctly) omits | Noted it, and added Ibn Majah 3850 (without `كَرِيمٌ`) |
| Dua 70 | The `أُعِيذُكُمَا` wording isn't Bukhari 3371's (`أَعُوذُ`) | Abu Dawud 4737, Tirmidhi 2060; Bukhari kept as secondary |
| Dua 77 | Bukhari 1032 has no `اللَّهُمَّ` | Added al-Adab al-Mufrad 686 |
| Dua 81 | "Muwatta 1801" isn't a valid number. It is also a Companion's practice, not a hadith | Muwatta Malik 56:26; al-Adab al-Mufrad 723. `when` says it is Ibn az-Zubayr's practice |
| Dua 15 | No source for leaving with the left foot | al-Mustadrak of al-Hakim (Anas) |

## Translations

| Entry | Fix |
|---|---|
| Adhkar 13 | Urdu `اپنے گناہوں` → `اپنے گناہ` (`ذَنْبِي` is singular). Transliteration `ad-dhunuba` → `adh-dhunuba` |
| Dua 24 | Urdu `مجھے اور میری اولاد کو…` made all offspring the object. `وَمِن ذُرِّيَّتِي` means "and from among my offspring" |
| Dua 34 | `(3x)` / `(3 بار)` written out in full |
| Dua 65 | Urdu `جیون ساتھیوں` (Hindi usage) → `شریکِ حیات` |
| Adhkar 12 | The 100x and 10x virtues were merged. They are now listed separately |
| Adhkar 26, Duas 49, 100 | Marked as the opening of a longer dua |

## Still for the owner to decide

- **Adhkar 6 / Dua 6 Urdu** renders the hawqalah with its traditional explanation (`گناہوں سے بچنے کی طاقت اور نیکی کی قوت`) rather than literally. This is common in Urdu, so it was left as is.
- Previous items 1, 3 and 4 above still stand.

---

# Third Review: Morning, Evening and After-Salah Adhkar

## Arabic text

A rendering issue was reported for the sleep duas (Duas 1 and 2). Their stored text was checked codepoint by codepoint and matches Sahih al-Bukhari 6324 and 6320 letter for letter. It contains only standard Arabic letters and harakat: no Persian/Urdu look-alike letters (ی, ک, ہ), no presentation forms and no invisible characters. The same check was then run on every hadith-based entry, comparing it with the Arabic text of Bukhari, Muslim, Abu Dawud, Tirmidhi, Ibn Majah and Nasa'i. Every difference is a narrator's interjection (e.g. `أَوْ قَالَ…`), an agreed composite of two narrations, or an entry sourced from a book outside those six. No Arabic text needed correcting.

Vowel marks that look shifted or misplaced in an app come from how the text is rendered, not from the data. Use a font with full Arabic mark positioning (Amiri, Noto Naskh Arabic, Scheherazade New), and don't apply `letterSpacing` to Arabic text.

## Morning, evening and after-salah lists

Before this review, `morning_evening` was one mixed list of six entries, and `after_prayer` had six. An app showing "Morning", "Evening" and "After Salah" screens therefore showed nearly the same short list everywhere. These are now three complete, separate categories, each in recitation order (new `order` field):

| Category | Entries | Main sources |
|---|---|---|
| `after_prayer` | 15 | Muslim 591, 593, 594, 597, 709; Bukhari 844, 2822; Abu Dawud 1522, 1523; Tirmidhi 2903, 3474; Ibn Majah 925; an-Nasa'i al-Kubra 9928 |
| `morning` | 16 | Muslim 2692, 2723, 2726; Bukhari 3293, 6306; Abu Dawud 5067, 5068, 5074, 5077, 5082, 5088, 5090; Tirmidhi 3389, 3392, 3529, 3575; Ahmad 15367 |
| `evening` | 17 | As morning, with the evening wording (`أَمْسَيْنَا`, `هَٰذِهِ اللَّيْلَةِ`), plus Bukhari 5009 (last two verses of al-Baqarah) and Tirmidhi 3604 (A'udhu bi kalimatillah) |

Changes to existing entries:

| Entry | Change |
|---|---|
| Adhkar 18, 22, 23, 24, 26 | `morning_evening` → `morning`. Each now has an evening twin with its own id |
| Adhkar 25 | `morning_evening` → `evening` (Tirmidhi 3604 says "in the evening") |
| Adhkar 26 | Held only the first sentence of Abu Dawud 5074. It now has the full dua (well-being, covering faults, protection from all six sides) |
| Adhkar 1–3, 27–29 | Counts now say "after every obligatory prayer" and give the virtue where reported |

The texts were checked against the Arabic of the six books above, and the Quran passages (2:255, 2:285–286, 112–114) against the Tanzil text. Narrations with a disputed grading are kept but marked as such: Adhkar 22 (Abu Dawud 5081) and Adhkar 37 (Tirmidhi 3474). Three references come from books that weren't available to check online: Ayat al-Kursi in the morning and evening (an-Nasa'i al-Kubra 10730, Ibn Hibban 784, al-Hakim 2072), *Ya Hayyu ya Qayyum* (al-Hakim 1/545) and *Asbahna 'ala fitratil-Islam* (Ahmad 15367). The wording follows Hisn al-Muslim. Confirm the numbers against your edition.
