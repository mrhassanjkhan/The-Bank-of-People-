# Bank of People — source export

This ZIP contains the editable web-app source, configuration, and dependency lockfile. It is not an APK, iPhone app package, or real banking service. All balances, transfers, cards, and investments in this prototype are simulated in the browser.

## Run locally

1. Install Bun or Node.js and npm.
2. Extract this folder and open a terminal in it.
3. Install dependencies: `bun install` (or `npm install`).
4. Start the development app: `bun run dev` (or `npm run dev`).
5. Open the local address printed in the terminal.

## AI features

Assistant chat, receipt reading, and speech transcription require a valid `LOVABLE_API_KEY` set as a **server-side** environment secret. Copy `.env.example` to `.env` for local development and add your own authorized key there. Never put a private key in browser code or a `VITE_` variable. Outside Lovable, the AI service may need to be configured for the provider available to you.

## Importing into another editor or host

Extract the ZIP and open the folder in your editor. For Lovable or another Git-based editor, put the extracted project in a Git repository and import that repository. The app uses TanStack Start, React, TypeScript, and Tailwind CSS; a host must support its server-rendered app and API routes, or the deployment settings may need adapting.

## Important

This is a demo only: it does not connect to real bank accounts, move real money, or execute real trades. Local account data is stored in the browser on that device.
