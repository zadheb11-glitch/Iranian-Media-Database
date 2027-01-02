# Iranian Media Database 🇮🇷🎬

**A free, open dataset of Iranian movies and TV series** — Persian titles, release years, directors, cast, genres, ratings, short synopses and title logos, plus a live TV channel list, curated from public catalogs. Ready to use in apps, websites and research.

**دیتابیس آزاد فیلم و سریال ایرانی** — نام فیلم‌ها و سریال‌ها، سال تولید، کارگردان، بازیگران، ژانر، امتیاز، توضیح کوتاه و لوگوی عنوان، همراه با فهرست شبکه‌های تلویزیونی زنده، گردآوری‌شده از کاتالوگ‌های عمومی. آماده استفاده در برنامه‌ها، وب‌سایت‌ها و پژوهش.

⭐ If this dataset helps your project, please **star the repo** — it helps others find it!

## Current counts · تعداد فعلی

_Last updated: 2027-01-01 · آخرین به‌روزرسانی: ۱۱ دی ۱۴۰۵_

- **Catalog archive (`catalog-archive.json`): 4,099 titles** — 2,475 films and 1,624 series.
- **Iranian films in the catalog: 1,940 titles**, of which **1,845 have a Persian synopsis** so far (synopses are being added in batches). **Persian synopses in the whole catalog: 2,448 titles**; no English synopses remain.
- **Ratings (`rating`, out of 10): 1,224 titles** so far in the catalog and light index — **541 Iranian films**, **301 Iranian series** and **371 Turkish series** (a few titles carry two categories; ratings are added in batches, newest titles first).
- **Title logos (`logo_url`): 1,108 titles** so far in the catalog and light index — 1,106 logo files are in `logos/` and active (see `logos-index.json`); 2 new logos are collected for the weekly upload and their links activate once uploaded (logos are being added in batches).
- **Live TV channels (`channels.json`, version 7): 132 active Persian channels** outside Iran, **95 with direct playback** streams (also in `channels.m3u`).
- **Curated archive (`iranian-media-archive.json`): 149 titles** — 100 films and 49 series, with directors, cast and descriptions.

- **آرشیو کاتالوگ (`catalog-archive.json`): ۴٬۰۹۹ عنوان** — ۲٬۴۷۵ فیلم و ۱٬۶۲۴ سریال.
- **فیلم‌های ایرانی کاتالوگ: ۱٬۹۴۰ عنوان** که تا امروز **۱٬۸۴۵ عنوان خلاصهٔ فارسی** دارند (خلاصه‌ها دسته‌دسته در حال تکمیل‌اند). **خلاصهٔ فارسی در کل کاتالوگ: ۲٬۴۴۸ عنوان**؛ خلاصهٔ انگلیسی باقی نمانده است.
- **امتیاز (`rating`، از ۱۰): تا امروز ۱٬۲۲۴ عنوان** در کاتالوگ و فهرست سبک امتیاز دارند — **۵۴۱ فیلم ایرانی**، **۳۰۱ سریال ایرانی** و **۳۷۱ سریال ترکی** (چند عنوان دو دسته دارند؛ امتیازها دسته‌دسته و با اولویت عنوان‌های جدیدتر تکمیل می‌شوند).
- **لوگوی عنوان (`logo_url`): تا امروز ۱٬۱۰۸ عنوان** در کاتالوگ و فهرست سبک لوگو دارند — ۱٬۱۰۶ فایل لوگو در `logos/` است و فعال‌اند (فهرست در `logos-index.json`)؛ ۲ لوگوی تازه برای آپلود هفتگی جمع شده و لینکشان بعد از آپلود فعال می‌شود (لوگوها دسته‌دسته تکمیل می‌شوند).
- **شبکه‌های تلویزیونی زنده (`channels.json`، نسخه ۷): ۱۳۲ شبکه فعال فارسی** خارج از ایران که **۹۵ شبکه پخش مستقیم** دارند (در `channels.m3u` هم هست).
- **آرشیو منتخب (`iranian-media-archive.json`): ۱۴۹ عنوان** — ۱۰۰ فیلم و ۴۹ سریال، همراه با کارگردان، بازیگران و توضیح.

## What's inside

| File | Description |
|---|---|
| `catalog-archive.json` | Full catalog (JSON): 4,099 titles (2,475 films, 1,624 series) |
| `catalog-archive.csv` | Same catalog as CSV (UTF-8) |
| `catalog-index.json` | Light index for apps: slug, type, titles, categories, year, synopsis, rating, logo_url |
| `iranian-media-archive.json` | Curated dataset (JSON): 149 Iranian films & series (100 films, 49 series) |
| `iranian-media-archive.csv` | Same dataset as CSV (UTF-8) |
| `logos/` | Downloaded title logo images |
| `logos-index.json` | Index of downloaded title logos |
| `channels.json` | Live TV channels: 132 active Persian channels outside Iran, 95 with direct playback (version 7) |
| `channels.m3u` | Same direct-playback channels as an M3U playlist (95 channels) |

## Fields

Each title includes: `title_fa`, `title_en`, `type` (film/series), `year_shamsi`, `year_miladi`, `director`, `actors`, `genre`, `description_fa`, `rating`, `duration`, `producer`.

## Example

```json
{
  "title_fa": "مطرب",
  "title_en": "Motreb",
  "type": "film",
  "year_shamsi": 1398,
  "director": "مصطفی کیایی"
}
```

## Use cases

- Iranian movie / series apps (Android TV, mobile, web)
- Persian cinema research and data analysis
- Recommendation systems for Iranian content
- Learning datasets for Persian NLP

## Contributing

Found a missing title or a wrong year/cast? Open an issue or send a pull request. Newer new titles and older classics are both welcome.

## Keywords

Iranian movies dataset · Persian film database · Iranian TV series · سینمای ایران · فیلم ایرانی · سریال ایرانی · دیتابیس فیلم
