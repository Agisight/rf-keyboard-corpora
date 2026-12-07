# Crimean Tatar (`crh`) — vendor `AnaYurt`

Data for the Crimean Tatar language contributed by the **Ana-Yurt / Qırım.Online**
Crimean Tatar language project. Contact: `support@ay.mw`. License: MIT.

Crimean Tatar is a Turkic language. Its **primary modern script is Latin**; a
Russian-based **Cyrillic** script is also in wide use. This folder provides data
for **both** scripts. The Cyrillic character frequencies feed this project's
Cyrillic long-press pipeline; the Latin data and layout are included alongside
because Latin is the main everyday script for the language.

## raw/
- `crh_mono_13M.txt` — source pointer and corpus description. Frequencies below
  are derived from the project's word-frequency corpus:
  **13,156,230** Cyrillic letter tokens and **12,101,448** Latin letter tokens.

## frequencies/
- `crh_monocorpus_freq.csv` — **Cyrillic** character frequencies (pipeline input).
  The digraphs **ГЪ, КЪ, НЪ, ДЖ** are counted as single units (КЪ ≈ 2.6 %,
  НЪ ≈ 1.3 %, ГЪ ≈ 1.1 %, ДЖ ≈ 0.7 %).
- `crh_latin_freq.csv` — **Latin** character frequencies (supplementary; the
  Crimean-Tatar-specific letters ı ≈ 5.5 %, q ≈ 2.8 %, ş ≈ 1.6 %, ü ≈ 1.4 %,
  ñ ≈ 1.4 %, ğ ≈ 1.1 %, ç ≈ 1.0 %, ö ≈ 0.7 %, â ≈ 0.2 %).

## keyboard/
- `crh_latin_key_default.json` — **Latin** layout, 11/11/9 (primary script).
  Every Crimean Tatar letter is on the face: `q e r t y u ı o p ğ ü /
  a s d f g h j k l ş i / z ñ c v b n m ö ç`. `w` and `x` are not in the
  alphabet (long-press on `q` and `z`).
- `crh_key_default.json` — **Cyrillic** layout, with dedicated **гъ / къ / нъ / дж**
  digraph keys at the row ends (one tap types both characters). Rare Russian
  letters ё / щ / ъ move to long-press (ё on е, щ on ш, ъ on ь); all other
  Russian letters stay primary, so no fourth letter row is needed.

## mapping/
- `crh_key_mapping.json` — for the extended-Russian keyboard goal: the four
  Crimean Tatar Cyrillic digraphs mapped onto their nearest Russian base keys
  (Г→Гъ, К→Къ, Н→Нъ, Д→Дж). Crimean Tatar Cyrillic adds no single letters beyond
  the Russian set, only these digraphs.

## stats/
- `crh_population.csv` — speaker statistics with sources (Ethnologue; ru.wikipedia;
  Rosstat 2020). Crimean Tatar speakers live mainly in Crimea and in a large
  diaspora (Uzbekistan, Türkiye, Romania, mainland Ukraine and elsewhere).

## metadata.json
Vendor, source, date, contact, license and corpus sizes.

---

The keyboard layouts here match the shipping **Qalem** Crimean Tatar keyboard
(App Store / Google Play). Native-speaker-verified translations of the system
key captions (space, return, search, etc.) can be added on request.
