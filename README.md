# Video Processing Project

## Setup Instructions

### 1. Install Python
- Download and install Python 3.8 or newer from https://www.python.org/downloads/
- Make sure to check "Add Python to PATH" during installation.

### 2. Install Python dependencies
Open a terminal in this folder and run:
```
pip install -r requirements.txt
```

### 3. Install ffmpeg
- **Windows:**
  - Download from https://www.gyan.dev/ffmpeg/builds/ (get the release full build ZIP)
  - Extract and add the `bin` folder to your PATH environment variable.
- **macOS:**
  - Run: `brew install ffmpeg`
- **Linux (Ubuntu):**
  - Run: `sudo apt install ffmpeg`

### 4. Run the script
```
python video_processing.py
```

---

**Troubleshooting:**
- If you get errors about missing `yt-dlp` or `ffmpeg`, make sure they are installed and available in your PATH.
- For best results, use the latest version of `yt-dlp` and `ffmpeg`.
