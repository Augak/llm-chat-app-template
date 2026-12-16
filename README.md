<p align="center">
  <img src="assets/workers-ai-chat-banner.svg" alt="Workers AI Chat — a small Cloudflare Workers AI chat starter" width="100%" />
</p>

<h1 align="center">Workers AI Chat</h1>

<p align="center">A minimal TypeScript chat app: static browser UI, a Cloudflare Worker, and streamed responses from Workers AI.</p>

<p align="center">
  <a href="#how-it-works">How it works</a> · <a href="#getting-started">Get started</a> · <a href="#customization">Customize</a> · <a href="#project-structure">Project structure</a>
</p>

This repository contains a small, editable chat starter. The browser sends conversation messages to `POST /api/chat`; the Worker adds a default system prompt and streams the configured model response back as Server-Sent Events (SSE). Conversation history lives in the current browser session and is not persisted by the app.

## At a glance

- **Runtime:** Cloudflare Workers with a Workers AI binding
- **Model configured in source:** `@cf/meta/llama-3.1-8b-instruct-fp8`
- **Frontend:** static HTML, CSS and JavaScript in `public/`
- **Response transport:** streaming SSE
- **Optional integration:** AI Gateway configuration is present as commented code; it is not enabled by default

## How it works

1. `public/chat.js` keeps the messages for the open page in client-side memory and posts them to `/api/chat`.
2. `src/index.ts` routes that endpoint to `env.AI.run`, using the configured model and system prompt.
3. The Worker returns the model stream with `text/event-stream`; the frontend parses SSE events and renders text as it arrives.

The current UI starts with a greeting and supports sending with Enter (Shift+Enter for a newline). Refreshing the page resets the client-side conversation.

## Preview screenshot

This is the preview image referenced by the repository's Cloudflare template metadata. It is presented as an upstream preview, not an Augak-hosted deployment; the image is not independently verified here as a current capture of this source revision.

<p align="center">
  <img src="https://imagedelivery.net/wSMYJvS3Xw-n339CbDyDIA/65dd8441-89d3-491d-c5a1-0a000d070700/preview" alt="Preview image referenced by the Workers AI chat template metadata; not independently verified as a current capture" width="100%" />
</p>

Preview image URL referenced by [Cloudflare's template metadata](https://github.com/Augak/llm-chat-app-template/blob/main/package.json).

## Getting started

### Requirements

- Node.js 18 or newer
- A Cloudflare account with Workers AI available for your account
- Wrangler, installed through the project's dependencies

### Install and run

```bash
git clone https://github.com/Augak/llm-chat-app-template.git
cd llm-chat-app-template
npm install
npm run cf-typegen
npm run dev
```

Wrangler prints the local preview URL (the default configuration uses `http://localhost:8787`). Local Worker development still calls the configured Cloudflare Workers AI binding; check your account's current usage and pricing before repeated testing.

### Deploy

```bash
npm run deploy
```

Review `wrangler.jsonc` and authenticate Wrangler with the Cloudflare account you intend to use before deploying. Deployment behavior and account requirements are governed by Cloudflare's current documentation.

## Project structure

```text
public/
  index.html      Chat UI and its styles
  chat.js         Browser state, request handling and SSE rendering
src/
  index.ts        Worker routes, prompt, model and AI request
  types.ts        Worker environment and message types
test/             Worker tests
wrangler.jsonc    Worker, assets and AI binding configuration
```

## Customization

- **Model:** edit `MODEL_ID` in `src/index.ts`; select a model supported by your account using the [Workers AI model catalogue](https://developers.cloudflare.com/workers-ai/models/).
- **System prompt:** edit `SYSTEM_PROMPT` in `src/index.ts`.
- **Interface:** adjust the CSS variables near the top of `public/index.html`; the main layout and behavior are in `public/chat.js`.
- **AI Gateway:** the source includes a commented gateway block in `src/index.ts`. To opt in, create a gateway in Cloudflare, configure its ID and options in that block, and consult the [AI Gateway docs](https://developers.cloudflare.com/ai-gateway/). It is not active in the default setup.

## Checks and logs

Use the scripts declared in `package.json`:

```bash
npm run check
npm test
```

To follow logs for a deployed Worker, use Wrangler's tail command:

```bash
npx wrangler tail
```

## Credits and license

This project follows the Cloudflare Workers / Workers AI platform and keeps links to their official documentation. The current `src/index.ts` includes an `@license MIT` notice, but this repository does not contain a root `LICENSE` file. Confirm the intended repository-wide license before redistributing; this README does not add or alter licensing terms.
