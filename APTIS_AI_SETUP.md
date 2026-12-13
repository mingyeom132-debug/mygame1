# Aptis AI practice integration

The original six-day study planner remains the main page at \`index.html\`. Speaking recording and AI evaluation are embedded immediately below the 10 expected Speaking Part 1 questions in Day 1's details. Writing answer boxes with live word/character counts and AI feedback are embedded directly below the writing-length guidance for Part 1–2 and Part 3–4.

## Files

- \`index.html\`: six-day planner with inline Speaking recording, Writing word counts, and AI feedback controls.
- \`worker/src/index.js\`: Cloudflare Worker backend for OpenAI transcription and evaluation.
- \`worker/wrangler.toml\`: Worker configuration.

## Deploy the AI backend

GitHub Pages cannot safely store an OpenAI API key. Deploy the Worker separately; the key remains a Cloudflare secret.

1. Create/sign in to Cloudflare and install Node.js.
2. Open a terminal in the \`worker\` directory.
3. Run \`npx wrangler login\`.
4. Set the OpenAI API key: \`npx wrangler secret put OPENAI_API_KEY\`.
5. Create a private access code and set it: \`npx wrangler secret put APP_TOKEN\`.
6. Deploy: \`npx wrangler deploy\`.
7. Copy the Worker URL, e.g. \`https://aptis-ai-grader.<your-subdomain>.workers.dev\`.
8. Open the planner's **AI 채점 연결 설정**, enter the Worker URL and app access code, save, then test the connection.

Never put API keys in HTML, GitHub source, chat messages, or screenshots.

## Features and limitations

- Speaking: record the answer under the 10 expected questions, replay it, and request AI transcription plus feedback.
- Writing: type directly below each writing-length guide; word and character counts update immediately and the answer can be submitted for AI feedback.
- Scores are learning estimates, not official Aptis scores.
- Speaking feedback is based on the speech-to-text transcript. It does not claim to measure pronunciation, accent, intonation, or stress.
- Audio is sent for transcription only after the user clicks AI grading. The Worker does not persist recordings or transcripts.
- Writing drafts are saved locally in the current browser. Clear them on shared devices.
- Do not include names, school details, addresses, or other personal information in practice answers.
