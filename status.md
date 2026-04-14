# Mandarin Chinese Course — Project Status

**Project Path:** `\\wsl$\Ubuntu\home\practicalace\projects\mandarin`  
**Planned Netlify URL:** https://rays-mandarin.netlify.app  
**Last Updated:** April 14, 2026

---

## Site Structure

| File | Role | Status |
|------|------|--------|
| `index.html` | Homepage — card grid with 16 lesson links, progress tracker | ✅ Complete |
| `site-nav.js` | Shared JS — injects header, dark mode toggle, prev/next nav, quiz interactivity, footer | ✅ Complete |
| `styles/main.css` | CSS — red/gold Chinese-inspired theme, based on course_template + Korean-pattern index/nav styles | ✅ Complete |
| `favicon.png` | Site icon | ❌ **Needs copy:** `cp ~/projects/course_template/favicon.png ~/projects/mandarin/` |
| `favicon.ico` | Site icon (fallback) | ❌ **Needs copy:** `cp ~/projects/course_template/favicon.ico ~/projects/mandarin/` |
| `.git` | Git repo | ❌ **Needs init** |

---

## Lessons (16 total — all complete)

| # | File | Title |
|---|------|-------|
| 1 | `mandarin_pinyin_initials_tones.html` | Pinyin Initials & Tones |
| 2 | `mandarin_pinyin_finals.html` | Pinyin Finals & Combinations |
| 3 | `mandarin_characters_basics.html` | Chinese Characters Basics |
| 4 | `mandarin_greetings_essentials.html` | Greetings & Essential Phrases |
| 5 | `mandarin_numbers_time_dates.html` | Numbers, Time & Dates |
| 6 | `mandarin_family_descriptions.html` | Family & Personal Descriptions |
| 7 | `mandarin_food_dining.html` | Food & Dining |
| 8 | `mandarin_shopping_money.html` | Shopping & Money |
| 9 | `mandarin_directions_transportation.html` | Directions & Transportation |
| 10 | `mandarin_health_body.html` | Health & Body |
| 11 | `mandarin_hobbies_daily_life.html` | Hobbies & Daily Life |
| 12 | `mandarin_work_education.html` | Work & Education |
| 13 | `mandarin_technology_communication.html` | Technology & Communication |
| 14 | `mandarin_weather_seasons.html` | Weather & Seasons |
| 15 | `mandarin_emotions_relationships.html` | Emotions & Relationships |
| 16 | `mandarin_travel_culture.html` | Travel & Chinese Culture |

Each lesson includes: vocabulary tables (Chinese + Pinyin + English), grammar notes, cultural insights (blockquote callouts), practice dialogues, and interactive quizzes.

---

## Site Features

| Feature | Status |
|---------|--------|
| Light/Dark Mode Toggle | ✅ Via site-nav.js, localStorage persistence, prefers-color-scheme fallback |
| Sticky Nav Header | ✅ Injected by site-nav.js with Chinese flag emoji 🇨🇳 |
| Prev/Next Lesson Navigation | ✅ Injected by site-nav.js on all lesson pages |
| Footer with Ray's House of Fun + Contact | ✅ Injected by site-nav.js |
| Card Grid Homepage | ✅ Responsive grid with lesson cards, numbers, descriptions, topic tags |
| Progress Tracker | ✅ On index.html (static "0 / 16" — not wired to localStorage yet) |
| Interactive Quizzes | ✅ Quiz interactivity handled by site-nav.js |
| Cultural Notes | ✅ Blockquote callouts in each lesson |
| Vocabulary Tables | ✅ Comprehensive Chinese/Pinyin/English tables in every lesson |
| Practice Dialogues | ✅ In all lessons |
| Mobile Responsive | ✅ Via CSS media queries |

---

## Remaining Tasks

1. **Copy favicons from template:**
   ```bash
   cp ~/projects/course_template/favicon.png ~/projects/mandarin/
   cp ~/projects/course_template/favicon.ico ~/projects/mandarin/
   ```

2. **Initialize git repo and first commit:**
   ```bash
   cd ~/projects/mandarin
   git init
   git add .
   git commit -m "Initial commit: 16-lesson Mandarin Chinese course"
   ```

3. **Deploy to Netlify:**
   - Create new site on Netlify
   - Set custom domain: `rays-mandarin.netlify.app`
   - Connect to git repo or drag-and-drop deploy

4. **Update rayhome files** (index.html, updates.html, search.html, status.md):
   - Add "Mandarin Chinese Course" link in Language Topics section
   - Add Mandarin entry to SITES array in updates.html
   - Add Mandarin entry to INDEX array in search.html with keyword tags
   - Update status.md with new site count and Recent Changes entry

---

## Future Enhancements

- Wire progress tracker on index.html to localStorage (track visited lessons)
- Add audio pronunciation hints or IPA notation
- Add more practice dialogues and exercises to later lessons
- Create a review/flashcard lesson
- Add Mermaid diagrams for grammar concepts (sentence structure, measure word usage)
- Add Chinese character stroke order animations
- Add pinyin typing practice section
- Add HSK vocabulary level indicators to vocab tables

---

## Design Decisions

- **CSS:** Based on `course_template/styles/main.css` variable system with Korean-pattern additions for index page (card grid, hero, progress tracker, site-header injection)
- **Nav pattern:** Uses `site-nav.js` (like Korean, Spanish, Kapampangan) rather than course_template's inline nav — simpler per-page HTML, single file to maintain
- **Color scheme:** Red primary (`#dc2626`) + gold accent (`#d97706`) — inspired by Chinese flag colors. Warm cream background (`#fefce8`) in light mode, warm dark (`#1c1917`) in dark mode
- **Content approach:** Each lesson has vocab tables, grammar notes, cultural insights, practice dialogues, and quizzes
- **Lesson order:** Pinyin first (lessons 1-2), then characters (lesson 3), then practical conversation topics (4-16), building from basics to advanced
- **Cultural emphasis:** Strong focus on modern Chinese digital life (WeChat, QR codes, cashless payment) alongside traditional culture

---

## WSL Path Note
- **Works:** `\\wsl$\Ubuntu\home\practicalace\projects\mandarin`
- **Does NOT work:** `\\wsl.localhost\Ubuntu\...`
