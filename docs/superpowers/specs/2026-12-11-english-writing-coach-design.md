# English Writing Coach — short design

## Intent
Fairuz's English is weak. He wants a phone-friendly app that improves his daily writing. "BI" = Bahasa Inggeris. He chose real AI correction (option B), not offline lessons only.

## Goals
- Write a short text, get corrected text back plus simple explanations of each mistake.
- Explanations in very simple English (optional Malay hint line).
- Daily streak and a "my common mistakes" list kept on the device.
- Daily writing task based on his real work (customer WhatsApp replies, Shopee/Instagram product posts).

## Non-goals
- No login, no accounts, no database. No grammar course.

## Anti-goals
- Never put the secret key in the website code.
- Never make the app hard to use for a weak-English reader (short words, big buttons).

## Constraints
- Site is static GitHub Pages (repo fairuzone.github.io). A tiny server is needed for the Claude call.

## Approaches
- A. Offline lessons/prompts only: free, but cannot check his writing. Rejected by user.
- B. AI correction via small proxy server: real feedback, small running cost. **Chosen.**
  - B1 (my call): Cloudflare Worker holds the secret, calls Claude (cheap Haiku-class model), rate-limited. App lives at `/write/` as a PWA, in the style of `/pulse/`.
  - B2: other hosts (Vercel etc.): same idea, more setup. Not chosen.

## Design
- `write/index.html` (+ manifest, icon, service worker, like pulse): text box, "Check my writing" button, result with corrected text, list of mistakes (wrong -> right -> short reason), one tip.
- `worker/`: accepts text, adds a fixed teaching prompt, returns JSON. Limits: max length, per-visitor rate limit, only accepts requests from his site.
- Local storage: streak, history, mistake counts.
- My calls (not yet agreed): Worker + Haiku model; simple English with optional Malay hint; shop-focused daily tasks.

## Left to the builder
Visual style, exact prompt wording, rate-limit numbers.

## Needed from Fairuz later
A Claude API account key (he adds it himself as a Worker secret) and a free Cloudflare account to deploy the Worker.
