# FrontDesk AI: architecture

This page describes version 1.8.4.0, the version on the live link.

FrontDesk AI is a front desk for a clinic: a patient chat at `/` and a staff page at `/staff`. It is a static
site with seven small server functions and no build step. A rules engine in the browser answers each question
from the clinic's own file, opens a ticket for it and hands anything it must not answer to a person. A
language model may reword a file answer, and a guard checks its wording against the file. Messages, tickets
and the edited clinic file are kept in Postgres on the server, so staff on any device see the patients'
questions: the last 30 minutes without names or numbers with no code, every ticket in full with the clinic's
desk code. Each browser also keeps its own copy
([where data is kept](docs/data-model.md#where-data-is-kept)).

## Context

![System context](docs/diagrams/c4-context.svg)

A patient asks; staff answer what the assistant passes on. The system reaches four outside services: the
Postgres store, OpenRouter for wording and voice, the browser's own speech services, and Google Fonts.
WhatsApp, Google Maps and the phone are plain links the patient may tap.

## Containers

![Containers](docs/diagrams/c4-container.svg)

The browser holds the two pages and their scripts. The host serves the static files and runs the server
functions. Four of the functions reach the store through one module, `api/_store.js`; three reach OpenRouter.

## Components

![Components](docs/diagrams/c4-component.svg)

`core.js` is shared by both pages and is also loaded by `api/chat.js`, so the server and the browser run the
same guard. Every later feature is its own file that hooks the base from outside: `staff/tools.js` only
watches the ticket queue, `staff/form.js` writes only to the JSON box, `compact.js` drives the existing
controls, and `sync.js` and `shared.js` leave at once on a page that has neither the message box nor the
ticket queue.

## Components of the staff page

![Components of the staff page](docs/diagrams/c4-staff.svg)

The staff page loads `core.js`, the three `staff/` scripts, `sync.js` and `shared.js`. The picture above shows
the patient chat; this one shows the same shared parts as the staff page uses them.

### Components on the server

![Components on the server](docs/diagrams/c4-server.svg)

The routes in `api/` are drawn on their own. Four of them reach the store through `api/_store.js`, and three
reach OpenRouter.

## The files

| File | Job |
| --- | --- |
| `index.html` | The patient chat page |
| `core.js` | The clinic file, the rules engine, the guard, tickets, languages and theme; exposes `window.FD` |
| `chat.js` | The chat: sending, the model step, voice, Listen, the call-back form, the Clinic info panel, `?q=` |
| `private.js` | Hides card, Aadhaar, PAN, one-time code, CVV and PIN numbers in a patient's words. Loaded by the chat page and by the ticket and message routes |
| `unsent.js` | One line under a ticket that needs a person and has not reached the server after 15 seconds, with the number to call; taken away when the ticket is sent |
| `layout.js` | Pins the clinic panel beside the chat from 1024 px |
| `compact.js` | The "+" menu, and on a phone the strip with language, theme and emergency |
| `callback-ask.js` | One line above the call-back form while no phone number is known |
| `examples.js`, `examples.css` | "See example answers" and "Clear examples", one button: asks the rules engine twelve questions in each of three languages through `window.FDChat`, a small hook in `chat.js`, shows the replies under a heading for each language, and clears them again; the tickets carry `example: true`, which `sync.js` and `shared.js` leave out of what they send |
| `briefcard.js`, `briefcard.css` | After "See example answers" has finished, reads the English replies the page has just drawn in the conversation (each reply, its ticket number and status, its label) and puts the card "Brief checks, run just now on this page" right after the conversation: seven lines, PASS or CHECK, each with the fact it read, and "Hide these checks". It writes the summary to the status line through `window.FDSeen`. It holds no prepared reply and stores nothing; "Clear examples" and New chat take the card away |
| `mark-link.js` | The brand mark in the top bar opens `https://sai4b.com` in a new tab |
| `sync.js` | Mirrors tickets to `/api/tickets`, and starts no new round once the page is being left (hidden, or a press on the link to the staff page); on the staff page, the open view without a code, the "Desk code" box and "Show tickets from all devices"; exposes `window.FDSync` |
| `shared.js` | The clinic file from `/api/clinic`, messages to `/api/messages`; exposes `window.FDShared` |
| `seen.js`, `seen.css` | Loaded by both pages: the status line `#fd-status` under the top bar, the first text after the skip link, which says in English, Hindi or Telugu what a press did (light and dark, the skip link, Helpful and Not helpful, a phone link, a link that opens a new tab) and stays until the next press; on a phone, the Clinic info panel opened below the top bar |
| `styles.css`, `brand.css`, `layout.css`, `compact.css` | Base styles; brand palette and fonts; the wide layout; the phone chat and the desktop composer, where a quick reply changes colour under the pointer and does not move |
| `reach.css` | Loaded by both pages: the line under a reply that names its ticket, the message box's highlight after the skip link, the first four quick replies whole on a 375 px phone, the link in the empty staff list |
| `clinic-data.json` | The shipped clinic file |
| `icon.svg`, `brand-mark.svg` | The page icon and the brand mark |
| `staff/index.html` | The staff page |
| `staff/staff.js` | The ticket queue, the reply box, "Clear all tickets" with Undo, the clinic JSON editor |
| `staff/tools.js` | Search, filters, sort, figures, "Export CSV", ready-made replies, the private note, urgent alerts, the optional staff name on a reply |
| `staff/form.js` | "Edit with a form", generated from the JSON box |
| `staff/tools.css`, `staff/form.css` | Styles for the two staff add-ons |
| `api/_store.js` | Not a route. Chooses the store, creates the tables, reads and writes tickets, messages and the clinic file, counts requests |
| `api/_guard.js` | Not a route. Counts the voice calls of one caller in a minute, and writes the private error log |
| `api/health.js` | Says whether the store answers and whether a model key is set |
| `api/chat.js` | The wording step: one model call, then the guard |
| `api/tickets.js` | Reads and merges tickets; gives the open view of the last 30 minutes to a caller with no code |
| `api/messages.js` | Stores and lists a chat's messages |
| `api/clinic.js` | Returns the clinic file in use; saves or resets it, for 2 hours when saved with no code |
| `api/transcribe.js` | Backup voice input: a recorded clip to text |
| `api/tts.js` | Backup voice for Listen: a reply to audio |
| `package.json`, `package-lock.json`, `VERSION`, `.vercelignore` | One dependency (`@neondatabase/serverless`), Node 20 or later; the version number; what stays off the site |

The chat page loads `core.js`, `private.js`, `chat.js`, `layout.js`, `sync.js`, `shared.js`, `unsent.js`, `compact.js`,
`callback-ask.js`, `mark-link.js`, `examples.js`, `seen.js`, `briefcard.js`. The staff page loads `core.js`, `staff/staff.js`, `staff/tools.js`,
`staff/form.js`, `sync.js`, `shared.js`, `mark-link.js`, `seen.js`.

## The routes

Every JSON reply carries `Cache-Control: no-store`. Limits are per caller address per minute.

| Route | Methods | Who may call | Limit |
| --- | --- | --- | --- |
| `/api/health` | GET | Anyone | None |
| `/api/chat` | GET (warm-up), POST | Anyone | 60 POST, or `FRONTDESK_CHAT_PER_MINUTE` |
| `/api/tickets` | GET, POST | A browser with its key (`x-patient-key`) for its own tickets; the desk code (`x-desk-code`) for every device's in full; anyone with no code for the open view (below) | 240 GET, 120 POST; 30 POST with no code |
| `/api/messages` | GET, POST | A browser with its key; the desk code may read | 240 GET, 120 POST |
| `/api/clinic` | GET, POST | GET anyone; POST anyone, kept with the desk code and for 2 hours with no code | 240 GET, 120 POST; 20 POST with no code |

A wrong desk code is refused with 401, and a code sent while the server has none set with 403.

**The open view.** A GET of `/api/tickets` with no desk code and no browser key answers
`{ "view": "open", "tickets": [...] }`: every device's tickets created or changed in the last 30 minutes, with
`contactName` and `contactPhone` emptied (such a ticket carries `contactHidden: true`), no staff name on a reply
and no owner hash. A POST with neither code nor key may change only those tickets: up to 3 new staff replies per
request, each with no staff name and at most 2,000 characters, and the status moved forward to `answered` or
`closed`. It never creates a ticket, and tickets it may not touch are left out of the answer, not refused.

**A clinic save with no code.** A POST of `/api/clinic` with no desk code is checked like any save (a bad file is
400 and names the part) and then serves every device for 2 hours, after which the shipped file returns; a reset
with no code puts the clinic's own file back for every device. When staff have saved a file with the desk code, that
file is kept inside the open one (`_desk`, never sent out) and is the one that returns; with none, it is the shipped
file. GET adds `open: true` while such a file is in use. A
save with the desk code stays until it is changed.
| `/api/transcribe` | GET, POST | Anyone | 20 POST; over it the answer is 200 with no text and the reason |
| `/api/tts` | GET, POST | Anyone | 20 POST; over it the answer is 200 with no audio and the reason |

The request and reply of the wording route are in [the wording route](docs/schema/api-chat.md).

## How an answer is made

1. The message goes to `FD.answer` in the browser. The rules run in a fixed order: emergency, a rule change
   wrapped round a symptom, a rule change or discount, medical, a doctor the file does not hold, booking,
   greeting, an answer from the file, and last "not sure". A question that asks for several things gets the short
   facts first and the price list last. A file answer with a treatment beside it that the file does not name gets
   the answer, then the not-sure reply, and a ticket "needs human". A discount asked with a priced service gets the
   polite no and then the listed price.
2. Only a file answer may go to `/api/chat`. The model rewords the draft; the guard runs on the server and
   again in the browser. With no key, a slow model or a rejected reply, the patient sees the engine's own
   text.
3. A card, identity or one-time number in the question is hidden first (`private.js`). A ticket is made for the
   question and saved in this browser. `sync.js` sends it to `/api/tickets`, and
   `shared.js` sends the question and the reply to `/api/messages`.
4. Before an answer, `shared.js` fetches the clinic file from `/api/clinic`, waiting 2 seconds at most. An
   emergency never waits.
   A ticket that needs a person and has not reached the server after 15 seconds gets a line that says so, with the
   number to call (`unsent.js`).
5. When the chat page opens, `sync.js` asks for news of its tickets at once, in one call, then again from four
   seconds. A ticket is sent only when it is new or has changed here: the browser keeps a mark of what the
   server already holds. A send and an ask for news never go in the same round.
   While the chat waits for a reply, it asks every 2.5 seconds for 10 minutes after its
   last change, then once a minute up to 30 minutes. The staff page asks every 5 seconds. In the open view it
   keeps the tickets it showed when the page loaded up to date and adds no new ones until the page is reloaded.

The step-by-step flows, each with its diagram, are in [the journeys](docs/journeys.md).

## Hosting

![Deployment](docs/diagrams/deployment.svg)

The site is hosted on Vercel: static files plus the functions in `api/`. There is no routing file; each file
in `api/` is a route, and a leading underscore keeps `_store.js` and `_guard.js` from being one. The store is Postgres on
Neon. How to run and release it is in [the implementation plan](IMPLEMENTATION-PLAN.md#release-it); why each
technology was chosen is in [the tech stack](TECH-STACK.md#choices).

| Environment variable | Use |
| --- | --- |
| `DATABASE_URL` | The Postgres store. When set, it is the store. |
| `FRONTDESK_DESK_CODE` | The clinic's desk code. Empty means nobody can read every device's tickets in full or keep a clinic file beyond 2 hours; the open view still works. |
| `OPENROUTER_API_KEY` | The model key. Without it the three model routes answer 200 with no text or audio and the reason "no key", and the chat uses the engine's own text. |
| `OPENROUTER_MODEL`, `OPENROUTER_AUDIO_MODEL`, `OPENROUTER_TTS_MODEL` | Optional model ids for wording, transcription and speech |
| `FRONTDESK_CHAT_PER_MINUTE` | Optional request limit for `/api/chat` |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | The Redis fallback store, used only when `DATABASE_URL` is not set; when set, they also hold the request counts |

When the store cannot be reached, `/api/tickets`, `/api/messages` and `/api/clinic` answer 200 with
`unavailable: true` and the reason, `sync.js` and `shared.js` go quiet and try again later, and both pages work
from the browser's own copy. The page never cancels a request: after its time it stops waiting and lets the
request finish, and it sends with keepalive so a request survives a link being pressed, so a browser's log shows
no failed request. The staff page says so under the
ticket list and under the clinic file editor.

## Security and privacy

- Keys stay on the server. The model key, the store address and the desk code are environment variables; none
  is in the code or in a reply.
- A browser proves itself with a private key it makes once. The server stores only the SHA-256 hash of that
  key as the owner of a ticket or chat. The desk code is compared in constant time over hashes.
- A patient's browser can read and change only its own tickets and chat. Anyone who opens the staff page
  without the desk code sees every device's tickets of the last 30 minutes, without names, phone numbers or
  staff names, and may reply to them and move their status forward; the patient's small print says so once
  the server holds the chat. The desk code shows every ticket in full. A clinic file saved without the code
  serves every device for 2 hours; with the code it stays. Staff cannot create tickets.
- The model receives the draft answer, its facts and the clinic file, not the patient's message. OpenRouter
  (`openrouter.ai`) is called from the server only, with `https://frontdesk-ai.vercel.app` as the referer
  header.
- Other outside addresses: `fonts.googleapis.com` and `fonts.gstatic.com` on page load; `wa.me`,
  `web.whatsapp.com` and `www.google.com/maps/search/` only when the patient taps the link; `sai4b.com` as a
  plain link.
- SQL is written as tagged templates only, so values are always parameters.
- `/api/transcribe` and `/api/tts` need no key from the caller and start at most 20 paid calls a minute for one
  caller. The limit on spending is set on the key at OpenRouter.
- Card, Aadhaar, PAN, one-time code, CVV and PIN numbers in a patient's words are hidden in the browser before a
  ticket is kept, and again on the server before anything is stored.
- A failure behind a calm answer is written to the host's private log as the route and the kind of error only.

## Switching the AI off

Anyone who looks after the site can do this without knowing the code.

1. In the hosting's settings for this site, open the environment variables and remove `OPENROUTER_API_KEY`.
2. Deploy the site again, so the change takes effect.
3. Open `/api/health` on the live link. `ai` now reads false.
4. Ask the chat "What time do you open on Saturday?". The hours come back with "Answered from the clinic file".

Every answer stays the same, because the rules find it. What stops is the rewording, the backup for a browser that
cannot listen, and the backup voice. Putting the key back and deploying again switches them on.

What a patient is told about their data is in [the README](README.md#privacy).

## Accessibility

Both pages have a light and a dark theme, follow `prefers-color-scheme` and `prefers-reduced-motion`, and
have a skip link ("Skip to the message box"). It shows at the top left on keyboard focus; at rest, where the browser
can anchor it, it is a transparent 44 px square over the left end of the message box, so a pointer can click it too.
The message box is not focused when the page loads, so the first Tab lands on the skip link; using it puts the cursor
in the box and highlights the box for about 2 seconds. The chat is laid out for a phone up to 767 px, a desktop from
768 px, and with the clinic panel pinned from 1024 px.

## Languages

"Open now", "Closed now" and the next opening follow the clinic's own clock (`clinic.time_zone` in the clinic file,
India's time without it) and its holiday line on a national holiday with a fixed date.

English, Hindi and Telugu. A message in Devanagari or Telugu script is answered in that language; a message in
English letters is answered in the language chosen on the page. Every fixed reply exists in all three. Voice
input and Listen use the browser's own speech first, then `/api/transcribe` and `/api/tts`.

## Known risks

See [known limits](REPORT.md#known-limits).
