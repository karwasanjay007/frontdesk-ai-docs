# FrontDesk AI: tech stack

This page describes version 1.8.4.0, the version on the live link.

The rule behind every choice: the cheapest ready-made part that meets [the requirements](PRD.md#requirements),
and nothing that can stop an answer. The answer is worked out in the browser from the clinic file. Every
service below adds to that answer or shares it, and the pages keep working when a service is missing. How the
parts fit together, with the diagrams, is in [the architecture](ARCHITECTURE.md).

## Choices

| Part | What is used | Why | What it costs |
| --- | --- | --- | --- |
| Pages | Plain HTML, CSS and JavaScript. No framework and no build step. The chat page is at `/`, the staff page at `/staff` | Two screens need nothing more, and the ids kept stable for automated tests stay under direct control | Nothing |
| Answer rules and the guard | Plain JavaScript in `core.js`, run in the browser. The server loads the same file to check the model's text | The answer is ready at once and is the same with and without the AI model | Nothing |
| Server | Seven small Node.js functions in `api/` (Node 20 or later), each a route | The only safe place for a key, and the only place rules about who may read a ticket can be enforced | Nothing on the host's free plan |
| Store | Postgres on Neon, reached through the one package the product depends on, `@neondatabase/serverless`. Plain SQL as tagged templates, so a value always travels as a parameter. Used when `DATABASE_URL` is set | Tickets, messages and the clinic file are shared by every device, in three small tables | Nothing on the free plan |
| Store, fall-back | When `DATABASE_URL` is not set and a Redis address and token are (`KV_REST_API_URL` or `UPSTASH_REDIS_REST_URL`, with `KV_REST_API_TOKEN` or `UPSTASH_REDIS_REST_TOKEN`), the same routes use Redis over its REST interface. With neither, the ticket and message routes answer 503, the clinic route returns the shipped file, and each page works from its own browser | The product can be hosted where only one kind of store is on offer, or none | Nothing on a free plan |
| AI model | OpenRouter, model `deepseek/deepseek-v4.1-flash` unless `OPENROUTER_MODEL` names another. Reasoning off, temperature 0, one attempt, 8 seconds in all. It rewords a drafted answer and is never sent the patient's message | Low cost and quick with reasoning off. The model can be changed without a code change | Pay per use |
| Voice in | The browser's own speech recognition first. If it does not answer, a short recorded clip goes to OpenRouter, model `google/gemini-2.5-flash-lite` unless `OPENROUTER_AUDIO_MODEL` names another | The browser's service is free but fails on some devices and networks | Nothing, or pay per use for the backup |
| Voice out | The browser's own voice first. Where it has none for the language, the reply's text goes to OpenRouter, model `openai/gpt-audio-mini` unless `OPENROUTER_TTS_MODEL` names another | Some browsers have no Hindi or Telugu voice | Nothing, or pay per use for the backup |
| In the browser | localStorage for this browser's own copy and its settings, sessionStorage for the desk code | The pages work when the store cannot be reached | Nothing |
| WhatsApp, Call, Directions | Plain links built from the clinic file: `wa.me` on a phone, `web.whatsapp.com` on a computer, `www.google.com/maps/search/` for Directions | No account and no key | Nothing |
| Fonts | Google Fonts, from `fonts.googleapis.com` and `fonts.gstatic.com`: Baloo 2, Noto Sans, Noto Sans Devanagari, Noto Sans Telugu, Fraunces, Inter | Hindi and Telugu replies render properly on every device | Nothing |
| Hosting | Vercel: static files plus the functions in `api/`, one project | Free, HTTPS, and no settings file is needed | Nothing on the free plan |
| Tests | Playwright scripts and plain Node.js scripts in `tests/` | They drive the pages in a real browser, through the same ids | Nothing |

The tables, the browser keys and how long each thing is kept are in
[the data model](docs/data-model.md#where-data-is-kept). The files are in
[the architecture](ARCHITECTURE.md#the-files), and the hosting set-up in
[the architecture](ARCHITECTURE.md#hosting).

## Monthly cost

| Item | Cost a month |
| --- | --- |
| Hosting, free plan | $0 |
| Postgres on Neon, free plan | $0 |
| AI model through OpenRouter | pay per use, at the provider's list price for the model |
| Voice backups through OpenRouter | pay per use, only when a browser's own speech fails |
| Fonts, links, browser storage, tests | $0 |

Only an answer taken from the clinic file is sent for rewording. Emergency, medical, refusal, booking, not-sure
and ask-for-a-person replies never reach the model, so they cost nothing. With no key at all the product costs
nothing to run.

## The models, their price and what was tried

List prices per million tokens, read from the provider's public list on 22 December 2026.

| Model | Job | Price in, out | Time limit | Tried by |
| --- | --- | --- | --- | --- |
| `deepseek/deepseek-v4.1-flash` | Rewords an answer | $0.13, $0.59 | 8 seconds, then the clinic's own text | `guard-langs-live`: 20 of 20 Hindi and Telugu answers worded and passed by the guard |
| `google/gemini-2.5-flash-lite` | Turns a recorded clip into text | $0.10 ($0.30 for sound), $0.40 | 12 seconds | `voice`: one recorded question |
| `openai/gpt-audio-mini` | Reads a reply aloud | $0.60, $2.40 | 15 seconds | checked by hand |

One reworded answer sends the clinic file and the draft, about 1,500 tokens, and gets back about 150. That is about
$0.0003, or 3,000 reworded answers for a dollar. It is an estimate from the size of the file, not a bill. No second
model was compared; `OPENROUTER_MODEL` changes the model without a change to the code, and `guard-langs-live` is the
test to run on the new one.

## How many people it is sized for

It is sized for one clinic with one or two staff pages open in the day and some hundreds of questions a day. What
gives way first is the hosting's free plan, 1,000,000 requests in 30 days. An open staff page asks for news every 5
seconds, 720 requests an hour, so one page open 10 hours a day for 26 days uses about 187,000. Five such pages would
use nearly all of it. The step then is a paid hosting plan or a longer gap between asks; nothing else has to change.

The hardest choice to take back is the shape of a ticket and of the clinic file, because browsers and the store both
hold them. New fields are added; none is renamed.

## Security in brief

- **Secrets.** `OPENROUTER_API_KEY`, `DATABASE_URL`, the Redis address and token, and `FRONTDESK_DESK_CODE`
  live only in the host's environment. None is in page code or in the repository. No route returns a key.
- **Who may read a ticket or a chat.** The browser that created it, with its private key, and staff who give
  the clinic's desk code, who see every ticket in full. Without a code, anyone sees the tickets of the last 30
  minutes with no name, phone number or staff name ([the open view](ARCHITECTURE.md#the-routes)). The server
  keeps a SHA-256 hash of the browser's key, never the key. The desk code is compared in constant time, and the
  full list of every device's tickets is closed until a code has been set.
- **What a caller may change.** A stored ticket's patient, question and first reply never change. Without a code
  a caller may only add staff replies and move a recent ticket's status forward. A clinic file saved with the
  desk code stays; one saved without it serves for 2 hours. A file with a part missing is refused.
- **SQL.** Every query passes its values as parameters and has a 6 second limit.
- **Limits.** Each route has a size limit on what it accepts, and counts requests per caller per minute. The two
  voice routes start at most 20 paid calls a minute for one caller.
- **Private numbers.** A payment card, Aadhaar or PAN number, a one-time code, a CVV or a UPI or ATM PIN in a
  patient's question is replaced by "[number hidden]" in the browser, and again on the server.
- **Errors.** When a service behind a calm answer fails, the server writes one line to the host's private log: the
  route and the kind of error, never a patient's words or a key.
- **The model's text.** It is shown only after the guard passes it, on the server and again in the browser:
  no number, name or promise that is not in the draft or the clinic file, and no link, payment address or amount of
  money that is not in the draft itself. A reply in Hindi or Telugu holds only the
  draft's own numbers and names the same days as the draft.
- **Dependencies.** One package on the server, its version fixed by `package-lock.json`. None in the pages.

What the product keeps about a patient, and for how long, is in [the README](README.md#privacy).

## Not used, and why

- **A framework or a build step.** Nothing it adds is needed for two pages.
- **An ORM.** Three small tables are read and written with a handful of plain SQL statements.
- **Named accounts and a sign-in page.** A patient should be able to ask at once, and the specification has
  the staff page open directly. One desk code shows the shared ticket list in full and keeps a clinic edit.
- **A model that answers on its own.** The run with the key removed would fail, and a model can invent a
  price. The rules answer first and the model only rewords.
- **Streaming the model's reply.** A reply filled in word by word could be read before it is complete.
- **A paid speech service as the first choice.** The browser's own speech is free and needs no key.
- **A service worker.** There is no offline cache; a chat that cannot reach the clinic is of no use.
- **A scheduler.** Nothing runs on a timer on the server. A ticket's age is worked out when the staff page is
  drawn.
- **The WhatsApp Business API.** A plain link needs no account and no approval.
