# Iranian Media Database 🇮🇷🎬

**A free, open dataset of Iranian movies and TV series** — Persian titles, release years, directors, cast, genres, ratings and short synopses, curated from public catalogs. Ready to use in apps, websites and research.

**دیتابیس آزاد فیلم و سریال ایرانی** — نام فیلم‌ها و سریال‌ها، سال تولید، کارگردان، بازیگران، ژانر، امتیاز و توضیح کوتاه، گردآوری‌شده از کاتالوگ‌های عمومی. آماده استفاده در برنامه‌ها، وب‌سایت‌ها و پژوهش.

⭐ If this dataset helps your project, please **star the repo** — it helps others find it!

## Current counts · تعداد فعلی

_Last updated: 2026-12-22 · آخرین به‌روزرسانی: ۱ دی ۱۴۰۵_

- **Catalog archive (`catalog-archive.json`): 4,098 titles** — 2,479 films and 1,619 series.
- **Iranian films in the catalog: 1,943 titles**, of which **494 have a Persian synopsis** so far (synopses are being added in batches).
- **Ratings (`rating`, out of 10): 172 titles** so far in the catalog and light index (ratings are being added in batches).
- **Curated archive (`iranian-media-archive.json`): 149 titles** — 100 films and 49 series, with directors, cast and descriptions.

- **آرشیو کاتالوگ (`catalog-archive.json`): ۴٬۰۹۸ عنوان** — ۲٬۴۷۹ فیلم و ۱٬۶۱۹ سریال.
- **فیلم‌های ایرانی کاتالوگ: ۱٬۹۴۳ عنوان** که تا امروز **۴۹۴ عنوان خلاصهٔ فارسی** دارند (خلاصه‌ها دسته‌دسته در حال تکمیل‌اند).
- **امتیاز (`rating`، از ۱۰): تا امروز ۱۷۲ عنوان** در کاتالوگ و فهرست سبک امتیاز دارند (امتیازها دسته‌دسته در حال تکمیل‌اند).
- **آرشیو منتخب (`iranian-media-archive.json`): ۱۴۹ عنوان** — ۱۰۰ فیلم و ۴۹ سریال، همراه با کارگردان، بازیگران و توضیح.

## What's inside

| File | Description |
|---|---|
| `catalog-archive.json` | Full catalog (JSON): 4,098 titles (2,479 films, 1,619 series) |
| `catalog-archive.csv` | Same catalog as CSV (UTF-8) |
| `catalog-index.json` | Light index for apps: slug, type, titles, categories, year, synopsis, rating |
| `iranian-media-archive.json` | Curated dataset (JSON): 149 Iranian films & series (100 films, 49 series) |
| `iranian-media-archive.csv` | Same dataset as CSV (UTF-8) |
| `catalog-metadata.json` | Raw catalog metadata |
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
