# PhishGuard — AI-Powered Phishing Email Detector

A browser-based phishing email detector that uses Claude AI to analyze emails for phishing indicators, social engineering tactics, and malicious patterns.

## Features

- **AI verdict** — Classifies emails as Phishing, Suspicious, or Safe with a confidence score
- **Indicator breakdown** — Lists specific red flags found in the email (spoofed domains, urgency language, credential harvesting, etc.)
- **Recommendations** — Actionable steps based on the threat level
- **Zero dependencies** — Single HTML file, runs locally in any browser
- **No data stored** — Email content goes directly to the Anthropic API and nowhere else

## Phishing Indicators Detected

- Spoofed or lookalike sender domains (e.g. `paypa1.com`)
- Urgency and fear-based language
- Requests for sensitive information (SSN, passwords, card numbers)
- Suspicious or mismatched links
- Impersonation of trusted brands
- Grammar and formatting anomalies
- Generic greetings and mass-mail patterns

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/phishing-email-detector.git
cd phishing-email-detector
```

### 2. Get an Anthropic API key
Sign up at [console.anthropic.com](https://console.anthropic.com) and create a free API key.

### 3. Open in browser
```bash
open phishing-detector.html
```
Or just double-click the file — no server required.

### 4. Analyze an email
1. Paste your API key into the key field
2. Fill in the From, Subject, and Body fields (or click "Load sample phish")
3. Click **Analyze Email**

## Example Output

For a PayPal impersonation phishing email, the tool might return:

```
Verdict:    PHISHING
Confidence: 97%
Title:      High-confidence credential harvesting attack

Indicators:
  [HIGH]   Lookalike domain — paypa1-support.com impersonates paypal.com
  [HIGH]   Credential harvesting — requests SSN, card number, and password
  [HIGH]   Suspicious link — redirects to paypal-secure-verify.xyz
  [MEDIUM] Urgency tactics — "24 hours or account permanently suspended"
  [MEDIUM] Generic greeting — "Dear Valued Customer" instead of your name

Recommendations:
  → Do not click any links in this email
  → Report to your email provider as phishing
  → If you clicked a link, change your PayPal password immediately
  → Forward to reportphishing@paypal.com
```

## How It Works

1. User enters email headers (From, Subject) and body text
2. The app sends the email content to Claude AI via the Anthropic API
3. Claude analyzes it against known phishing patterns and social engineering tactics
4. Results are rendered as a structured threat assessment with severity-rated indicators

## Security Note

Your API key and email content are sent directly from your browser to Anthropic's API. Nothing is stored, logged, or sent to any third-party server. Do not paste emails containing sensitive personal data you wouldn't want sent to an AI API.

## Technologies

- Vanilla HTML / CSS / JavaScript (zero dependencies)
- [Anthropic Claude API](https://docs.anthropic.com) — `claude-sonnet-4-20250514`
- IBM Plex Mono + IBM Plex Sans fonts (Google Fonts)

## Learning Concepts

This project demonstrates practical knowledge of:
- Phishing attack techniques and social engineering patterns
- Email header analysis
- Domain spoofing and lookalike domain detection
- Credential harvesting identification
- REST API integration with AI models
- Security tooling with AI-assisted analysis

## License

MIT
