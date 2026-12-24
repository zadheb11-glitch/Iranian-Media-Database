# Iranian Media Database 🇮🇷🎬

**A free, open dataset of Iranian movies and TV series** — Persian titles, release years, directors, cast, genres, ratings and short synopses, curated from public catalogs. Ready to use in apps, websites and research.

**دیتابیس آزاد فیلم و سریال ایرانی** — نام فیلم‌ها و سریال‌ها، سال تولید، کارگردان، بازیگران، ژانر، امتیاز و توضیح کوتاه، گردآوری‌شده از کاتالوگ‌های عمومی. آماده استفاده در برنامه‌ها، وب‌سایت‌ها و پژوهش.

⭐ If this dataset helps your project, please **star the repo** — it helps others find it!

## Current counts · تعداد فعلی

_Last updated: 2026-12-23 · آخرین به‌روزرسانی: ۲ دی ۱۴۰۵_

- **Catalog archive (`catalog-archive.json`): 4,102 titles** — 2,480 films and 1,622 series.
- **Iranian films in the catalog: 1,944 titles**, of which **988 have a Persian synopsis** so far (synopses are being added in batches). **Persian synopses in the whole catalog: 1,120 titles**; no English synopses remain.
- **Ratings (`rating`, out of 10): 335 titles** so far in the catalog and light index — **196 Iranian films**, **11 Iranian series** and **132 Turkish series** (a few titles carry two categories; ratings are added in batches, newest titles first).
- **Title logos (`logo_url`): 193 titles** so far in the catalog and light index — 186 downloaded logo files in `logos/` (see `logos-index.json`) plus 7 linked logos (logos are being added in batches, newest titles first).
- **Curated archive (`iranian-media-archive.json`): 149 titles** — 100 films and 49 series, with directors, cast and descriptions.

- **آرشیو کاتالوگ (`catalog-archive.json`): ۴٬۱۰۲ عنوان** — ۲٬۴۸۰ فیلم و ۱٬۶۲۲ سریال.
- **فیلم‌های ایرانی کاتالوگ: ۱٬۹۴۴ عنوان** که تا امروز **۹۸۸ عنوان خلاصهٔ فارسی** دارند (خلاصه‌ها دسته‌دسته در حال تکمیل‌اند). **خلاصهٔ فارسی در کل کاتالوگ: ۱٬۱۲۰ عنوان**؛ خلاصهٔ انگلیسی باقی نمانده است.
- **امتیاز (`rating`، از ۱۰): تا امروز ۳۳۵ عنوان** در کاتالوگ و فهرست سبک امتیاز دارند — **۱۹۶ فیلم ایرانی**، **۱۱ سریال ایرانی** و **۱۳۲ سریال ترکی** (چند عنوان دو دسته دارند؛ امتیازها دسته‌دسته و با اولویت عنوان‌های جدیدتر تکمیل می‌شوند).
- **لوگوی عنوان (`logo_url`): تا امروز ۱۹۳ عنوان** در کاتالوگ و فهرست سبک لوگو دارند — ۱۸۶ فایل لوگوی دانلودشده در `logos/` (فهرست در `logos-index.json`) و ۷ لوگوی لینکی (لوگوها دسته‌دسته و با اولویت عنوان‌های جدیدتر تکمیل می‌شوند).
- **آرشیو منتخب (`iranian-media-archive.json`): ۱۴۹ عنوان** — ۱۰۰ فیلم و ۴۹ سریال، همراه با کارگردان، بازیگران و توضیح.

## What's inside

| File | Description |
|---|---|
| `catalog-archive.json` | Full catalog (JSON): 4,102 titles (2,479 films, 1,619 series) |
| `catalog-archive.csv` | Same catalog as CSV (UTF-8) |
| `catalog-index.json` | Light index for apps: slug, type, titles, categories, year, synopsis, rating, logo_url |
| `iranian-media-archive.json` | Curated dataset (JSON): 149 Iranian films & series (100 films, 49 series) |
| `iranian-media-archive.csv` | Same dataset as CSV (UTF-8) |
| `catalog-metadata.json` | Raw catalog metadata |
| `logos/` | Downloaded title logo images |
| `logos-index.json` | Index of downloaded title logos |
| `movies/`, `series/`, `people/`, `genres/`, `schemas/` | Structured data folders |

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
