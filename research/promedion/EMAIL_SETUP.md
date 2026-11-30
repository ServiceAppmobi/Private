# Promedion Monitor Email Delivery

Email alerts are now sent using the existing Resend email service integrated in the ServiceAppmobi `Working-AI-Agents` repository workflows (same delivery system as other automation workflows).

Active workflow:
- Repository: https://github.com/ServiceAppmobi/Working-AI-Agents
- Workflow: `.github/workflows/promedion-patient-monitor.yml`
- Script: `research/promedion/monitor.py`
- Recipient: `karolak.pawel@gmail.com`
- Sender and API credentials use the existing repository Actions secrets `EMAIL_FROM` and `RESEND_API_KEY`.

The old SMTP-based workflow in this repository has been removed to prevent duplicate or nonfunctional scheduled monitoring.
