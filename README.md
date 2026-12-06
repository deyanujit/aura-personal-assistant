# AURA — Personal AI Assistant

AURA (Autonomous Unified Research & Assistance) is an Android-first personal AI workspace. This repository contains the first deployable PWA and a server-side AI endpoint designed for Vercel.

## Project status

**Early MVP / integration-ready foundation.** The mobile interface, local conversation history, browser voice input, installable PWA shell, server-side AI endpoint, five specialist role prompts, optional Tavily research search, and optional Notion page search are implemented in this starter. Live AI requires environment variables. Notion write-back, durable multi-agent orchestration, approval queues, finance data-provider integration, and background agent execution are not yet implemented.

## Agent team

| Agent | Responsibility |
|---|---|
| CEO / Coordinator | Understands the request and routes it to a specialist |
| Research | Evidence gathering and synthesis; optional Tavily search |
| Finance | Financial research structure; no invented live market data |
| Technology | Coding, architecture, debugging and infrastructure |
| Operations | Plans, workflows and task organization |

The first version uses role-based routing in one server request. It is not yet five independently running autonomous agents. External actions require explicit user approval.

## Features

- Mobile-first interface designed for Android screens
- Installable Progressive Web App shell
- Text chat with local conversation history
- Voice dictation where the browser supports Web Speech API
- Agent selector and automatic task routing
- Server-side model call; provider key is never placed in browser code
- Optional Tavily search context for research requests
- Optional Notion search for relevant shared-memory pages
- Basic request validation and security headers

## Run locally

Requires Node.js 20+ and the Vercel CLI.

```bash
npm install -g vercel
vercel dev
```

Create a local `.env` file using `.env.example` as a reference. Add a valid `OPENAI_API_KEY`. Never commit `.env` or real API keys.

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Add `OPENAI_API_KEY` as a server-side environment variable.
3. Optionally add `OPENAI_MODEL`, `TAVILY_API_KEY`, and `NOTION_API_KEY`.
4. Deploy. Open the generated HTTPS URL on Android Chrome.
5. Use Chrome's menu and choose **Add to Home screen** or **Install app**.

## Integrations

### AI provider

The server calls the OpenAI Responses API from `api/chat.js`. The key is read only from server environment variables. Change the model through `OPENAI_MODEL` after checking provider availability and account access.

### Tavily

If `TAVILY_API_KEY` is set, research-oriented requests can include up to five search results. Search snippets are treated as untrusted context; AURA should verify and cite source URLs.

### Notion shared memory

If `NOTION_API_KEY` is set, AURA searches pages available to the connected Notion integration and supplies matching page titles and URLs as context. Share the relevant pages with the Notion integration. This initial connector is read-only; it does not write conversation memories back to Notion.

### Finance

The Finance Agent is designed to prefer Bigdata.com as the intended finance data source. A live Bigdata.com integration is not included because it requires an approved API contract and credentials. Until connected, the agent must not claim to have live market data.

## Security and limitations

- Never put API keys in `index.html`, browser storage, or committed files.
- Set secrets only in Vercel Environment Variables.
- The browser stores chat history in localStorage on the device. Anyone with access to that browser profile may be able to view it.
- The initial endpoint does not include user authentication, durable rate limiting, or encrypted server-side memory. Add these before exposing the service broadly.
- AURA does not execute external actions in this MVP. Add explicit approval gates and audit logs before enabling actions.
- Offline mode caches the app shell only; AI responses require an internet connection.

## Roadmap

- [x] Android-first PWA shell and mobile interface
- [x] Local chat history and voice dictation
- [x] Five specialist role definitions and routing
- [x] Server-side AI endpoint
- [x] Optional Tavily research search
- [x] Optional Notion page search
- [ ] Durable multi-agent orchestration and shared task state
- [ ] Notion memory write-back and user-controlled memory review
- [ ] Bigdata.com finance integration
- [ ] Authentication, rate limits, audit logs and approval queue
- [ ] Background jobs, retries, monitoring and stop controls
- [ ] Native Android packaging after the PWA is stable

## License

MIT. See `LICENSE`.
