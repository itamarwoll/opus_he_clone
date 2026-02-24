# opus_he_clone
a long to short content ai editor

# 🎬 ClipHebrew — Vibe Coding Prompt (Final Version)

## For: Claude Code Desktop + Agent Teams | Mac M3 Pro | Personal MVP

---

## 🎯 What to Build

**ClipHebrew** — a local, AI-powered tool that takes long-form videos (YouTube or local files) and automatically generates short, viral-ready clips with **world-class Hebrew subtitle support**.

- **Personal use only** — runs locally on Mac M3 Pro
- **Frontend**: Streamlit (Python-only, no React/TypeScript needed)
- **Backend**: Python 3.11 + FastAPI
- **No Electron, no Docker** — simple `python` commands to run
- **Hebrew-first** — all UI, subtitles, and AI analysis in Hebrew

---

## 🤖 Agent Teams Setup

Use Claude Code Agent Teams to build this project in parallel. Enable with:
```
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

### Team Structure

**Lead Agent (Opus)** — Architect & Coordinator
- Plans the overall architecture
- Reviews code from all teammates
- Resolves conflicts between modules
- Makes design decisions

**Teammate 1: Backend Engineer (Sonnet)**
- FastAPI server, API routes, database
- yt-dlp integration for YouTube downloads
- faster-whisper + ivrit-ai transcription engine
- Claude API integration for clip analysis
- FFmpeg video cutting pipeline

**Teammate 2: Frontend Engineer (Sonnet)**
- Streamlit UI with full RTL Hebrew support
- Video upload & YouTube URL input
- Real-time processing progress display
- Clip preview & selection interface
- Subtitle style editor
- Export panel with platform presets

**Teammate 3: Subtitle Engine (Sonnet)**
- ASS subtitle generation with RTL Hebrew
- Word-by-word karaoke animation (right-to-left)
- Font embedding (Heebo Bold, Noto Sans Hebrew)
- FFmpeg burn-in pipeline
- BiDi text handling (mixed Hebrew-English)
- Smart line-breaking for Hebrew

**Teammate 4: QA Tester (Sonnet)**
- Writes and runs tests for every module
- Tests Hebrew text edge cases (nikud, mixed bidi, punctuation)
- Tests FFmpeg pipeline with real video files
- Tests subtitle rendering with various Hebrew strings
- Validates export format compatibility (TikTok/Shorts/Reels)
- Reports bugs to Lead for assignment to the right teammate
- Runs integration tests: full pipeline from URL to final clip

### Prompt to Create the Team:
```
Create an agent team with 4 teammates using Sonnet for each:

1. "Backend" — builds the FastAPI server, yt-dlp, faster-whisper transcription, 
   Claude API clip analysis, and FFmpeg cutting. Works in /server directory.

2. "Frontend" — builds the Streamlit UI with RTL Hebrew support, video upload, 
   clip preview, subtitle editor, and export panel. Works in /app directory.

3. "Subtitles" — builds the ASS subtitle engine with RTL Hebrew, karaoke animation, 
   font embedding, and FFmpeg burn-in. Works in /server/services/subtitles.py 
   and /server/utils/hebrew.py.

4. "QA" — writes pytest tests for all modules, tests Hebrew edge cases, 
   runs integration tests, and validates exports. Works in /tests directory.
   Require plan approval before QA makes any changes.

All teammates must follow the rules in CLAUDE.md.
```

---

## 📐 Architecture

### Tech Stack

```
┌─────────────────────────────────────────────────────┐
│                   FRONTEND                           │
│  Streamlit (Python)                                  │
│  RTL Hebrew layout                                   │
│  Dark theme                                          │
└───────────────────────┬─────────────────────────────┘
                        │ Internal Python calls
