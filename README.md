# Iranian Media Database 🇮🇷🎬

**A free, open dataset of Iranian movies and TV series** — Persian titles, release years, directors, cast, genres, ratings and short synopses, based on the Filimo / Televika catalog. Ready to use in apps, websites and research.

**دیتابیس آزاد فیلم و سریال ایرانی** — نام فیلم‌ها و سریال‌ها، سال تولید، کارگردان، بازیگران، ژانر، امتیاز و توضیح کوتاه، بر اساس کاتالوگ فیلیمو و تلویکا. آماده استفاده در برنامه‌ها، وب‌سایت‌ها و پژوهش.

⭐ If this dataset helps your project, please **star the repo** — it helps others find it!

## What's inside

| File | Description |
|---|---|
| `iranian-movies-archive-filimo-televika.json` | Main dataset (JSON): 124+ Iranian films & series |
| `iranian-movies-archive-filimo-televika.csv` | Same dataset as CSV (UTF-8) |
| `televika-metadata.json` | Raw Televika catalog metadata |
| `movies/`, `series/`, `people/`, `genres/`, `schemas/` | Structured data folders |

## Fields

Each title includes: `title_fa`, `title_en`, `type` (film/series), `year_shamsi`, `year_miladi`, `director`, `actors`, `genre`, `description_fa`, `platforms` (filimo/televika), `rating`, `duration`, `producer`.

## Example

```json
{
  "title_fa": "مطرب",
  "title_en": "Motreb",
  "type": "film",
  "year_shamsi": 1398,
  "director": "مصطفی کیایی",
  "platforms": ["televika"]
}
```

## Use cases

- Iranian movie / series apps (Android TV, mobile, web)
- Persian cinema research and data analysis
- Recommendation systems for Iranian content
- Learning datasets for Persian NLP

## Contributing

Found a missing title or a wrong year/cast? Open an issue or send a pull request. Newer Filimo/Televika titles and older classics are both welcome.

## Keywords

Iranian movies dataset · Persian film database · Iranian TV series · Filimo · Televika · سینمای ایران · فیلم ایرانی · سریال ایرانی · دیتابیس فیلم
