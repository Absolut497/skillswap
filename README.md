# SkillSwap

**Free two-way tutoring for students: you teach what you're good at, and learn what you need.**

Built for the [CSC Winter Sparkathon](https://csc-winter-sparkathon.devpost.com/) (theme: technology that brings people together or helps people support one another).

**Live demo:** https://YOUR-USERNAME.github.io/skillswap/

## The problem

Private tutors are expensive, and asking a teacher for help can feel embarrassing. Yet almost every student is strong at *something*. The knowledge exists, but students never find each other.

## What it does

1. **Create a profile:** what you can teach, what you want to learn, language, free days.
2. **Get matched:** SkillSwap finds students whose skills mirror yours.
3. **Propose a swap:** send a short request (a helper suggests wording).
4. **Start easily:** once both sides agree, each person gets a simple 30-minute plan for their first session.
5. **Give feedback:** both students rate the swap.

**Who it's for:** students aged 13-18, especially those who can't afford paid tutoring.

## How matching works

Every pair of students gets a score out of 6:

| Rule | Points |
|---|---|
| A can teach something B wants to learn | +2 |
| B can teach something A wants to learn | +2 |
| Shared chat language | +1 |
| Shared free day | +1 |

Best scores are shown first, and each card explains *why* the match was made. We chose a simple, transparent rule on purpose instead of a black-box model. See `score()` in `index.html`.

## Current state (honest status)

This is a **clickable prototype** built with plain HTML, CSS and JavaScript (no frameworks, no build step).

- Working: profile, matching algorithm, swap request, first-session plans, feedback screen.
- Simulated: the other students are sample data; there are no accounts or real database.
- First-session plans are **template-based** in this prototype. In the full version an AI model would generate them from subject and level.

## Safety by design (planned for the full version)

Because SkillSwap is for teenagers:
- exchanges stay inside one school or community via an invite code
- no public personal data (phone, address)
- a Report button on every profile

## Run it

Open `index.html` in any browser. Nothing to install.

## Tech

HTML, CSS, vanilla JavaScript, Google Fonts (Bricolage Grotesque, Figtree), GitHub Pages.

## AI use disclosure

We used an AI assistant (Claude) to brainstorm the idea, draft the prototype code and write project text. [EDIT: describe what YOU did yourself, e.g. changed the matching rules, tested the prototype, designed the screens.] We reviewed the code and can explain how the matching algorithm and each screen work.

## Team

- [Your name]

## What's next

- real accounts and a database
- AI-generated session plans
- built-in chat and calendar
- school/club communities with moderation
- more languages

## License

MIT