┌───────────────────────▼─────────────────────────────┐
│                   BACKEND                            │
│  Python 3.11 + FastAPI (API server)                  │
│  SQLite (local DB)                                   │
│  Background tasks via asyncio                        │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│              AI / PROCESSING PIPELINE                │
│                                                      │
│  1. yt-dlp — YouTube download                        │
│  2. FFmpeg — Audio extraction + video manipulation    │
│  3. faster-whisper + ivrit-ai — Hebrew transcription  │
│  4. Claude API (Sonnet 4.6) — Clip analysis          │
│  5. FFmpeg + libass — Hebrew subtitle burn-in (ASS)   │
└─────────────────────────────────────────────────────┘
```

### Project Structure

```
clipHebrew/
├── CLAUDE.md                    # Project rules (CRITICAL — read first!)
├── requirements.txt             # All Python dependencies
├── .env                         # API keys
├── setup.sh                     # One-command setup script
│
├── app/                         # Streamlit frontend
│   ├── main.py                  # Entry point: streamlit run app/main.py
│   ├── pages/
│   │   ├── 01_upload.py         # Video upload / YouTube URL
│   │   ├── 02_process.py        # Processing progress
│   │   ├── 03_clips.py          # Clip selection & editing
│   │   └── 04_export.py         # Export & download
│   ├── components/
│   │   ├── video_player.py      # Video preview component
│   │   ├── clip_card.py         # Clip card with viral score
│   │   ├── subtitle_editor.py   # Hebrew subtitle style editor
│   │   └── rtl_helpers.py       # RTL CSS and layout helpers
│   └── styles/
│       └── rtl.css              # RTL-first custom CSS
│
├── server/                      # Backend
│   ├── main.py                  # FastAPI app
│   ├── api/
│   │   ├── routes/
│   │   │   ├── videos.py        # Upload & YouTube download endpoints
│   │   │   ├── clips.py         # Clip generation & management
│   │   │   └── export.py        # Export & render
│   │   └── websocket.py         # Real-time progress (optional)
│   │
│   ├── core/
│   │   ├── config.py            # Settings from .env
│   │   └── database.py          # SQLite with SQLAlchemy
│   │
│   ├── services/
│   │   ├── downloader.py        # yt-dlp integration
│   │   ├── transcriber.py       # faster-whisper + ivrit-ai
│   │   ├── analyzer.py          # Claude API clip selection
│   │   ├── clipper.py           # FFmpeg video cutting
│   │   ├── subtitles.py         # Hebrew ASS subtitle engine
│   │   └── renderer.py          # Final video composition
│   │
│   ├── models/
│   │   ├── video.py             # Video SQLAlchemy model
│   │   ├── clip.py              # Clip model
│   │   └── subtitle.py          # Subtitle style model
│   │
│   └── utils/
│       ├── hebrew.py            # Hebrew text utilities (RTL, bidi, nikud)
│       └── ffmpeg_helpers.py    # FFmpeg command builders
│
├── fonts/                       # Hebrew fonts (EMBEDDED — never rely on system)
│   ├── Heebo-Bold.ttf
│   ├── Heebo-Regular.ttf
│   ├── NotoSansHebrew-Bold.ttf
│   └── Rubik-Bold.ttf
│
├── tests/                       # QA teammate works here
│   ├── test_transcriber.py      # Hebrew transcription tests
│   ├── test_subtitles.py        # ASS generation + RTL tests
│   ├── test_analyzer.py         # Clip analysis tests
│   ├── test_clipper.py          # FFmpeg cutting tests
│   ├── test_hebrew.py           # Hebrew text utility tests
│   ├── test_integration.py      # Full pipeline integration test
│   └── fixtures/
│       ├── sample_hebrew.txt    # Test Hebrew strings (bidi, nikud, etc.)
│       └── sample_transcript.json
│
├── data/                        # Runtime data (gitignored)
│   ├── videos/                  # Downloaded/uploaded videos
│   ├── clips/                   # Generated clips
│   └── exports/                 # Final exported videos
│
└── scripts/
    ├── setup.sh                 # Install all dependencies
    └── download-models.sh       # Download ivrit-ai Whisper model
```

---

## 🔄 Core Pipeline — 6 Steps

### Step 1: Video Ingestion
```
Input: YouTube URL or local video file
↓
yt-dlp downloads best quality (up to 1080p)
↓
Store in /data/videos/{id}/original.mp4
↓
Extract metadata: duration, resolution, fps
```

### Step 2: Audio Extraction & Hebrew Transcription
```
FFmpeg extracts audio → WAV 16kHz mono
↓
faster-whisper with ivrit-ai/whisper-large-v3 model
  - MUST set language="he" explicitly
  - MUST set word_timestamps=True
  - Device: "cpu" (M3 Pro — see Mac section below)
↓
Output: Full transcript JSON with per-word timing
```

**CRITICAL — ivrit-ai model setup:**
```python
from faster_whisper import WhisperModel

