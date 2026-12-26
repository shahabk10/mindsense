# MindSense — AI Mental Health Support

MindSense mental-health support chat, deployed as a Streamlit app with Supabase login/signup and persistent chat history, embedding the original MindSense HTML/CSS/JS interface (`mindsense_ui.html`). See `SETUP_GUIDE.md` for Supabase setup.

**▶ Try it:** https://nexoraailabs.netlify.app/demos/mindsense/

Built by [Shahab Ullah Khattak](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)

## Features

- Login / signup with Supabase Auth
- Persistent chat history restored on re-login
- Original MindSense UI embedded unchanged
- Free deployment on Streamlit Cloud

## Tech stack

- Python 3.10+
- Streamlit (web UI)
- See `requirements.txt` for the full dependency list

## Run locally

```bash
git clone https://github.com/shahabk10/mindsense.git
cd mindsense
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Project structure

```
mindsense/
├── app.py
├── requirements.txt
├── src/
│   └── __init__.py
├── tests/
│   └── test_smoke.py
├── .gitignore
└── README.md
```

## Tests

```bash
pip install pytest
pytest -q
```

> **Disclaimer:** Supportive self-help tool only — not a substitute for professional mental-health care. If you are in crisis, contact local emergency services or a crisis helpline.

> **Configuration:** Requires a Supabase project (`SUPABASE_URL`, `SUPABASE_KEY` in Streamlit secrets) — see `SETUP_GUIDE.md`.

## Author

Shahab Ullah Khattak — AI Engineer, Islamabad, Pakistan · [GitHub](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)
