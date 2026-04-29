# 🕷️ MediaCrawler — Hands-On Teaching Guide

> **What is MediaCrawler?**  
> An open-source Python tool for scraping public content from Chinese social media platforms: Xiaohongshu (小红书), Douyin (抖音), Kuaishou (快手), Bilibili (B站), Weibo (微博), Tieba (贴吧), and Zhihu (知乎).

---

## 🧠 How It Works (Core Concept)

MediaCrawler uses **Playwright browser automation** — instead of reverse-engineering platform APIs or encryption, it controls a real Chrome browser that's already logged in. This approach:

- ✅ Requires **no JS reverse engineering**
- ✅ Reuses your existing **login session and cookies**
- ✅ Dramatically reduces **bot detection risk**
- ✅ Works across all 7 platforms with the **same architecture**

```
Your Chrome Browser (logged in) 
        ↓  CDP Protocol (port 9222)
    Playwright
        ↓
  MediaCrawler scripts
        ↓
  Data → JSONL / CSV / SQLite / MySQL
```

---

## 📋 Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Python | >= 3.10 | Core runtime |
| `uv` | latest | Fast Python package manager |
| Node.js | >= 16.0 | Required by Playwright internals |
| Chrome | >= 144 | Browser automation target |

---

## 🚀 Step-by-Step Setup

### Step 1 — Install `uv` (Python package manager)

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify installation
uv --version
```

> 💡 **Teaching note:** `uv` replaces `pip` + `venv` in one tool. It's much faster and resolves dependencies more reliably. Think of it as Rust-powered pip.

---

### Step 2 — Install Node.js

Download from [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and verify:

```bash
node --version   # Should show v16.x.x or higher
```

---

### Step 3 — Clone the Repository

```bash
git clone https://github.com/NanmiCoder/MediaCrawler.git
cd MediaCrawler
```

---

### Step 4 — Install Python Dependencies

```bash
# uv sync reads pyproject.toml and locks exact versions
uv sync
```

> 💡 **Teaching note:** `uv sync` is equivalent to `pip install -r requirements.txt` but faster and reproducible. The `uv.lock` file pins every dependency version exactly.

---

### Step 5 — Configure Chrome for Remote Debugging (Recommended)

MediaCrawler's default mode is **CDP (Chrome DevTools Protocol)** — it connects to your already-running Chrome browser.

1. Open Chrome
2. Navigate to: `chrome://inspect/#remote-debugging`
3. Check **"Allow remote debugging for this browser instance"**
4. You should see: `Server running at: 127.0.0.1:9222` ✅

> 💡 **Teaching note:** CDP is a protocol that lets external programs control Chrome. Port `9222` is the standard debug port. This is the same protocol used by browser dev tools.

**Alternative — Standard Playwright Mode (headless, no existing Chrome needed):**

```bash
# Install Playwright's bundled browser
uv run playwright install

# Then in config/base_config.py, set:
ENABLE_CDP_MODE = False
```

---

## ⚙️ Configuration

Edit `config/base_config.py` before running. Key settings:

```python
# Keywords to search for (used in --type search mode)
KEYWORDS = "Python教程,爬虫技术"

# Specific post IDs to crawl (used in --type detail mode)
XHS_SPECIFIED_ID_LIST = ["post_id_1", "post_id_2"]

# Maximum number of posts to crawl
CRAWLER_MAX_NOTES_COUNT = 20

# Enable/disable second-level comment crawling
ENABLE_GET_SUB_COMMENTS = False

# Storage format: csv | json | jsonl | db (sqlite) | mysql
SAVE_DATA_OPTION = "jsonl"

# CDP mode (True = reuse existing Chrome, False = Playwright standalone)
ENABLE_CDP_MODE = True
```

---

## ▶️ Running the Crawler

### Basic Command Structure

```bash
uv run main.py --platform <PLATFORM> --lt <LOGIN_TYPE> --type <CRAWL_TYPE>
```

| Flag | Options | Description |
|------|---------|-------------|
| `--platform` | `xhs`, `dy`, `ks`, `bili`, `wb`, `tieba`, `xhz` | Target platform |
| `--lt` | `qrcode`, `phone`, `cookie` | Login method |
| `--type` | `search`, `detail`, `creator` | What to crawl |

---

### Example Commands

```bash
# 🔍 Search Xiaohongshu by keyword (QR code login)
uv run main.py --platform xhs --lt qrcode --type search

# 📄 Crawl specific Douyin post IDs
uv run main.py --platform dy --lt qrcode --type detail

# 👤 Crawl a creator's homepage on Bilibili
uv run main.py --platform bili --lt cookie --type creator

# 📖 See all available options
uv run main.py --help
```

