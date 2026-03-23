# ElevenLabs n8n Voice Agent Workflow

## Overview
This n8n workflow implements a voice agent solution that integrates with ElevenLabs technology through a webhook endpoint. The workflow processes incoming requests, uses AI to generate responses, and returns them via the webhook.

## Components

### Nodes
- **Webhook** - Receives incoming POST requests
- **AI Agent** - Processes input using language model and tools
- **Google Gemini Chat Model** (`models/gemini-3-flash-preview`) - Provides AI language processing
- **Google Sheets Tool** - Retrieves user information from Google Sheets
- **Respond to Webhook** - Returns processed response to caller

### Data Flow
1. Webhook receives question from incoming request
2. AI Agent processes the question (`{{ $json.body.question }}`)
3. Google Gemini provides AI processing capabilities
4. Google Sheets tool retrieves relevant user data as needed
5. Response is sent back through the webhook

## Configuration
- AI Model: Google Gemini 3 Flash Preview
- Google Sheets: Connected to "Tech Skills Training by Ukor" spreadsheet
- Credentials: Google Gemini API and Google Sheets OAuth2 configured

## Dependencies
- Google Gemini API credentials
- Google Sheets OAuth2 credentials
- Access to specified Google Spreadsheet