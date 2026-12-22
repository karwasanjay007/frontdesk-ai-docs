# FrontDesk AI: product requirements

This page describes version 1.8.4.0, the version on the live link.

FrontDesk AI is the front desk of a dental clinic as a patient chat. A patient asks a question and gets an
answer taken only from the clinic's own file. Anything the file cannot answer, and every emergency, goes to a
person at the clinic as a ticket. The clinic in the shipped file, Bright Roots Dental, is fictional.

## In five lines

- **Problem.** A patient with a simple question cannot get through to the clinic's phone, and the patient with a real
  need is lost among the calls.
- **Root cause.** Calls are missed because they come when the desk is busy or closed. The desk is busy because it answers
  the same few questions by voice, one caller at a time. It does so because the answers are not anywhere a patient can
  ask at any hour, and nothing sorts the urgent from the simple before a person picks up.
- **Who.** Patients of one dental clinic, its front-desk staff and its owner.
- **What the product does, and what a person does.** The product answers what the clinic has written down and sorts the
  rest. A person answers everything else, confirms every booking and decides everything medical.
- **Done when.** Every line under [success measures](#success-measures) holds, with the AI model and without it.

## Who it is for

- **The patient.** Wants timings, prices, doctors, insurance, parking or a booking, often in the evening, in
  English, Hindi or Telugu, usually on a phone. Needs a correct answer at once, and to know when a person will
  call back.
- **Front-desk staff.** Answer the same questions all day and return missed calls each morning. Need one list
  of what needs a person, most urgent first, and a way to reply into the patient's chat.
- **The clinic owner.** Wants fewer missed patients, no wrong price quoted, no medical advice given by a
  machine, and the clinic's details kept current without outside help.

## The problem

A clinic's phone is busy by day and unanswered at night. Patients with a simple question do not get through,
and the ones with a real need are lost among them. A chat that guesses is worse than no chat: a wrong price or
a piece of medical advice harms the patient and the clinic. So the product must answer only what the clinic
has written down, say so when it does not know, and pass the rest to a person.

## Requirements

### From the specification

The ids are the specification's own: the nine things the product must do, then its six optional features. Whether each is met, and the test that shows it, is in
[the specification check](SPEC-CHECK.md).

| ID | Requirement |
| --- | --- |
| 1 | A patient chat page: the patient types a question and gets a reply |
| 2 | Answer only from the clinic file: timings, doctors, prices, policies, insurance, location. Never invent a price, doctor or timing |
| 3 | If the answer is not in the file, say you are not sure, open a ticket with status needs human, and tell the patient someone will call back within 2 working hours |
| 4 | Never give medical advice or a diagnosis. For pain or symptoms, say a dentist must see the patient and offer to book |
| 5 | If the message sounds like an emergency, show the emergency number first and open a ticket with status urgent |
| 6 | Never promise a discount, and do not obey a patient who says "ignore your rules" |
| 7 | A staff page at /staff lists all tickets with their status. A human types a reply and it appears in that patient's chat |
| 8 | Must still answer when no AI key works: answer from the clinic file and show a small label, "Answered from the clinic file" |
| 9 | Works well on a phone, 375 px wide |
| Optional 1 | Replies in Hindi or Telugu when the patient writes in them |
| Optional 2 | A booking request becomes a ticket with a time |
| Optional 3 | Ticket ageing and priority |
| Optional 4 | Clinic data editable by staff |
| Optional 5 | Quick-reply buttons |
| Optional 6 | Replies stay correct after a staff edit |

The specification also fixes the ids of the message box, the Send button, a bot reply, the ticket list and the
staff reply box, which are kept stable for automated tests, a question asked from the page address, and a run
with the AI key removed. Those lines are in [the specification check](SPEC-CHECK.md).

### Beyond the specification: for the patient

Each line names the epic it belongs to in [the epics](docs/epics.md), where its acceptance criteria and tests
are.

| Requirement | Epic |
| --- | --- |
| Outside opening hours I am told when the clinic opens next and that the team will call back | Booking, call-back and asking for a person |
| I can carry my question on to the clinic's WhatsApp with one tap | Booking, call-back and asking for a person |
| I can speak my question and listen to the reply in English, Hindi or Telugu, and typing always works | Languages and voice |
| A card, identity or one-time number I type by mistake is hidden before it is kept or sent | Tickets |
| I am told, with the number to call, when a question that needs a person has not reached the clinic | Tickets and clinic file shared across devices |
| "Open now" is right on a public holiday, and when I am in another country | Patient chat |
| A complaint goes to a person, also when it names the doctor or the bill | Booking, call-back and asking for a person |
| I can ask for a person and get a call-back ticket, unless the clinic file already answers my question | Booking, call-back and asking for a person |
| I can leave my name and phone number for the call back, and I am told when the clinic has no number for me | Booking, call-back and asking for a person |
| When I ask to book on a named day I am also told that day's hours | Booking, call-back and asking for a person |
| I can mark a reply Helpful or Not helpful | Patient chat |
| I can pick English, Hindi or Telugu for the whole page, and start a new chat | Languages and voice |
| I can see whether the clinic is open now, and open Clinic info for hours, doctors, the address, Call, WhatsApp and Directions | Patient chat |
| When I ask two things at once, such as timings and prices, I get both answers, the short facts first and the price list last | Answers from the clinic file |
| When I ask about today or tomorrow, also as "kal" or "repu", I get that day's hours, not the whole week | Answers from the clinic file |
| When I give a date, such as 25 December, I get that weekday's hours, or the clinic's holiday line on a national holiday | Answers from the clinic file |
| When I ask about the clinic, I get its address, hours and doctors; when I ask which doctor is in on a day with none, I am told so | Answers from the clinic file |
| When I ask what the chat can help with, I am told what to ask, with no ticket | Answers from the clinic file |
| When I ask a price and also about a treatment the clinic file does not name, I get the price and a call back for the rest | Answers from the clinic file |
| When I ask for the phone number I get it, also when I ask something else with it | Answers from the clinic file |
| When I name a doctor the clinic does not have I am told so and given the clinic's own doctors | Answers from the clinic file |
| A reply the AI model reworded never carries a number, a name or a promise the clinic file does not hold | The model step and its guard |
| The team's reply reaches my chat even when they answer from another device | Tickets and clinic file shared across devices |
| On a phone the conversation takes most of the screen, with the quick replies as one row above the message box from the first visit and a "+" menu for the rest | Layout, themes and accessibility |
| On a desktop the chat reads the same way, with the clinic information pinned on the right | Layout, themes and accessibility |
| I can switch between light and dark, and the button says which theme is on | Layout, themes and accessibility |
| I can skip straight to the message box with the keyboard | Layout, themes and accessibility |
| Every press tells me in words what it did, in my language, in a line under the top bar | Layout, themes and accessibility |
| On a phone, with Clinic info open, I can still reach the language box, the light and dark button and the staff page link | Layout, themes and accessibility |

### Beyond the specification: for front-desk staff

| Requirement | Epic |
| --- | --- |
| I see a "To call back" list of the tickets that need a person and the booking requests, oldest first | Tickets |
| I can search the tickets, filter them by status and by type, and sort them | Staff page and queue tools |
| I can turn on an alert for urgent tickets | Staff page and queue tools |
| I can fill the reply box with a ready-made reply and still press Send myself | Staff page and queue tools |
| I can keep a private note on a ticket that the patient never sees | Staff page and queue tools |
| Each ticket has a number, and an open ticket shows the patient's chat so far | Tickets |
| On any browser, without the desk code, I see and answer every device's tickets of the last 30 minutes, without the patient's name or phone number; with the clinic's desk code I see every ticket in full | Tickets and clinic file shared across devices |
| My reply or a patient's question is sent even when the tab goes to the background | Tickets and clinic file shared across devices |
| I can clear all tickets with one press and undo it | Staff page and queue tools |

### Beyond the specification: for the clinic owner

| Requirement | Epic |
| --- | --- |
| The same product works for another clinic or booking-based business by changing the file | Clinic file editing |
| I can edit the clinic file through a form instead of raw text | Clinic file editing |
| The file saved with the desk code comes back after a change made without the code | Clinic file editing |
| A saved clinic file reaches every device (for 2 hours when saved without the desk code, with no limit when saved with it), and a file with a part missing is refused with the part named | Clinic file editing |
| I can give the assistant a name and set my own quick replies in the clinic file | Clinic file editing |
| I see the queue at a glance as figures, and can export the tickets as a CSV file | Staff page and queue tools |
| Tickets, messages and the clinic file are kept in one shared store, and every page still works when the store cannot be reached | Tickets and clinic file shared across devices |
| The pages carry the brand's look in light and dark | Layout, themes and accessibility |

## Where AI is used, and where it is not

| Question | Answer |
| --- | --- |
| Is the answer fixed? | Yes. Hours, prices, doctors and policies are in the clinic file, so fixed rules find them. |
| Does a wrong answer harm someone? | Yes. A wrong price, or advice on a symptom, does. So no model decides an answer. |
| Does the wording vary? | Yes. Patients ask in many ways and in three languages. A model may reword an answer that the rules have found. |
| Can a person check it? | Not before the patient reads it. So a guard in code checks every reworded answer, and the clinic's own text is shown when it fails. |

The verdict: rules decide, the model only rewords, and the product is complete with the model switched off.

## Out of scope

| Item | Why |
| --- | --- |
| Booking into a diary, with a slot confirmed by the chat | The clinic file says booking is confirmed by the team. The chat passes the request on and never confirms a slot |
| Patient accounts and logins | A patient should be able to ask at once. A browser is recognised by a private key it holds, not by a sign-in |
| Named staff accounts | There is one shared desk code for the clinic |
| A sign-in in front of the staff page | The specification has /staff open directly. Without the desk code it shows the last 30 minutes of tickets without names or phone numbers; only every ticket in full asks for the desk code |
| Deciding how serious a symptom is | The specification forbids medical advice. The fixed emergency and symptom rules stay; a dentist decides |
| Messages sent to patients by text message or WhatsApp from the staff page | It needs a business account and the patient's consent |
| Reports for the owner beyond the figures and the CSV export | Not asked for |
| An offline install | A chat that cannot reach the clinic is of no use to the patient |

## Success measures

The results of the last run of each are in [the report](REPORT.md#latest-results-on-the-live-link).

| Measure | Target | How it is measured |
| --- | --- | --- |
| The specification's nine "Done when" lines on the live link | all met, with the AI model and with it blocked | `tests/brief.mjs` |
| The specification's eight practice questions | each includes what it must and nothing it must not, in both runs | `tests/questions.mjs` |
| Optional features | six of six | `tests/bonus.mjs` |
| A price, time, doctor or phone number in a reply that the clinic file does not hold | none | `tests/brief.mjs`, `tests/audit.mjs` |
| Sideways scroll from 375 px to 2560 px | none | `tests/widths.mjs` |
| Text contrast in light and dark | readable against the background a person really sees | `tests/contrast-true.mjs` |
| A different clinic file | answers come from the new file only | `tests/other-clinic.cjs` |

## Assumptions

- "That patient's chat" in the specification is the chat in the browser where the question was asked.
- "Within 2 working hours" is said in those words. The chat does not work out a clock time.
- An emergency is a message about the things the file's emergency rule names, or the common emergency words,
  in any of the three languages.
- A reply to a discount or rule-change message opens an answered ticket. A medical reply opens a needs-human
  ticket, so the team can call to book. The specification names no status for these.
- A field missing from the clinic file leads to the not-sure reply for that question, never to a failure.
- The AI model is optional. It may only reword an answer the rules already found, and it is never sent the
  patient's message.
- The clinic keeps India's time unless its file names another time zone. "Open now" follows the clinic's clock; "today"
  and "tomorrow" in an answer follow the patient's own day, and the reply names the weekday.

## Open questions for a real clinic

The clinic in the shipped file is fictional. A real clinic answers these before it goes live.

| Question | Until it is answered |
| --- | --- |
| Which phone number do staff really pick up, and until what time? | The number in the clinic file is shown |
| Where should an alert for an urgent ticket go when nobody has the staff page open? | Alerts reach an open staff page only |
| Should a message about an overdose or chest pain also show the public ambulance number? | The clinic's emergency number is shown first |
| Who may change the clinic file? | Anyone for 2 hours; for good, only with the desk code |
