# Setup & Run (New Device)

## Requirements
- Python 3.14 (wajib — model disimpan dengan pickle protocol 6)

## Steps

```bash
# 1. Clone / buka folder project
cd D:/path/to/appsentiment

# 2. Buat virtual environment
py -3.14 -m venv .venv

# 3. Aktifkan venv
.venv/Scripts/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Download NLTK data (sekali saja)
python -c "import nltk; nltk.download('punkt_tab')"

# 6. Run
flask run
```

Buka browser: http://127.0.0.1:5000
