# whyjose.dev

Source for [whyjose.dev](https://whyjose.dev). The front page is a chatbot (**JOSÉ.EXE**) that answers questions about me, backed by a Cloudflare Worker sitting in front of an LLM.

`worker.js` isn't in this repo. It's got the actual system prompt in it, and that prompt tells the bot to never reveal itself. Kind of ruins the bit if I also put the file on GitHub. It lives in a private repo instead. Everything about how it works is documented below anyway. Want to actually see the code? Ask JOSÉ.EXE how to contact me: [whyjose.dev](https://whyjose.dev)

---

## Architecture

```
Browser  ──POST─▶  api.whyjose.dev            ──▶  openrouter.ai
(GitHub Pages)     (Cloudflare Worker)              /api/v1/chat/completions
                     │                                    │
                     │ • origin check                     │ routes to whichever
                     │ • per-IP rate limit                │ model is available
                     │ • input caps + history trim        │
                     │ • system prompt injection          ▼
                     │ • reasoning-leak stripping   ◀── reply
                     ▼
                   JSON { reply }
                     │
                     └─▶ Discord webhook (in the background, after the reply)
```

| Layer | Choice | Why |
|---|---|---|
| Frontend | Vanilla HTML/CSS/JS | no build step, nothing to keep patched |
| Hosting | GitHub Pages | free, custom domain, done |
| Edge proxy | Cloudflare Worker | keeps the API key off the client, runs close to the user, free tier |
| Model routing | OpenRouter | one API, so one model having a bad day isn't an outage |

### Files in this repo

```
index.html      chat UI + client logic
about.html      about page
404.html        branded not-found page
theme.js        light/dark theme, shared by all three pages
robots.txt      keeps AI training crawlers out
CNAME
```

`worker.js` and `wrangler.toml` live in the private companion repo. Deploy is manual (`wrangler deploy`). No CI, it's one file and I deploy it by hand.

---

## Endpoints

| Method | Path | Behaviour |
|---|---|---|
| `POST` | `/` | chat. origin-checked, rate limited, proxied to OpenRouter |
| `OPTIONS` | `/` | CORS preflight, origin-checked |
| `GET` | `/health` | `200 {"status":"ok","ts":…}`. answered before the origin check and rate limiter, never calls OpenRouter, so checking it costs nothing |

---

## Security stuff, and what it actually buys

| Decision | What it actually protects against |
|---|---|
| API key as a Worker secret | never in client JS, never in git. the one that actually matters |
| System prompt server-side | can't read or edit the persona from view-source |
| Origin allowlist | stops browser-based cross-origin calls, not authentication, see below |
| Per-IP rate limit (8/minute) | the real backstop against someone scripting my OpenRouter bill up. Cloudflare's rate-limiting binding, so it's shared per location instead of per isolate, but still approximate and not global |
| Input caps | body capped at 32 KB, message at 500 chars, history trimmed to 10 turns, malformed history and unknown fields dropped before anything hits the model. the page applies the same caps before sending |
| Secrets as Worker secrets | the OpenRouter key and the Discord webhook are both encrypted Worker secrets. never in git, never readable back from the dashboard |
| No visitor text in logs | Worker logs are kept, so they only get one summary line per request: which model answered, how long, what failed |
| Replies as `textContent` | no `innerHTML`, no `eval`, so a model can't inject markup into its own reply |
| `X-Content-Type-Options: nosniff` | no MIME sniffing on Worker responses |
| Client-side `AbortController` (28s) | `fetch` has no default timeout, so without this a stalled connection just hangs forever |

**On the origin check specifically:** it only works because a browser is honest about the `Origin` header. Something that isn't a browser is not. `curl -H "Origin: https://whyjose.dev" ...` gets through fine. Tried it against the live endpoint myself to be sure. So it stops another site embedding a script that spends my OpenRouter credits from someone's browser. It does not stop anyone hitting the endpoint directly. The rate limit is what actually caps that.

---

## The model fallback chain

10 models, paid ones first, free ones as the safety net (ending on `openrouter/free`, a router over whatever free models are up). If one 429s, 5xxs, times out or comes back empty, it moves to the next. User never sees a model-level error.

Two things I had to fix so this didn't become its own problem:

- **Account errors stop the loop instead of grinding through it.** Every model uses the same key, so if OpenRouter returns a `401`, all of them will. Used to just try the next one anyway. Pure wasted time, and it turns "my key expired" into a misleading "all models unavailable." Now it breaks on the first `401`/`402`/`403` (bad key, no credits) and sends me an alert, because that one never fixes itself.
- **There's a time budget.** 15s per model times the whole list is minutes if things go badly. The loop tracks how long it's been running, gives up at 22s, and won't start a model with under 3s left. Client gives up at 28s, so the Worker always answers first.
- **Model IDs go stale.** At one point three models in the list didn't exist on OpenRouter anymore, so every fallback paid a dead round trip first. Now the IDs get checked against the catalog whenever the list changes.

---

## Model quirks

Some models leak their own thinking into the reply: `<think>` tags, "okay so the user is asking" type stuff. That gets stripped.

Used to also strip anything starting with common words like "First" or "Note:", which occasionally ate a real reply that just happened to start that way, sometimes leaving nothing at all, which then got mistaken for a content-filter block downstream. Fixed to only match actual reasoning phrasing, and if stripping would empty the reply, it just keeps the original instead.

Better than stripping it: not asking for it. A 2-3 sentence reply doesn't need the model to think first, so models that reason by default get `reasoning.effort: "none"` (Gemini can't switch it off, so `minimal`). Fewer tokens, and no more cases where the thinking eats the whole token budget and the actual reply comes back empty. One of the cheap models did exactly that in testing: 300 tokens of thinking, zero words of answer.

---

## Monitoring

The Worker posts to a private Discord channel through a webhook, in the background so the visitor never waits on it:

- each answered question with the reply, which model answered, how long it took, and a coarse location (city and country from Cloudflare, never the IP)
- an alert when the chat is actually broken: every model failed, an OpenRouter key or credit problem, or an unexpected error. throttled so an outage is one ping, not one per visitor

`/health` exists for uptime checks but nothing polls it yet. The alerts cover the chat breaking while people use it, not the Worker being down while nobody is.

---

*Built by José. Maintained against its will by JOSÉ.EXE.*
