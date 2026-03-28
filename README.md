# Rolero - Audio Source Separation with Google Colab GPUs

A project for running audio track separation on Google's free GPUs from your local VS Code environment.

## The Concept

**Local Development + Remote GPU Execution**

This project enables you to:
- 💻 Write and edit code locally in VS Code
- 🚀 Execute on Google Colab's powerful GPUs (for free!)
- 📁 Upload audio files from your local machine or Google Drive
- ⬇️ Download separated stems back to your computer

Perfect for audio source separation tasks that require significant processing power.

## Why This Setup?

Audio source separation (using Demucs or similar AI models) requires:
- **GPU acceleration** for reasonable processing times
- **Large ML models** that download on first run
- **Significant RAM and compute**

Google Colab provides:
- Free Tesla T4 GPUs
- 12-16GB GPU memory
- Pre-configured ML environment
- No local setup headaches

VS Code provides:
- Your familiar development environment
- Git integration
- Code completion and debugging
- File management

## Quick Start

### 1. Prerequisites

- **VS Code** with the **Jupyter extension** installed
- **Google Account** (for Colab access)
- **VS Code Colab Extension** (optional but recommended)

### 2. Setup Google Drive (Recommended for Audio Files)

Since audio files can be large, the most reliable workflow is:

1. **Upload your audio to Google Drive**
   - Place your song files in a Drive folder (e.g., `MyDrive/audio/`)
   - Supported formats: `.m4a`, `.mp3`, `.wav`, `.flac`, `.ogg`

2. **Mount Drive in Colab**
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```

3. **Access your file**
   ```python
   audio_path = '/content/drive/MyDrive/audio/your_song.m4a'
   ```

### 3. Connect VS Code to Colab

#### Option A: Using the VS Code Colab Extension (Easiest)

1. Install the **"Google Colab for VS Code"** extension
2. Sign in with your Google account
3. Open any `.ipynb` file and select "Google Colab" as the kernel

#### Option B: Using Colab's Jupyter Kernel URL

1. Go to https://colab.research.google.com
2. Upload `rolero.ipynb` (or create a new notebook)
3. Copy the Colab URL (e.g., `https://colab.research.google.com/drive/1ABC...`)
4. In VS Code:
   - Open Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`)
   - Type: "Jupyter: Specify local or remote Jupyter server"
   - Select "Existing"
   - Paste the Colab URL
   - Press Enter

### 4. Run the Notebook

Open `rolero.ipynb` and execute cells:

1. **Check Environment** - Confirms GPU availability
2. **Mount Google Drive** - Connects your Drive
3. **Load Audio** - Reads file from Drive
4. **Separate Audio** - Runs Demucs on GPU
5. **Download Results** - Saves stems locally

## Project Files

```
rolero/
├── rolero.ipynb              # Main notebook for audio separation
├── songs/                    # Local audio files (for reference)
│   └── CA7RIELPACOSTING.m4a
├── guitar_separator_colab.ipynb  # Alternative: guitar-focused separation
├── colab_helper.py           # CLI helper for file management
└── README.md                 # This file
```

## How It Works

### The Data Flow

```
Your Computer                    Google Colab
     │                                 │
     │  1. Edit notebook in VS Code   │
     │ ─────────────────────────────> │
     │                                 │
     │  2. Execute cells                │
     │ ─────────────────────────────> │
     │                                 │
     │     ┌───────────────────┐      │
     │     │  Audio in Google  │      │
     │     │     Drive         │      │
     │     └─────────┬─────────┘      │
     │               │                │
     │               ▼                │
     │     ┌───────────────────┐      │
     │     │  Mount Drive      │      │
     │     │  ↓               │      │
     │     │  Load audio      │      │
     │     │  ↓               │      │
     │     │  Run Demucs GPU  │      │
     │     │  ↓               │      │
     │     │  Generate stems  │      │
     │     └─────────┬─────────┘      │
     │               │                │
     │ <─────────────│                │
     │  3. Download results           │
     │    (vocals, drums, guitar, etc)│
```

### Audio File Options

**Option 1: Google Drive (Recommended)**
```python
from google.colab import drive
drive.mount('/content/drive')

audio_path = '/content/drive/MyDrive/audio/your_song.m4a'
```

**Option 2: Direct Upload from Local Machine**
```python
from google.colab import files
uploaded = files.upload()
audio_path = list(uploaded.keys())[0]
```

**Option 3: Download from URL**
```python
import urllib.request
urllib.request.urlretrieve('https://example.com/song.mp3', 'song.mp3')
audio_path = 'song.mp3'
```

## Audio Source Separation

This project uses **Demucs**, Facebook AI's state-of-the-art music source separation model.

### What You Get

**6 Stems Separation:**
- 🎤 `vocals.mp3` - Lead and backing vocals
- 🥁 `drums.mp3` - Drum kit
- 🎸 `bass.mp3` - Bass guitar
- 🎸 `guitar.mp3` - All guitars combined
- 🎹 `piano.mp3` - Piano and keyboards
- 🎵 `other.mp3` - Everything else

**Guitar Separation (Advanced):**
- `guitar_rhythm_low.wav` - Low frequency (0-200Hz)
- `guitar_lead_high.wav` - High frequency (800Hz+)
- `guitar_harmonic.wav` - Sustained notes
- `guitar_percussive.wav` - Strums and plucks
- `guitar_left.wav` - Left channel
- `guitar_right.wav` - Right channel

### Processing Time

On Google Colab's Tesla T4 GPU:
- **First run**: 3-5 minutes (model download + initialization)
- **Subsequent runs**: 30-60 seconds for a 4-minute song
- **Local CPU**: 10-20 minutes for the same song

## Usage Examples

### Example 1: Separate a Song from Google Drive

```python
# Mount Google Drive
from google.colab import drive
drive.mount('/content/drive')

