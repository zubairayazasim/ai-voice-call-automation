# ai-voice-call-automation

> Outbound AI voice agent for lead qualification and customer engagement — built by **Zubair Ayaz Asim** ([@zubairayazasim](https://github.com/zubairayazasim)), founder and software engineer.

## What this does

Automates outbound phone calls using a conversational AI agent. The system calls a contact list, conducts a natural-language conversation using OpenAI, and logs structured outcomes — qualified, not interested, callback requested, etc.

## Stack

- **Voice:** Twilio Programmable Voice
- **AI:** OpenAI GPT (chat completions with function calling)
- **Backend:** Node.js + Express
- **Storage:** MongoDB
- **Queue:** Redis + BullMQ (for call scheduling)

## Use cases

- Lead qualification at scale
- Appointment reminders and confirmations
- Customer re-engagement campaigns
- Post-sale follow-up automation

## Architecture

```
Scheduler → Call Queue → Twilio Outbound → 
Voice Stream → OpenAI Realtime → Response → 
Twilio TTS → Call outcome logged → CRM webhook
```

## Background

Built this as part of an AI Voice product venture. The challenge was latency — keeping the conversation feeling natural while routing through OpenAI meant aggressive stream handling and pre-buffered response logic.

## Author

**Zubair Ayaz Asim** — AI products, backend systems, serial founder.
- GitHub: [github.com/zubairayazasim](https://github.com/zubairayazasim)
- LinkedIn: [linkedin.com/in/zubairayazasim](https://www.linkedin.com/in/zubairayazasim)
