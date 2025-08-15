# Russia Exposure Reporter (Fast-start full app)

This repo contains a Streamlit app that builds a Russia exposure report from public sources.

## Features
- News (GDELT), sanctions (OFAC/EU/UK/UN + OpenSanctions), leave-russia.org
- Optional SEC/IR scanning (HTML-only)
- Evidence grid summary, portfolio (multi-company) mode
- **Fast startup mode** (default) for quick cloud deploys

## Deploy
1. Upload `app.py`, `requirements.txt`, and `runtime.txt` to your GitHub repo root.
2. On Streamlit Cloud → New app → Main file path: `app.py` → Deploy.
3. Open the app, keep **Fast startup mode** ON initially → Generate report.

## Tips
- Add a polite SEC user-agent in Streamlit Secrets:
  `SEC_EMAIL="you@yourdomain.com"`