---

### Platform Codes Quick Reference

| Code | Platform | Content Type |
|------|----------|-------------|
| `xhs` | 小红书 (Xiaohongshu) | Notes & comments |
| `dy` | 抖音 (Douyin/TikTok CN) | Videos & comments |
| `ks` | 快手 (Kuaishou) | Videos & comments |
| `bili` | B站 (Bilibili) | Videos & comments |
| `wb` | 微博 (Weibo) | Posts & comments |
| `tieba` | 百度贴吧 (Baidu Tieba) | Threads & replies |
| `xhz` | 知乎 (Zhihu) | Q&A articles |

---

## 💾 Output & Data Storage

MediaCrawler supports multiple storage backends:

```
MediaCrawler/
├── data/
│   ├── xhs/
│   │   ├── search_contents.jsonl     ← Post data
│   │   └── search_comments.jsonl     ← Comment data
│   └── dy/
│       └── ...
```

### Storage Format Comparison

| Format | Best For | File |
|--------|----------|------|
| `jsonl` | Streaming / large datasets (default) | `.jsonl` |
| `csv` | Excel / quick analysis | `.csv` |
| `json` | Small datasets, easy to inspect | `.json` |
| `db` | Local SQL queries (SQLite) | `.db` |
| `mysql` | Production / team sharing | MySQL server |

---

## 🏗️ Project Architecture

```
MediaCrawler/
├── main.py                  # Entry point — CLI argument parsing
├── config/
│   └── base_config.py       # All configuration options
├── media_platform/          # Platform-specific crawlers
│   ├── xhs/                 #   Xiaohongshu logic
│   ├── douyin/              #   Douyin logic
│   └── ...
├── store/                   # Storage backends (CSV, JSON, DB...)
├── proxy/                   # IP proxy pool management
├── cache/                   # Login state caching
├── base/                    # Shared base classes
└── tools/                   # Utilities (word cloud, etc.)
```

> 💡 **Teaching note:** Notice the clean separation of concerns. Each platform lives in its own module under `media_platform/`, and all share the same base class interface. This is a great example of the **Strategy design pattern**.

---

## 🔐 Login Methods Explained

| Method | Flag | How It Works |
|--------|------|-------------|
| QR Code | `--lt qrcode` | Opens browser, you scan with your phone |
| Phone | `--lt phone` | Enters phone number, you receive SMS code |
| Cookie | `--lt cookie` | Paste cookies from your browser's DevTools |

> 💡 **Teaching note:** Login state is **cached** after first login. The `cache/` directory stores your session so you don't need to log in every run. This is similar to how browsers save cookies.

---

## 🌐 IP Proxy Pool (Optional)

To avoid rate limiting, configure a proxy pool in `config/base_config.py`:

```python
# Enable proxy
ENABLE_IP_PROXY = True

# Proxy provider options: kuaidaili | jieqi | ipidea
IP_PROXY_PROVIDER_NAME = "kuaidaili"
```

> 💡 **Teaching note:** Social platforms rate-limit by IP address. A rotating proxy pool rotates your apparent IP on each request, making it much harder to detect and block automated traffic.

---

## ⚠️ Important Limitations & Ethics

- **For learning only** — commercial use is prohibited per the project license
- Respect each platform's **Terms of Service**
- Be mindful of **rate limits** — don't hammer servers; use `CRAWLER_MAX_NOTES_COUNT`
- Do **not** collect or store personal data beyond what's needed for your study
- Reddit and some platforms **block EC2 IP ranges** — run locally when possible

---

## 🐛 Common Issues & Fixes

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| `Port 9222 not found` | Chrome debug mode not enabled | Follow Step 5 above |
| Login QR not appearing | CDP mode off | Set `ENABLE_CDP_MODE = True` |
| Empty results | Keywords not set | Edit `KEYWORDS` in `base_config.py` |
| HTTP 403 errors | IP blocked | Enable proxy pool or run locally |
| Playwright browser missing | Not installed | Run `uv run playwright install` |

---

## 📚 Further Reading

- [MediaCrawler Full Docs](https://nanmicoder.github.io/MediaCrawler/)
- [Playwright Python Docs](https://playwright.dev/python/)
- [CDP Protocol Reference](https://chromedevtools.github.io/devtools-protocol/)
- [uv Package Manager](https://docs.astral.sh/uv/)

---

*Guide based on MediaCrawler v2025 — MIT License — For educational use only.*
