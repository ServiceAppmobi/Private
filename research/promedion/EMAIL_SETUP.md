# Promedion Monitor — Email Setup

The scheduled workflow monitors public web/news RSS search results for Promedion and Dr. Kamil Pietrasik. It records new source links in `research/promedion/` and sends alerts to **karolak.pawel@gmail.com**.

## Required GitHub Actions secrets

Open the repository **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret name | Value |
|---|---|
| `SMTP_HOST` | `smtp.gmail.com` |
| `SMTP_PORT` | `587` |
| `SMTP_USERNAME` | Gmail address used to send alerts |
| `SMTP_PASSWORD` | Gmail App Password (not the normal account password) |
| `SMTP_FROM` | Sender address (usually the same Gmail address as SMTP_USERNAME) |

For Gmail, enable 2-Step Verification and create an App Password. Do not place the password in repository files or commit it.

Optional:
- `OPENAI_API_KEY`: enables automated Polish and English translation of result titles/snippets in alert/report. Without it, original snippets are preserved and Google Translate links are included.

## Run

Workflow: `.github/workflows/promedion-research-monitor.yml`

- Runs every six hours.
- Can be started manually in GitHub → Actions → **Promedion & Dr Kamil Pietrasik Patient Experience Monitor** → Run workflow.
- Sends an email when it finds new URLs, and commits reports plus URL deduplication history to `research/promedion/`.

## Scope and limitations

Search uses publicly indexed Google News/Bing RSS feeds and does not guarantee complete coverage of forums, social networks, closed groups, or posts that are not indexed. Results are source links and snippets; they are not independently verified. Patient allegations and personal accounts must be presented as allegations or experiences, not established facts.
