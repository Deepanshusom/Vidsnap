# Vidsnap

Vidsnap is a lightweight Flask-powered web application for creating short vertical video reels from a sequence of uploaded images and a text description. The app converts the description to audio using the ElevenLabs API, stitches the images together using FFmpeg, and displays the generated reels in a simple gallery.

> **Updated Version:**
> - Added ElevenLabs text-to-speech integration.
> - Processing queue (`generate_process.py`) automatically converts new uploads.
> - Cleaned up file handling and configuration.

---

## 🚀 Features

- Web interface for uploading images and writing descriptions.
- Generates an audio track from the description using ElevenLabs.
- Uses FFmpeg to combine images and audio into a 1080×1920 MP4 reel.
- Gallery view of generated reels stored in `static/reels/`.
- Automatic processing daemon detects new uploads and creates reels.

## 📁 Project Structure

```
vidsnap/
├── config.py           # API key configuration
├── generate_process.py # Queue processor (runs continuously)
├── main.py             # Flask application (routes: /, /create, /gallery)
├── text_to_audio.py    # ElevenLabs TTS helper
├── templates/          # HTML templates (index, create, gallery)
├── static/             # Static assets (css, reels, songs)
└── user_uploads/       # Stores user-submitted folders with images, desc, audio
```

## 🛠️ Requirements

- Python 3.8+
- `pip` packages:
  - Flask
  - Werkzeug
  - elevenlabs
- [FFmpeg](https://ffmpeg.org/) installed and accessible from the command line

You can install the Python dependencies with:

```bash
pip install -r requirements.txt
# or manually: pip install flask werkzeug elevenlabs
```

> ⚠️ Make sure `ffmpeg` is on your system `PATH` so the processor can run command-line conversions.

## 🔧 Configuration

1. Copy or edit `config.py` to include your ElevenLabs API key:

```python
ELEVENLABS_API_KEY = "sk_..."
```

2. (Optional) Adjust `UPLOAD_FOLDER` and other constants in `main.py` if needed.

## ▶️ Running the Application

1. **Start the Flask app**
   ```bash
   python main.py
   ```
   The UI will be available at `http://localhost:5000/`.

2. **Run the processing daemon** (in a separate terminal)
   ```bash
   python generate_process.py
   ```
   This script watches `user_uploads/` and produces reels automatically.

3. **Use the web interface**
   - Go to `/create` to upload images (PNG/JPG) and enter a text description.
   - After submission, the folder will be processed. Refresh `/gallery` to view new reels.

## 🧠 How It Works

- **Upload flow (`/create`)**: saves each image into a unique UUID-named folder in `user_uploads/`, writes `desc.txt`, and prepares `input.txt` for FFmpeg.
- **Processor (`generate_process.py`)**: reads all user folders not yet marked in `done.txt`, invokes `text_to_audio()` to generate `audio.mp3`, then runs an FFmpeg command via `create_reel()`.
- **Gallery**: simply lists files under `static/reels/` and renders them in `gallery.html`.

## 📝 Notes

- Each input folder gets a line added to `done.txt` after processing so the daemon skips it on subsequent runs.
- The `text_to_audio.py` module uses ElevenLabs' `ElevenLabs` client. Ensure your API key is valid and has quota.

## 📦 Future Improvements

- Add user authentication and cleanup routines.
- Support video uploads or longer sequences.
- Provide progress status on the frontend.

---

Feel free to fork, extend, or adapt Vidsnap. Happy coding! 🎬
