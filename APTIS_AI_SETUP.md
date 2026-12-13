# Aptis AI Coach

This repository contains a standalone Aptis practice page and a Cloudflare Worker backend.

## Files

- \`aptis-ai.html\`: independent Speaking/Writing practice interface
- \`worker/src/index.js\`: server-side OpenAI integration
- \`worker/wrangler.toml\`: Cloudflare Worker configuration

The existing six-day planner remains at \`index.html\`. It links to the new practice page.

## Deploy the AI backend

The static GitHub Pages site cannot safely store an OpenAI API key. Deploy the Worker separately; the key is stored as a Cloudflare secret and is never placed in browser code.

1. Create or sign in to a Cloudflare account and install Node.js on your computer.
2. Open a terminal in the \`worker\` folder.
3. Run \`npx wrangler login\`.
4. Add the OpenAI key as a secret: \`npx wrangler secret put OPENAI_API_KEY\`.
5. Create a private app access code of your own and add it: \`npx wrangler secret put APP_TOKEN\`.
6. Deploy: \`npx wrangler deploy\`.
7. Copy the deployed Worker URL (for example, \`https://aptis-ai-grader.<your-subdomain>.workers.dev\`).
8. Open the GitHub Pages site, go to **Aptis AI 채점실 → 연결 설정**, paste the Worker URL and the same app access code, then test the connection.

Do not paste either secret into GitHub source files, HTML, chat messages, or screenshots. If a key is exposed, revoke it and create a new one.

## Security and privacy

- OpenAI requests are made by the Worker; the OpenAI API key is not sent to the browser.
- The Worker accepts requests only from the configured GitHub Pages origin and requires the app access code.
- Audio is sent to OpenAI for transcription only when the learner presses the Speaking evaluation button. The Worker does not save the audio or transcript.
- The page keeps the writing draft and recent score summaries in the current browser's local storage. Use the clear-history button on shared devices.
- Keep recordings short. The UI limits recordings to two minutes and the Worker rejects files larger than 20 MB.
- Do not include names, school details, addresses, or other personal information in practice answers.

## What the scores mean

The AI returns four practice dimensions, each from 0–5, for a total from 0–20. These are learning estimates, not official Aptis scores. Speaking is assessed from the transcript; this implementation does not claim to measure pronunciation, accent, intonation, or stress.
