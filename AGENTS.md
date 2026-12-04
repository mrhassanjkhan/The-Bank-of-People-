<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Bank sandbox state lives in the browser (src/lib/bank-store.tsx); the AI route only receives a validated snapshot and returns proposals — money only moves after the customer approves on screen. Why: human-in-the-loop by construction, no real accounts.
- Approval thresholds and loan rules live in src/lib/policy.ts with tests in policy.test.ts. Why: one testable source of banking rules.
- Voice: mic records WAV and sends it to /api/transcribe (server speech-to-text); speaker uses the browser's built-in speech. Why: keeps the API key server-side and reading replies aloud costs nothing.
