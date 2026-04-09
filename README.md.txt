AI Telegram Intake Bot v.0.1

Simple Tg bot workflow that classifies incoming messages using AI and logs them.

Stack
- Make 
- Telegram Bot API
- Hugging Face API - model meta-llama/Llama-3.1-8B-Instruct
- Google Sheets

How it works
Telegram - Make - AI classification - Router - Google Sheets - Reply

Current limitations 
- No validation of AI output
- Simple statuses
- Only 3 response templates