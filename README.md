# Gulf Saathi · గల్ఫ్ సాథి

A Telugu phone line for people from Telangana who work in Gulf countries, and for their families at home.
They call and speak Telugu to an AI voice agent. It takes the whole story, reads it back, gives a case number,
and builds a ready case file for Pravasi Prajavani, the Government of Telangana's grievance desk for migrant
workers. A caseworker follows up every case.

**Pilot live in Jagtial district, Telangana, since 1 December 2026.**

This is a showcase repository: the source code is private because the service handles real people's cases.
Code walkthrough on request.

> 🎥 Demo video: _coming soon_

## The problem

Nearly 15 lakh people from Telangana work in Gulf countries
([The Hindu, Mar 2026](https://www.thehindu.com/news/national/telangana/telangana-families-worry-about-gulf-migrant-workers-amid-west-asia-tensions/article70692242.ece)).
When something goes wrong (passport taken, salary unpaid, wrong job, a police case) the family often learns
late, and the officer who could help gets half the story. Between 2021 and 2025 the state logged 476
complaints against illegal agents and 0 prosecution sanctions (Lok Sabha USQ 2190, 31 Jul 2026).

## How a call works

1. The caller (the worker abroad, or a mother or wife at home) speaks Telugu.
2. Saathi listens to the whole story, one question at a time: what happened to him, and what he did (left the
   sponsor, absconding case, police case, jail, travel ban). It asks again kindly when two answers don't match.
3. It reads the main facts back and asks "సరేనా?".
4. It gives a case number, letter by letter, and says a caseworker will call within 24 hours.
5. The server builds a case file: a cover sheet, the petition in Telugu and English, the worker's side and
   legal status, a readiness score, facts that don't match, and a checklist of papers to bring.

```mermaid
flowchart LR
    A[Caller speaks Telugu] --> B[Plivo phone number]
    B --> C[Bolna voice agent<br/>Sarvam Telugu speech-to-text]
    C -- tools --> D[TypeScript / Express server]
    D --> E[(Supabase Postgres)]
    D --> F[Case file PDF<br/>Telugu + English]
    E --> G[React dashboard<br/>caseworkers]
    G -- named approval --> H[Pravasi Prajavani<br/>Government of Telangana]
    D -- follow-up call --> C
```

## Stack

| Part | What |
|---|---|
| Voice | Bolna voice agents (help line and check-in), Sarvam Telugu speech-to-text |
| Phone | Plivo India number |
| Server | TypeScript, Node 22, Express |
| Database | Supabase (Postgres) |
| Dashboard | React, shadcn/ui, TanStack Table |

## Hard problems solved

- **The model slipped into Tamil.** On a test call the voice agent answered in Tamil script. The prompt now
  forbids every script except Telugu and English and makes Saathi ask again instead of switching language, and
  every call is checked after it ends: any Tamil, Kannada, Malayalam, Hindi or Urdu letters in Saathi's own words
  flag the call as a script slip on the dashboard.
- **Two people on one phone.** Village families share phones. Calls match by phone number and then by name:
  the given name must match, and a different surname or initial means a different person (Ramesh Reddy is not
  Suresh Reddy, Lakshmi is Laxmi is లక్ష్మి). A new name on a known phone opens a new case marked for review.
- **No filing without people.** Saathi can move a case only up to "ready to check". Approving it and filing it
  at Prajavani each need a named person, and the person who files must be different from the one who approved.
- **Both sides of the story.** The case keeps "what happened to him" next to "what he did", each fact with its
  source (worker, family, paper seen), because half a story keeps a case pending.
- **Guards on outgoing calls.** A follow-up call asks only the missing questions, only to an India number,
  only between 9 am and 8 pm IST, never twice at once, and never to a family that said no to calls.

## Tests

234 tests pass in the private repository (run on 2 Dec 2026).

## Privacy

Real cases are behind the team login. Passport numbers, bank details and OTPs are never asked for or stored.
Personal details are deleted on request.

Built with AI coding agents (Claude Code), directed and reviewed by the author.
