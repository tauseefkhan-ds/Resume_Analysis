# 📄 ATS Resume Checker

Upload a resume (PDF or DOCX), optionally paste a job description, and get an **ATS score (0-100)**, section-by-section feedback, matched/missing keywords, formatting issues, and prioritized improvements with example rewrites.

Built with **Streamlit** and **Google Gemini Flash**.

## Features

- PDF and DOCX support (text is extracted locally)
- ATS score plus section scores (Contact, Summary, Experience, Education, Skills, Formatting)
- Keyword match against an optional job description
- Prioritized improvements (High / Medium / Low) with sample rewritten lines
- Instant rule-based checks: email, phone, LinkedIn, quantified achievements, word count, section headings
- Structured JSON output from Gemini, so the UI never breaks on messy model text

## Project structure

```
.
├── app.py
├── requirements.txt
└── README.md
```

## Run locally

1. Get a free Gemini API key at https://aistudio.google.com/apikey
2. Install and run:

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

3. Provide the API key in one of three ways:
   - Paste it in the sidebar when the app opens (easiest), or
   - Set an environment variable: `export GEMINI_API_KEY="your_key"` (Windows PowerShell: `$env:GEMINI_API_KEY="your_key"`), or
   - Create `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your_key"
# optional, to change the model
# GEMINI_MODEL = "gemini-3.5-flash"
```

### Changing the model

Google renames and retires models regularly. The default is set by `DEFAULT_MODEL` in `app.py`, and you can override it with the `GEMINI_MODEL` secret or in the sidebar. If the chosen model fails, the app automatically retries with the models listed in `FALLBACK_MODELS`. Check the current model names at https://ai.google.dev/gemini-api/docs/models.

## Push to GitHub

Run these inside the project folder. **Never commit your API key.**

```bash
# 1. Create a .gitignore so secrets and junk are not uploaded
cat > .gitignore <<'EOF'
venv/
__pycache__/
*.pyc
.env
.streamlit/secrets.toml
EOF

# 2. Initialize and commit
git init
git add .
git commit -m "Initial commit: ATS resume checker"
git branch -M main
```

3. On https://github.com/new create a new repository (e.g. `ats-resume-checker`). Leave "Add a README" unchecked. Public or private both work.
4. Connect and push (replace `YOUR_USERNAME`):

```bash
git remote add origin https://github.com/YOUR_USERNAME/ats-resume-checker.git
git push -u origin main
```

If GitHub asks for a password, use a **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens) or sign in with GitHub CLI (`gh auth login`).

## Deploy on Streamlit Community Cloud (free)

1. Go to https://share.streamlit.io and sign in with GitHub.
2. Click **Create app** → **Deploy a public app from GitHub**.
3. Choose your repository, branch `main`, and main file path `app.py`.
4. Open **Advanced settings** → **Secrets** and paste:

```toml
GEMINI_API_KEY = "your_key"
```

5. Click **Deploy**. The first build takes a couple of minutes while it installs `requirements.txt`. You'll get a public URL like `https://your-app-name.streamlit.app`.

To update the app later, just `git push`; Streamlit redeploys automatically. To change secrets, use the app's **Settings → Secrets** page.

> **Cost and abuse tip:** if the app is public and uses your key, anyone can spend your quota. Either keep the sidebar key-entry flow (don't set a secret) so users bring their own key, or set quota limits on your key in Google AI Studio.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Couldn't extract enough text" | The PDF is a scanned image. Export a text-based PDF or use DOCX. If you can't select the text, an ATS can't read it either. |
| "Gemini request failed: ... API key not valid" | Check the key and that it has no spaces. |
| "... model not found / 404" | The model name was changed. Update `GEMINI_MODEL` using the current list in the Gemini docs. |
| Quota / 429 errors | You hit the free-tier rate limit. Wait a minute or enable billing. |
| Build fails on Streamlit Cloud | Make sure `requirements.txt` is in the repo root and the main file path is `app.py`. |

## Privacy

The resume text is sent to the Google Gemini API for analysis. The app itself does not store uploaded files.

## Notes

The ATS score is an AI estimate based on best practices, not the output of a real employer ATS. Use it as guidance for improving keywords, structure, and clarity.
