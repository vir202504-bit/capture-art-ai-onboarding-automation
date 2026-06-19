<div align="center">

# 🚀 Capture Art AI Talent Onboarding Automation

### Production-ready AI-powered onboarding system built with n8n

Automate artist onboarding, approvals, email communication, multilingual routing, and Google Sheets management with a fully automated workflow.

![n8n](https://img.shields.io/badge/Built%20With-n8n-EA4B71?style=for-the-badge)
![Automation](https://img.shields.io/badge/Automation-AI-blue?style=for-the-badge)
![LLM](https://img.shields.io/badge/AI-Business%20Automation-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

# 📖 Overview

Capture Art AI Talent Onboarding Automation is a production-ready onboarding system that automates the complete artist registration lifecycle for creative agencies.

Instead of manually reviewing submissions, copying applicant information into spreadsheets, sending acknowledgment emails, and tracking approvals, this workflow automates the entire process from form submission to final onboarding.

The solution supports:

- Voice Artists
- Translators
- Copywriters
- Creative Professionals
- International Talent
- Domestic Talent

The workflow was developed for **Capture Art** to eliminate repetitive administrative work while providing a professional onboarding experience for every applicant.

---

# ✨ Features

## Automated Form Processing

- Generic Talent Form
- Translator Form
- Voice Artist Form

---

## Applicant Acknowledgement

Immediately after submission every applicant receives a beautifully designed confirmation email.

✔ Professional HTML Email

✔ Company Branding

✔ Next Steps

✔ Instant Response

---

## Human Approval Workflow

Every application is automatically forwarded to the administrator for review.

The administrator can

- Review applicant details
- Review work samples
- Review pricing
- Review languages
- Approve
- Reject

without opening any additional software.

---

## Automated Welcome Email

If approved,

the workflow automatically

- Updates Google Sheets
- Sends Welcome Email
- Marks Applicant Approved
- Routes Talent into the correct database

---

## Automated Rejection

If rejected,

the workflow

- Updates applicant status
- Sends personalized rejection email
- Closes onboarding automatically

---

# 🏗 Architecture

```text
               Tally Form
                    │
                    ▼
          Data Transformation
                    │
                    ▼
            Google Sheets
                    │
                    ▼
      Acknowledgement Email
                    │
                    ▼
          Admin Review Email
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
      APPROVED           REJECTED
          │                   │
          ▼                   ▼
 Welcome Email        Rejection Email
          │                   │
          └─────────┬─────────┘
                    ▼
           Google Sheets Updated
```

---

# 📋 Supported Forms

## Generic Form

https://tally.so/r/yPearg

---

## Translator Form

https://tally.so/r/7RZ950

---

## Voice Artist Form

https://tally.so/r/KY0JY8

---

# 🛠 Tech Stack

## Automation

- n8n

## Forms

- Tally

## Email

- Gmail

## Database

- Google Sheets

## Programming

- JavaScript

## Integration

- Webhooks
- Google OAuth

---

# 📂 Repository Structure

```
capture-art-ai-onboarding-automation/

README.md

workflow/

docs/

screenshots/

assets/

examples/
```

---

# 📷 Screenshots

## Workflow

> Add screenshot here

---

## Acknowledgement Email

> Add screenshot here

---

## Approval Email

> Add screenshot here

---

## Welcome Email

> Add screenshot here

---

# ⚙ Installation

1. Clone Repository

```
git clone https://github.com/vir202504-bit/capture-art-ai-onboarding-automation.git
```

2. Import the required workflow JSON into n8n.

3. Configure all credentials.

4. Replace Google Sheet IDs.

5. Replace Gmail credentials.

6. Update Tally Webhooks.

7. Activate workflow.

---

# 🔑 Environment Variables

```
GOOGLE_SHEETS_CREDENTIALS

GMAIL_CREDENTIALS

WEBHOOK_URL

N8N_BASE_URL

GOOGLE_DRIVE_CREDENTIALS
```

---

# 💼 Business Impact

This workflow was designed to replace a highly manual onboarding process.

### Before

❌ Manual spreadsheet updates

❌ Manual emails

❌ Manual approvals

❌ Manual routing

❌ Human errors

---

### After

✅ Fully automated onboarding

✅ Professional email communication

✅ Approval workflow

✅ Automatic database routing

✅ Centralized tracking

---

# 📈 Results

- Reduced onboarding effort from **over 1 hour per application to under 5 minutes**
- Saved **20+ administrative hours per month**
- Automated onboarding across multiple talent categories
- Standardized applicant communication
- Improved onboarding consistency and tracking

---

# 🚀 Future Improvements

- Airtable Integration
- Slack Notifications
- AI Resume Screening
- Portfolio Scoring
- CRM Integration
- Google Calendar Scheduling
- Analytics Dashboard
- AI Candidate Ranking

---

# 🤝 Contributing

Pull requests are welcome.

For major changes please open an issue first.

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

### ⭐ If you found this repository helpful, consider giving it a star!

Built with ❤️ using n8n

</div>
