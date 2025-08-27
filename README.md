# TheBot v8 — SCORM Autoplay + Quiz Clicker

A Selenium-powered bot that automates Articulate Storyline SCORM courses.  
It automatically advances through slides, waits for timelines, and attempts quiz questions with basic heuristics.  
The bot works with both local `story.html` files and hosted web URLs.

---

## ✨ Features
- Launches a Storyline course from local file or web URL
- Waits for Slide 1 to start after user clicks **Begin**
- Detects quiz slides and attempts answers with multiple submit/next rounds
- Waits for **Next** button to enable on content slides
- Clicks **Next** and repeats for a set number of slides
- Prints total elapsed time after finishing

---

## 📦 Prerequisites
- Python 3.9+
- Google Chrome (latest stable)
- ChromeDriver matching your Chrome version:
  - macOS (Apple Silicon default in code): `/opt/homebrew/bin/chromedriver`
  - Windows: `C:\Tools\chromedriver.exe`
  - Linux: `/usr/local/bin/chromedriver`
- Python packages:
  - Create a venv: `python -m venv .venv`
  - Activate it: `source .venv/bin/activate` (Windows: `.venv\Scripts\activate`)
  - Install Selenium: `pip install selenium`


---

## ⚙️ Configuration
At the top of `TheBot_v8.py`, adjust:
- `CHROMEDRIVER_PATH = "/opt/homebrew/bin/chromedriver"` → your chromedriver path  
- `TOTAL_SLIDES = 25` → how many slides to traverse  
- `TIMEOUT = 180` → max seconds per slide

---

## ▶️ Usage
Run: `python TheBot_v8.py`

Choose mode when prompted:
- **1 = Local file** → paste full path to your `story.html`  
  Example macOS: `/Users/you/Course/story.html`  
  Example Windows: `C:\Users\you\Course\story.html`
- **2 = Web URL** → paste the full `http://` or `https://` link  

Console will show:
- Current slide number  
- Quiz detection and attempts  
- When Next or Submit was clicked  
- Final elapsed time  

---

## 🔍 How It Works
- Launches Chrome via Selenium  
- Waits for `#next` to appear (slide active)  
- On content slides: waits until Next is enabled, then clicks  
- On quiz slides: picks an option, submits, and tries Next repeatedly  
- Stops after `TOTAL_SLIDES` and logs total time  

---

## 🛠 Troubleshooting
- ChromeDriver not found → update `CHROMEDRIVER_PATH`  
- Version mismatch → ChromeDriver must match Chrome version  
- Page never starts → you must manually click Begin once  
- Different Storyline build → update selectors (`#next`, `button.acc-button`, etc.)  

---

## 🗺 Roadmap
- Smarter quiz logic  
- Auto-detect total slides  
- CSV logging of actions/timing  
- Headless Chrome support  

---

## 📄 License
Released under the **MIT License** (see LICENSE).  
You’re free to use, modify, and distribute with attribution.