model = WhisperModel(
    "ivrit-ai/whisper-large-v3",
    device="cpu",           # M3 Pro — use CPU via Rosetta
    compute_type="int8",    # Best for CPU performance
    cpu_threads=8           # M3 Pro has 12 cores, use 8
)

segments, info = model.transcribe(
    audio_path,
    language="he",           # ALWAYS force Hebrew — NEVER auto-detect
    word_timestamps=True,    # Required for subtitle timing
    vad_filter=True,         # Remove silence
    vad_parameters=dict(
        min_silence_duration_ms=500
    )
)
```

### Step 3: AI Content Analysis & Clip Selection
```
Full transcript + timestamps → Claude API (Sonnet 4.6)
↓
Hebrew system prompt analyzes for:
  - Emotional peaks & dramatic moments
  - Complete Hebrew sentences (never cut mid-sentence)
  - Hook potential (opening 3 seconds)
  - Viral potential score (1-100)
↓
Output: JSON array of clip suggestions
```

**AI Prompt for clip analysis:**
```python
CLIP_ANALYSIS_PROMPT = """
אתה מומחה לתוכן ויראלי בעברית. קיבלת תמליל של סרטון עם חותמות זמן.

המשימה שלך: זהה 3-8 קטעים שיכולים להפוך לסרטונים קצרים ויראליים.

כללים:
1. כל קליפ חייב להיות 15-60 שניות
2. לעולם אל תחתוך באמצע משפט בעברית
3. כל קליפ חייב להתחיל עם "הוק" — משפט פתיחה שמושך תשומת לב
4. כל קליפ חייב להסתיים בנקודה טבעית — לא באמצע רעיון
5. העדף רגעים רגשיים, הומוריסטיים, או תובנות חדות
6. שים לב לאינטונציה — מילים מודגשות מעידות על רגעים חשובים

פורמט תשובה (JSON בלבד):
{
  "clips": [
    {
      "start_time": 45.2,
      "end_time": 78.5,
      "title_he": "כותרת בעברית",
      "hook": "המשפט הפותח שמושך",
      "viral_score": 85,
      "category": "informative",
      "why": "הסבר קצר למה הקטע הזה ויראלי"
    }
  ]
}
"""
```

### Step 4: Video Clipping
```
For each selected clip:
↓
FFmpeg cuts at exact timestamps
  - Add 0.5s before start, 0.3s after end (padding)
  - Re-encode to vertical 9:16 (1080x1920)
  - Smart crop: face detection → center on speaker
  - If no face → center crop
↓
Output: Individual clip files
```

### Step 5: Hebrew Subtitle Generation & Burn-in
```
Per-clip transcript → Hebrew ASS subtitle engine
↓
Generate ASS format:
  - RTL text direction (Encoding=177)
  - Hebrew font: Heebo Bold
  - Word-by-word karaoke highlight (RIGHT-TO-LEFT)
  - Max 2 lines, ~15 chars per line
  - Bottom-center with outline + shadow
  - Smart Hebrew line-breaking
↓
Burn subtitles into video: FFmpeg + libass
```

**CRITICAL — ASS Style for Hebrew:**
```python
HEBREW_ASS_HEADER = """[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920
WrapStyle: 0

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Hebrew,Heebo Bold,72,&H00FFFFFF,&H000000FF,&H00000000,&H80000000,1,0,0,0,100,100,0,0,1,3,2,2,50,50,120,177
Style: HebrewHighlight,Heebo Bold,72,&H0000FFFF,&H000000FF,&H00000000,&H80000000,1,0,0,0,100,100,0,0,1,3,2,2,50,50,120,177

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
"""

# Key settings explained:
# Encoding=177     → Hebrew codepage (CRITICAL for RTL)
# Alignment=2      → Bottom center
# WrapStyle=0      → Smart wrapping
# Outline=3        → Thick outline for readability
# Shadow=2         → Drop shadow
# Fontsize=72      → Large for mobile viewing
# PrimaryColour=&H00FFFFFF → White text
# HebrewHighlight  → Yellow for karaoke word highlighting
```

**FFmpeg burn-in command:**
```python
def burn_subtitles(video_path, ass_path, output_path, font_dir):
    """Burn ASS subtitles into video using libass."""
    cmd = [
        "ffmpeg", "-i", video_path,
        "-vf", f"ass={ass_path}:fontsdir={font_dir}",
        "-c:v", "libx264",
        "-preset", "slow",
        "-crf", "18",
        "-pix_fmt", "yuv420p",
        "-c:a", "aac", "-b:a", "128k", "-ar", "44100",
        "-movflags", "+faststart",
        output_path
    ]
    subprocess.run(cmd, check=True)
