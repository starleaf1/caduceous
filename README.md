# Caduceous
Caduceous is a prototype mental healthcare bridge. It has two sides:

## The patient side
...is a chatbot. It's primarily used to help the patient apply the lessons they gained from the session. Maybe a guided meditation or a journal that can write back.
Secondarily, it acts as a companion. It offers a safe space for the patient to introspect, and a soundboard so the patient may explore their thoughts.
It may ask questions to help the patient dig into themselves and hopefully arrive at a breakthrough.
All the chatbot's actions are in strict compliance with guidelines set by the therapist and mental health best practices.

## The therapist side
The therapist side is a platform that would present insights into the patient's condition.
The value that is hoped of it is that it would bring out relevant information. With the patient's permission, it may even display verbatim or summarized
text of the chat, if it's agreed prior or if the patient explicitly choose to share.


***


The primary purpose of this prototype is to study the benefits of having such system. And it's always built in accordance with privacy, healthcare, and other laws/guidelines.

## The tech

Node.js back-end or Firebase/Google Cloud Functions
Vue.js front-end

***

## Screenshots

All screenshots use the fictional seed data (`npm run seed`).

**Sign-in.** There's no real authentication. You pick a demo account.

![Demo account picker](docs/screenshots/01-login.png)

### Patient side

**Home.** The patient can start a reflective chat, write a journal entry, or do an exercise their therapist assigned. Past sessions are listed below.

![Patient home](docs/screenshots/02-patient-home.png)

**Chat.** Replies stream in as they're written. When the patient's privacy setting is "only messages I choose", each of their messages gets a *Share with therapist* link. (This reply came from `AI_MOCK=1`.)

![Patient chat](docs/screenshots/03-patient-chat.png)

**Need help now?** This button shows the crisis plan the therapist set and the configured crisis resources. The same banner appears automatically when the safety screen detects crisis language.

![Crisis help banner](docs/screenshots/04-crisis-help.png)

**Privacy & sharing.** The patient decides what the therapist can see, and the page explains that risk alerts are always shared. It also shows a log of every time the therapist viewed their data.

![Privacy and sharing settings with audit log](docs/screenshots/05-patient-privacy.png)

### Therapist side

**Patient list.** Each patient's latest mood and risk level. A patient who hasn't shared insights shows "not shared".

![Therapist patient list](docs/screenshots/06-therapist-patients.png)

**Patient dashboard.** Alex shares insights, summaries, and selected messages. Below them is the editor for the guidelines the companion follows with this patient.

![Therapist dashboard for a patient who shares data](docs/screenshots/07-therapist-patient-detail.png)

**Nothing shared.** Jordan hasn't opted in to sharing anything, so the dashboard shows no insights or messages. Only risk alerts would come through.

![Therapist dashboard for a patient who shares nothing](docs/screenshots/08-therapist-patient-nothing-shared.png)

***

## Running the prototype

Requires Node.js 22.13+ (uses the built-in `node:sqlite`).

```bash
npm install
cp .env.example .env      # optional: adjust settings
npm run seed              # (re)create the demo database with fictional data
npm run dev               # API on :3000, web app on http://localhost:5173
```

The companion uses Claude (`claude-opus-5-5`) through the Anthropic SDK. For credentials, either run `ant auth login` or set `ANTHROPIC_API_KEY`. If you want to try it without credentials or API cost, set `AI_MOCK=1` and the app uses canned replies.

Other commands: `npm test` (server tests, mocked AI), `npm run typecheck`, `npm run build`.

### Demo accounts
| Account | Notes |
|---|---|
| Dr. Sam Rivera (therapist) | Linked to both patients |
| Alex (patient) | Shares insights, summaries and selected messages; has sample history |
| Jordan (patient) | Shares nothing yet, so the therapist sees only risk alerts |

All accounts and data are made up. There are no passwords: you pick an account on the login page.

## How it works

```
web/              Vue 3 + Vite + vue-router (patient & therapist UIs)
server/           Express API, SQLite (node:sqlite), Anthropic SDK
  src/access.ts   every therapist read of patient data goes through here
  src/safety.ts   deterministic crisis-language screen
  src/ai/         prompts, streaming chat, structured insight extraction
packages/shared/  types and zod schemas used by both sides
```

- **Patient chat**: there are three modes. *Talk it through* is a reflective companion. *Journal* writes back to each entry. *Exercise* guides the patient through an exercise their therapist assigned. The system prompt has three parts: fixed safety and boundary rules, then the therapist's guidelines for this patient, then the instructions for the mode. Replies stream to the browser using server-sent events.
- **Safety**: every patient message is checked by a keyword screen *before* the model sees it. If it matches, the patient immediately sees their crisis plan and crisis resources (set `CRISIS_RESOURCES` to your local services), and a risk alert is recorded. The model is also instructed to follow the crisis protocol.
- **Insights**: when the patient ends a session, the model produces a structured insight (mood, themes, exercise progress, risk level, summary). The patient is shown what was noted.
- **Consent**: the patient chooses what the therapist sees: insights, summaries, and none, selected, or all of their messages. Risk alerts are always visible to the linked therapist, and the patient is told this. Every therapist view is written to an audit log that the patient can read on their Privacy page.
- **Therapist**: sees a patient list with mood and risk badges, a consent-filtered dashboard for each patient, and an editor for the guidelines the companion follows.

## Privacy & data

- This is a research prototype. **Use only fictional data.** Login is a demo account picker with no real authentication.
- Patient messages are sent to the Anthropic API to generate replies and insights. Before any real patient data is used, review data processing and retention, and make sure the setup complies with applicable health-data law (e.g. HIPAA, GDPR, or local equivalents), including a BAA or DPA where required.
- The database is a local SQLite file (`data/caduceous.db`, gitignored) and is not encrypted at rest.
- The crisis screen is a simple keyword filter, not a validated clinical instrument. The companion is not a medical device and not an emergency service.
