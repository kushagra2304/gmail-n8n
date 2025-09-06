📧 AI Email Summarizer & Responder Agent (n8n Workflow)

This workflow automates the process of fetching Gmail emails, summarizing/creating replies using Gemini AI, and drafting replies back into Gmail automatically.

🚀 Setup Instructions
1. Create an n8n Account

Go to n8n.io
 and create a free account.

2. Connect Google OAuth (Gmail)

In n8n, add new Google Gmail (OAuth2) credentials.

Choose the Gmail account from which you want to fetch and reply to emails.

In Google Cloud Console:

Enable the Gmail API.

Configure the OAuth consent screen.

Add required scopes (https://www.googleapis.com/auth/gmail.modify).

3. Connect Gemini API

Go to Google AI Studio
 and generate a Gemini API Key.

In n8n:

Use an HTTP Request node or create a custom credential.

Securely paste your API key.

4. Import Workflow

Import the provided .json workflow file into your n8n instance.

Update credential references:

Gmail OAuth → your Gmail credentials.

Gemini API → your API key.

5. Execute

Click Execute Workflow in n8n.

The workflow runs automatically every minute (configurable via Cron/Interval node).

