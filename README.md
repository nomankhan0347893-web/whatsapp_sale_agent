# Pawanda WhatsApp Sales Agent

n8n workflows that run a WhatsApp sales assistant for Pawanda, a thrift shoe store. Customers chat in Roman Urdu, browse available shoes, receive photos or videos, negotiate the price and place a Cash on Delivery order.

## Features

- Receives WhatsApp messages through the Meta WhatsApp Cloud API
- Transcribes voice notes with Google Gemini
- Searches shoe inventory stored in Airtable
- Sends product photos and videos
- Negotiates within the price limits set for each product
- Records orders and hands the chat to a human on request
- Keeps the last 10 exchanges of each conversation in memory

## Workflows

| File | Purpose |
|---|---|
| `workflows/whatsapp-sales-agent.json` | Main workflow: webhook, voice handling, sales agent and reply |
| `workflows/send-whatsapp-media.json` | Sub-workflow that sends product media |

The main workflow also calls two sub-workflows, **Close Sale** and **Human Takeover**. They are not included in this repository and must be created before those features will work.

## Requirements

- n8n (cloud or self-hosted) with a public HTTPS address
- Meta developer app with WhatsApp
- Airtable account
- Google Gemini API key

## Setup

1. Import both JSON files into n8n.
2. Add your Airtable and Gemini credentials to the relevant nodes.
3. Replace every `YOUR_...` placeholder.
4. Select your sub-workflows in the three tool nodes.
5. Configure the Meta webhook and activate the workflows.

Full instructions are in [GUIDE.md](GUIDE.md).

## Security

No access tokens or account IDs are stored in this repository. Do not commit them. Store secrets in n8n credentials.
