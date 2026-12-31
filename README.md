# Steady — Meal & Wegovy Pill Tracker

A private, offline-ready Progressive Web App (PWA) for daily food & macro tracking, meal photo logging, and daily oral Wegovy® pill tracking with a 30-minute absorption countdown timer.

## Install on iPhone (GitHub Pages)

1. Push this folder to a GitHub repository.
2. Open **Settings → Pages** on your repo:
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)**
   - Click **Save**.
3. Wait ~1 minute for your live URL: `https://<your-username>.github.io/<repo-name>/`
4. Open that link in **Safari** on your iPhone.
5. Tap **Share** (`□↑`) → **Add to Home Screen** → **Add**.

## Enable Live Meal Photo AI (Optional)

- Open **Steady** on your iPhone → go to **Settings → Live Meal Photo AI**.
- Choose **Google Gemini Vision** (default `gemini-2.5-flash`) or **OpenAI Vision** (default `gpt-4o-mini`).
- Paste your API key and click **Save AI Settings**.
- Your key and logs stay strictly inside your phone's browser `localStorage` and are never committed to GitHub.

## Privacy & Backups

- All meals, pill logs, hydration, symptoms, and weight entries are saved locally on your device.
- Use **Settings → Export JSON Backup** for backups (API keys are automatically excluded from exports).
- Use **Settings → Export Meals & Pills CSV** to share logs with your doctor or dietitian.

> *Dosing reminders reflect oral Wegovy® patient labeling for convenience only and are not medical advice. Always follow your prescriber's instructions.*
