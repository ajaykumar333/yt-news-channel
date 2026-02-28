# 📺 YouTube News Bot — Phase 1

> **Fully autonomous YouTube news channel pipeline** — built in Python + Django.
> This repo contains **Phase 1 only**: Data Ingestion & Deduplication.

---

## 🗂️ Project Structure

```
youtube_news_bot/
│
├── manage.py                          # Django entry point
├── requirements.txt                   # Python dependencies
├── .env                               # Your secrets (never commit!)
├── .gitignore
├── README.md
│
├── youtube_news_bot/                  # Django project package
│   ├── settings.py                    # All config lives here (RSS feeds, paths, etc.)
│   ├── urls.py                        # Root URL routing
│   └── wsgi.py
│
└── news_ingest/                       # Phase 1 Django app
    ├── phases/
    │   └── phase1_ingest.py           # ⭐ Pure-logic: hashing, feed parsing, dedup
    ├── templates/news_ingest/
    │   ├── dashboard.html             # Visual dashboard (see all fresh stories)
    │   └── story_detail.html          # Individual story view
    ├── management/commands/
    │   └── run_ingest.py              # CLI: python manage.py run_ingest
    ├── models.py                      # SeenStory + FreshStory DB tables
    ├── services.py                    # Django ORM bridge (calls phase1_ingest.py)
    ├── views.py                       # HTTP layer (dashboard, trigger, reset)
    ├── urls.py                        # App-level URL routing
    └── admin.py                       # Django Admin config
```

---

## ⚡ Quickstart (5 steps)

### 1. Clone & create virtual environment
```bash
git clone <your-repo-url>
cd youtube_news_bot

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up environment variables
```bash
# The .env file is already included as a template.
# For Phase 1 you don't need to change anything.
# Just make sure .env exists in the project root.
```

### 4. Run Django migrations
```bash
python manage.py migrate
```

### 5. Start the dev server
```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000** in your browser. You'll see the dashboard.

---

## 🖥️ Using the Dashboard

| Action | How |
|---|---|
| **Run ingest** | Click "▶ Run Ingest Now" button |
| **View stories** | All fresh stories appear as cards |
| **View full article** | Click "Full Article ↗" on any card |
| **Reset dedup DB** | Click "🗑 Reset (Debug)" — wipes seen hashes so you can re-test |
| **Django Admin** | http://127.0.0.1:8000/admin/ |

---

## 💻 Using the CLI (for automation)

```bash
# Basic run
python manage.py run_ingest

# Limit to 5 stories per feed
python manage.py run_ingest --max 5

# Wipe seen hashes first (force re-ingest everything — debug only)
python manage.py run_ingest --reset

# Output as JSON (pipe to other scripts)
python manage.py run_ingest --json
```

**Expected output (first run):**
```
============================================================
  PHASE 1: DATA INGESTION & DEDUPLICATION
============================================================

📡 Raw stories fetched:  38
✅ Fresh (unique) stories: 38
💾 Total in SeenStory DB: 38

Fresh stories ready for Phase 2:

  01. [Reuters] Fed raises interest rates by 25 basis points
       🔗 https://reuters.com/...

  02. [TechCrunch] OpenAI releases GPT-5 with...
       ...
```

**Second run (dedup working):**
```
✅ Fresh (unique) stories: 0
No new stories found — all were duplicates or feeds failed.
```

---

## 🏗️ Architecture: How Phase 1 Works

```
RSS Feeds (Reuters, AP, TechCrunch, BBC)
        │
        ▼
feedparser.parse(url)          ← phases/phase1_ingest.py
        │
        ▼
hash_headline(title)           ← SHA-256 of normalised headline
        │
        ▼
filter_new_stories()           ← compare against seen_hashes set
        │
        ├── DUPLICATE?  →  skip silently
        │
        └── FRESH?  ──────────────────────────────┐
                                                   ▼
                                     SeenStory.objects.bulk_create()
                                     (permanent record — never process again)
                                                   │
                                                   ▼
                                     FreshStory.objects.bulk_create()
                                     (staging table — Phase 2 reads from here)
                                                   │
                                                   ▼
                                         Dashboard / CLI output
```

---

## 🗄️ Database Tables

### `SeenStory` — permanent deduplication log
| Column | Type | Description |
|---|---|---|
| hash | TEXT (PK) | SHA-256 of normalised headline |
| headline | TEXT | Original headline text |
| source | TEXT | Feed name (e.g. "Reuters") |
| seen_at | DATETIME | When it was first seen |

### `FreshStory` — Phase 2 staging area
| Column | Type | Description |
|---|---|---|
| id | INT (PK) | Auto-increment |
| title | TEXT | Headline |
| summary | TEXT | Article description |
| url | URL | Link to full article |
| published | TEXT | Raw publish date from feed |
| source | TEXT | Feed name |
| ingested_at | DATETIME | When ingested this run |

> **Note:** FreshStory is cleared and repopulated on every ingest run.
> SeenStory grows permanently — it's your dedup memory.

---

## ⏰ Scheduling (Daily Automation)

### Linux/Mac (Cron)
```bash
# Run every day at 6:00 AM
crontab -e

# Add this line:
0 6 * * * /path/to/venv/bin/python /path/to/youtube_news_bot/manage.py run_ingest >> /path/to/logs/cron.log 2>&1
```

### Windows (Task Scheduler)
```
Action: Start a Program
Program: C:\path\to\venv\Scripts\python.exe
Arguments: manage.py run_ingest
Start in: C:\path\to\youtube_news_bot\
```

---

## 🔜 Next Phases

| Phase | Description | Status |
|---|---|---|
| **Phase 1** | Data Ingestion & Deduplication | ✅ This repo |
| **Phase 2** | AI Curation & Scriptwriting (Gemini) | 🔜 Next |
| **Phase 3** | Audio Generation (Edge-TTS + pydub) | 🔜 |
| **Phase 4** | Visual Asset Sourcing (Pexels API) | 🔜 |
| **Phase 5** | Video Assembly (MoviePy + Whisper) | 🔜 |
| **Phase 6** | Thumbnail Generation (Pillow) | 🔜 |
| **Phase 7** | YouTube Upload + SEO (Data API v3) | 🔜 |
| **Phase 8** | Scheduling & Error Handling | 🔜 |

---

## 🐛 Troubleshooting

**"feedparser returns 0 stories"**
→ The RSS URLs may have changed. Check the feeds in `settings.py` → `RSS_FEEDS`.

**"All stories are duplicates on first run"**
→ Run `python manage.py run_ingest --reset` to wipe the seen-hash DB.

**"Module not found" errors**
→ Make sure your virtual environment is activated: `source venv/bin/activate`

**"OperationalError: no such table"**
→ You forgot to run migrations: `python manage.py migrate`