```

### Step 6: Export
```
Export presets:
  - TikTok:    9:16, 1080x1920, H.264, max 60s
  - Shorts:    9:16, 1080x1920, H.264, max 60s
  - Reels:     9:16, 1080x1920, H.264, max 90s
  - Custom:    User-defined resolution
↓
Batch export all selected clips
```

---

## 🍎 Mac M3 Pro — Setup & Optimization

### System Dependencies
```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Required packages
brew install ffmpeg python@3.11

# FFmpeg on M3 Pro already includes:
# - libx264, libx265, libass (for subtitle burn-in)
# - VideoToolbox hardware acceleration
```

### Python Environment
```bash
# Create virtual environment
python3.11 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt
```
# Backend
fastapi==0.115.*
uvicorn[standard]==0.34.*
sqlalchemy==2.0.*
aiofiles==24.*
python-multipart==0.0.*

# AI / Transcription
faster-whisper==1.1.*
anthropic==0.43.*

# Video Processing
yt-dlp==2024.*

# Frontend
streamlit==1.41.*

# Utilities
python-dotenv==1.0.*
pydantic==2.10.*
pydantic-settings==2.7.*

# Testing
pytest==8.*
pytest-asyncio==0.24.*
```

### Download ivrit-ai Model (first-time only)
```bash
# This downloads ~3GB model on first run
python -c "
from faster_whisper import WhisperModel
print('Downloading ivrit-ai/whisper-large-v3...')
model = WhisperModel('ivrit-ai/whisper-large-v3', device='cpu', compute_type='int8')
print('Done! Model cached for future use.')
"
```

### M3 Pro Performance Notes
- **RAM**: M3 Pro has 18GB+ — whisper-large-v3 needs ~4GB, runs fine
- **CPU**: Use `device="cpu"` with `compute_type="int8"` for best performance
- **Cores**: Set `cpu_threads=8` (M3 Pro has 6P+6E cores)
- **GPU/Metal**: faster-whisper doesn't support Metal yet — CPU is the way
- **Expected speed**: ~1.5-2x realtime (30min video ≈ 15-20min to transcribe)
- **FFmpeg**: Use VideoToolbox for H.264 encoding acceleration:
  ```
  -c:v h264_videotoolbox -b:v 8M
  ```
  (falls back to libx264 if needed — both work)

---

## 🔤 Hebrew Requirements — NON-NEGOTIABLE

### 1. RTL Layout (Streamlit)
```python
# In app/main.py — inject RTL CSS
st.markdown("""
<style>
    .stApp { direction: rtl; }
    .stTextInput > div > div > input { direction: rtl; text-align: right; }
    .stTextArea > div > div > textarea { direction: rtl; text-align: right; }
    h1, h2, h3, p, li { direction: rtl; text-align: right; }
    /* Font */
    @import url('https://fonts.googleapis.com/css2?family=Heebo:wght@400;700&display=swap');
    * { font-family: 'Heebo', sans-serif; }
</style>
""", unsafe_allow_html=True)
```

### 2. Hebrew Transcription Rules
- Primary model: `ivrit-ai/whisper-large-v3`
- **ALWAYS** set `language="he"` — never auto-detect
- Handle nikud (ניקוד) gracefully
- Handle mixed Hebrew-English (very common in Israeli content)

### 3. Hebrew Subtitles — ASS Format ONLY
- **NEVER use SRT** — it has broken RTL support
- Use ASS format with `Encoding=177` (Hebrew codepage)
- Burn into video with FFmpeg's `libass` filter
- Embed Hebrew fonts (Heebo Bold, NotoSansHebrew)
- Karaoke animation must go **RIGHT-TO-LEFT**
- Test with: `"היי, מה נשמע? אני עובד ב-Google כ-developer"` (bidi text)
- Test with: parentheses `(כזה)`, numbers `123`, quotes `"ציטוט"`

### 4. Hebrew AI Analysis
- All prompts to Claude API MUST be in Hebrew
- Clip titles, descriptions — all in Hebrew
- Never cut clips mid-Hebrew-sentence
- Understand Israeli slang: צה"ל, ביבי, יאללה, etc.