# Set path to your audio file
audio_path = '/content/drive/MyDrive/Music/my_song.m4a'

# Run separation (code from rolero.ipynb)
# ... separation code ...

# Download results
from google.colab import files
files.download('separated_stems.zip')
```

### Example 2: Batch Process Multiple Songs

```python
import os
from google.colab import drive
drive.mount('/content/drive')

audio_dir = '/content/drive/MyDrive/Music/ToProcess'

for audio_file in os.listdir(audio_dir):
    if audio_file.endswith(('.m4a', '.mp3', '.wav')):
        audio_path = os.path.join(audio_dir, audio_file)
        print(f"Processing: {audio_file}")
        # Run separation on each file
        # ... separation code ...
```

### Example 3: Using the Helper Script

```bash
# List available local audio files
python colab_helper.py --list

# Verify a specific file and get instructions
python colab_helper.py songs/my_song.m4a

# Open Colab directly
python colab_helper.py --open-browser
```

## Configuration

### GPU Check

Always verify GPU is available:

```python
import torch
print(f"GPU available: {torch.cuda.is_available()}")
print(f"GPU name: {torch.cuda.get_device_name(0)}")
```

If no GPU, enable it:
1. In Colab: Runtime → Change runtime type
2. Select "T4 GPU" (or other GPU option)
3. Save and restart runtime

### Adjusting Separation Parameters

**Frequency cutoffs** (for guitar isolation):
```python
low_cutoff = 200    # Hz - rhythm guitar
high_cutoff = 800   # Hz - lead/solo guitar
```

**Demucs model options:**
- `htdemucs_6s` - 6 stems (default, recommended)
- `htdemucs` - 4 stems (vocals, drums, bass, other)
- `htdemucs_ft` - Fine-tuned version

## Troubleshooting

### "No GPU found"
- Runtime → Change runtime type → Select GPU → Save
- Restart runtime

### "Can't mount Google Drive"
- Make sure you're signed into the same Google account
- Try: `drive.mount('/content/drive', force_remount=True)`
- Check Drive permissions

### "Audio file not found"
- Verify the path: `!ls /content/drive/MyDrive/`
- Check Drive is mounted: `os.path.exists('/content/drive')`
- Use absolute paths

### "VS Code won't connect to Colab"
- Try the Colab for VS Code extension instead
- Or work directly at https://colab.research.google.com
- Copy notebook to GitHub and open from there

### "Out of memory"
- Restart the Colab runtime
- Process shorter audio segments
- Use a smaller Demucs model

## Tips & Best Practices

1. **Keep audio files in Google Drive** - More reliable than repeated uploads
2. **Organize by project** - Create folders like `audio/to_process/` and `audio/processed/`
3. **Save notebooks to GitHub** - From Colab: File → Save a copy in GitHub
4. **ZIP before downloading** - Faster than individual file downloads
5. **Process overnight** - For batch jobs, let Colab run while you're away

## Advanced Workflows

### Sync VS Code ↔ Colab ↔ GitHub

1. **Create notebook in VS Code**
2. **Push to GitHub** (if using Git)
3. **Open in Colab** via GitHub integration
4. **Run on GPU**
5. **Save back to GitHub** from Colab
6. **Pull in VS Code** to get any changes

### Using Different Models

```python
# 4-stem model (faster)
!python -m demucs -n htdemucs audio_file

# 6-stem model (more detailed)
!python -m demucs -n htdemucs_6s audio_file

# Fine-tuned model (higher quality, slower)
!python -m demucs -n htdemucs_ft audio_file
```

## Requirements

### Local (VS Code)
- VS Code with Jupyter extension
- Python (for helper scripts)
- Git (optional, for version control)

### Remote (Google Colab)
- Google account
- Google Drive (for storing audio files)
- All ML libraries pre-installed in Colab

## License

This project uses:
- **Demucs** - MIT License (Meta/Facebook AI)
- **Google Colab** - Free tier available

## Next Steps

1. 📁 **Upload audio files to Google Drive**
2. 🔗 **Open `rolero.ipynb` in VS Code** and connect to Colab
3. ▶️ **Run the notebook** to separate your first song
4. 🎧 **Enjoy your isolated stems!**

---

**Happy music production!** 🎵
