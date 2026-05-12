# Podcast Studio

Turn pasted text, PDF files, DOCX files, or website articles into short podcast recaps.

## Setup

1. Create and activate the virtual environment:
   ```bash
   cd /Users/prathibhasrinivas/ironhack/podcast-studio
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file if it does not already exist, then set:
   ```bash
   OPENAI_API_KEY=your_openai_api_key_here
   OPENAI_MODEL=gpt-4o-mini
   TTS_MODEL=tts-1
   ```

4. Keep `.env` private. It is ignored by Git, so your API key will not be committed.

## Run

```bash
source .venv/bin/activate
python -m src.main
```

## Notes

- `.env` is excluded from version control by `.gitignore`.
- `OPENAI_MODEL` defaults to `gpt-4o-mini` and `TTS_MODEL` defaults to `tts-1` if you do not set them.
- If you want to use newer TTS voices like `cedar`, `marin`, or `verse`, switch `TTS_MODEL` to a newer model in `.env`.
# podcast-studio