---

## 🖥️ Streamlit UI Design

### Theme
- **Dark mode** default
- **Direction**: RTL (right-to-left)
- **Font**: Heebo (Hebrew) loaded from Google Fonts
- **Accent color**: Indigo (#6366F1)

### Pages

**Page 1: העלאה (Upload)**
- YouTube URL input field (paste & go)
- File uploader (drag & drop)
- Recent projects list from SQLite

**Page 2: עיבוד (Processing)**
- Progress bar with step labels:
  - ⬇️ מוריד → 🎤 מתמלל → 🧠 מנתח → ✅ מוכן
- Live transcript preview as it generates
- Estimated time remaining

**Page 3: קליפים (Clips)**
- Video player (st.video)
- AI-suggested clips as expandable cards:
  - Title (Hebrew), viral score badge, duration
  - Play preview button
  - Adjust start/end with number inputs
  - Subtitle style editor:
    - Font picker (Heebo Bold / Rubik Bold / Noto)
    - Color picker (text, outline, shadow)
    - Size slider
    - Position (top/center/bottom)
- Select/deselect clips for export

**Page 4: ייצוא (Export)**
- Platform presets: TikTok / YouTube Shorts / Instagram Reels
- "Export All Selected" button
- Progress bar during rendering
- Download buttons for each clip when ready

---

## 🧪 QA Teammate — Test Requirements

### Hebrew Text Edge Cases (test_hebrew.py)
```python
HEBREW_TEST_STRINGS = [
    "שלום עולם",                              # Basic Hebrew
    "היי, מה נשמע? אני עובד ב-Google",        # Mixed bidi
    'הוא אמר "וואו" ואז הלך',                 # Quotes in Hebrew
    "מספר: 123,456 ש״ח",                      # Numbers + abbreviation
    "צה\"ל פעל בעזה",                          # Acronym with gershayim
    "הַשָּׁמַיִם",                               # Nikud (vowel marks)
    "(הערה: חשוב מאוד)",                       # Parentheses in RTL
    "Step 1: קודם כל...",                      # English start, Hebrew continue
    "🎬 סרטון חדש!",                           # Emoji + Hebrew
    "www.example.com זה האתר",                 # URL in Hebrew context
]
```

### Integration Test Flow (test_integration.py)
```python
def test_full_pipeline():
    """Test complete flow: URL → download → transcribe → analyze → clip → subtitle → export"""
    # 1. Download short test video (use a known public Hebrew video)
    # 2. Transcribe — verify Hebrew text output
    # 3. Analyze — verify clips have valid timestamps
    # 4. Cut clips — verify output files exist and are valid
    # 5. Generate subtitles — verify ASS format and RTL
    # 6. Burn subtitles — verify final video plays
    # 7. Check export format (resolution, codec, duration)
```

### Subtitle Rendering Tests (test_subtitles.py)
- ASS file has correct `Encoding=177`
- Font name matches embedded font
- Line breaks don't split Hebrew words
- Karaoke timing goes right-to-left
- BiDi text renders correctly
- Output plays in VLC without errors

---

## ⚙️ Environment Variables (.env)
```env
# AI
ANTHROPIC_API_KEY=sk-ant-...

# Whisper
WHISPER_MODEL=ivrit-ai/whisper-large-v3
WHISPER_DEVICE=cpu
WHISPER_COMPUTE_TYPE=int8
WHISPER_THREADS=8

# Paths
DATA_DIR=./data
FONT_DIR=./fonts
DATABASE_URL=sqlite:///./data/clipHebrew.db

# Export defaults
DEFAULT_RESOLUTION=1080x1920
DEFAULT_CODEC=libx264
DEFAULT_CRF=18
```

---

## 🧱 Implementation Phases

### Phase 1: Core Pipeline (MVP) ← START HERE
1. Project scaffolding (directories, requirements, .env)
2. FastAPI server with health check endpoint
3. yt-dlp: download from YouTube URL → save to /data/videos/
4. faster-whisper: transcribe with ivrit-ai model → JSON with word timestamps
5. Claude API: analyze transcript → suggest 3-8 clips
6. FFmpeg: cut clips at timestamps → save to /data/clips/
7. Streamlit: basic UI — upload → process → see clips → download
8. QA: basic tests pass

### Phase 2: Hebrew Subtitles
1. ASS subtitle generator with Hebrew RTL
2. Word-by-word karaoke highlight animation
3. Font embedding + FFmpeg burn-in
4. Subtitle style editor in Streamlit
5. BiDi text handling for mixed Hebrew-English
6. QA: subtitle rendering tests pass

### Phase 3: Visual Polish
1. Smart crop (face detection → center on speaker)
2. Platform-specific export presets
3. Batch export
4. Progress bar overlay on video
5. Transitions (fade in/out)
6. QA: integration tests with real Hebrew videos

---

## 🚨 Common Pitfalls — AVOID THESE

1. **SRT instead of ASS** — SRT has broken RTL. ALWAYS use ASS for Hebrew subtitles.

2. **Auto-detecting language** — ivrit-ai model LOST language detection during fine-tuning. ALWAYS set `language="he"`.

3. **Cutting mid-sentence** — Hebrew sentence structure differs from English. AI must understand Hebrew grammar.

4. **LTR subtitle animation** — Karaoke highlight MUST animate right-to-left. Default implementations go LTR.

5. **Missing fonts** — ALWAYS embed Hebrew fonts. System fonts vary wildly. Include Heebo + Noto Sans Hebrew in /fonts/.

6. **BiDi bugs** — Israeli content constantly mixes Hebrew and English. Test with: `"אני עובד ב-Google כ-developer"`.

7. **Center-cropping vertical video** — When converting 16:9 → 9:16, use face detection to track the speaker, not center crop.

8. **Wrong FFmpeg params** — For social media compatibility:
   ```
   -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p
   -c:a aac -b:a 128k -ar 44100 -movflags +faststart
   ```

---

## 📋 CLAUDE.md — Place in Project Root

```markdown
# ClipHebrew — AI Video Clipping Tool

## What is This
Personal video clipping tool. Takes long videos → creates short viral clips with Hebrew subtitles.
Runs locally on Mac M3 Pro. Hebrew-first.

## Tech Stack
- Frontend: Streamlit (Python)
- Backend: Python 3.11 + FastAPI
- AI: faster-whisper (ivrit-ai model) + Claude API (Sonnet 4.6)
- Video: FFmpeg + libass
- DB: SQLite
- No Docker, no Node.js, no React

## How to Run
- Backend: `cd server && uvicorn main:app --reload --port 8000`
- Frontend: `streamlit run app/main.py --server.port 3000`
- Tests: `pytest tests/ -v`

## Architecture Rules
1. Everything is Python — no JavaScript, no TypeScript
2. RTL-first: all UI is right-to-left Hebrew
3. ASS format ONLY for subtitles (NEVER SRT)
4. Always use ivrit-ai/whisper-large-v3 with language="he"
5. All AI prompts are in Hebrew
6. Embed Hebrew fonts — never rely on system fonts
7. All user-facing text in Hebrew

## Coding Conventions
- Python: snake_case, type hints, async where possible
- File naming: snake_case.py
- Git: conventional commits (feat:, fix:, test:, chore:)
- Tests: pytest, fixtures in tests/fixtures/

## Key Directories
- /server/services/ — Core business logic
- /app/ — Streamlit frontend
- /fonts/ — Hebrew fonts (DO NOT DELETE)
- /data/ — Runtime data (gitignored)
- /tests/ — All tests

## Non-Negotiable Rules
1. NEVER use SRT for Hebrew — always ASS
2. NEVER auto-detect language — always set language="he"
3. NEVER cut clips mid-Hebrew-sentence
4. ALWAYS embed Hebrew fonts
5. ALWAYS test with mixed Hebrew-English text
6. ALWAYS run QA tests before marking a feature as done
```

---

## 🚀 How to Start

Open Claude Code Desktop, navigate to an empty project folder, and paste:

> בנה לי את ClipHebrew לפי ה-CLAUDE.md והמפרט. צור agent team עם 4 חברי צוות (Backend, Frontend, Subtitles, QA) כולם על Sonnet. התחל עם Phase 1 — ה-MVP: שרת FastAPI, הורדת וידאו מיוטיוב, תמלול בעברית עם ivrit-ai, ניתוח קליפים עם Claude API, חיתוך עם FFmpeg, וממשק Streamlit בעברית. QA ירוץ טסטים על כל מודול.

**Hebrew first, always.** 🇮🇱
