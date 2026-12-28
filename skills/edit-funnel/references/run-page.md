# Showing the run on a FunnelsGrove page

A funnel run can be shown to the person on a FunnelsGrove page tied to the funnel: its screens fill the page, appear as outlines in the `Design.md` colours, get their place in the Emotional Arc and are built one by one. Questions open as a popup on that page; Pre-work, `Design.md` and the arc open from buttons at the bottom; every built screen opens with why it is there, its job and the emotion before and after.

Use the page for a new or substantially redesigned funnel once the hosted funnel exists. Skip it for a local wording or styling correction, when the person declines it, and when `fgrove agent` is not a command of the installed CLI after updating it (say once that the page needs a newer CLI and continue in the conversation).

## Commands

```bash
fgrove agent start --dir <funnel-dir>                          # prints the session ID and the page URL, opens the page
fgrove agent update --session <session-id> --file <run.json>   # replaces what the page shows with this document
fgrove agent answers --session <session-id> --wait             # blocks until every question is answered, prints the answers as JSON
fgrove agent screenshot --session <session-id> --file <png>    # uploads a screenshot of a built step, prints its address
```

Start one session per run and keep its ID for the whole run. Give the person the printed page URL. Keep the document in one file outside the funnel source, for example `<funnel-dir>/../<funnel-name>-run.json`, and send the whole file with every `update`: the page shows exactly the last document sent.

## When to send

Send an update when each part below is ready, and whenever you start a new piece of work change `status` and send again, so the page never stands still for long.

| Moment | What to add to the document |
| --- | --- |
| Session started | `product`, `status` |
| A question for the person | `questions`; then run `answers --wait` and continue from the printed answers |
| Pre-work ready | `prework` |
| `Design.md` drafted | `design` |
| Emotional Arc ready | `feelingJourney`, `screens` without `content` |
| Strategy approval | one question with the options "Approve" and "Change"; the page's Pre-work and Emotional arc buttons show what is being approved. On "Change", ask what to change in the conversation. |
| Copy of a screen written | that screen's `content` |
| A screen built and checked | raise `built`; add the screen's `imageUrl` from `fgrove agent screenshot` |
| Funnel verified | `done: true`, `status` naming what was delivered |

A question on the page replaces the same question in the conversation; never ask both. An approval the person gives on the page counts as the explicit approval the skills require. Keep earlier questions in `questions`: the page asks only those without an answer, and every question needs an `id` that is never reused for another question.

`built` counts screens from the first one, so build in journey order or raise it only when the leading screens are done. Leave out a part the run does not produce (an improved funnel that keeps its `Design.md` may send no `prework`); never send placeholders.

## The document

Every field is optional. Unknown fields and other values are rejected, with the reason in the error.

```json
{
  "product": "Limber",
  "status": "Writing S03 · Multi-select",
  "questions": [
    { "id": "audience", "title": "Who is Limber mainly for?", "why": "It sets the entry promise.", "multi": false,
      "options": [{ "value": "desk", "label": "Desk workers with a stiff back" }, { "value": "athletes", "label": "Amateur athletes" }] }
  ],
  "prework": {
    "foundation": [["Product", "A 10-minute daily stretching app"], ["Audience", "Desk workers, 30 to 50"]],
    "problems": [{ "problem": "Stiff back after a day at a desk", "failure": "Random videos ignore which areas are tight", "barrier": "'I am just not flexible'",
      "value": "A routine built from their own tight spots", "higherValue": "At home in their body again" }],
    "anchor": "Stiffness from sitting all day",
    "transformation": "From stiff by 3 pm to moving freely in 30 days",
    "inventory": [{ "asset": "Store rating", "status": "confirmed" }, { "asset": "Number of users", "status": "open" }],
    "moments": ["Hours of sitting → their own number on a chart → 'that is a lot of sitting'"]
  },
  "design": {
    "tone": "Calm, warm, physiotherapy rather than gym",
    "rules": ["One accent colour, used for the single action on a screen"],
    "tokens": { "background": "#FBF6EE", "surface": "#F1E8DA", "ink": "#1F1A14", "muted": "#7A6F60", "accent": "#D9643A", "accentInk": "#FFFFFF",
      "headingFont": "Fraunces, serif", "bodyFont": "Inter, sans-serif", "radius": 14 }
  },
  "feelingJourney": ["This is for me", "They get it", "I can do this", "I want my plan"],
  "screens": [
    { "id": "S01", "role": "Q", "label": "Single choice · hook", "job": "Confirm the ad promise and get the first tap",
      "why": "A one-tap identity question lowers the cost of starting.", "before": "Curious", "after": "This is for me", "fuel": 70,
      "content": { "kind": "question", "eyebrow": "1-minute quiz", "headline": "Loosen up in 10 minutes a day", "options": ["18 to 29", "30 to 39", "40 to 49", "50+"] } },
    { "id": "S02", "role": "E", "label": "Authority burst", "job": "Earn trust before personal questions",
      "why": "Proof straight after the first tap pays the effort back.", "before": "This is for me", "after": "I am in good hands", "fuel": 82,
      "reference": { "funnel": "Dancebit", "position": 3, "imageUrl": "https://www.funnelsgrove.com/funnel-screens/image/<screen-id>", "borrowed": "One large number, rating under it, one action" },
      "imageUrl": "https://…/S02.png" }
  ],
  "built": 1,
  "done": false
}
```

- `role` is the rhythm strip letter: `Q` question, `E` energy screen, `M` profile mirror, `L` loading, `P` plan reveal, `@` email, `$` paywall.
- `problems` is the five-column Pre-work table, one row per meaningful problem: `problem`, `failure` (why current solutions fail), `barrier` (to buying), `value` (concrete benefit), `higherValue` (who they become). Always send it with `prework`. All five fields are required.
- `fuel` is the visitor's energy after the screen, 0 to 100, from the arc's fuel mark; the page shows `+` when it rises and `−` when it falls.
- `why` is the psychology in one or two sentences for the person, taken from the arc's job and Pre-work link.
- `reference` is the library screen the composition follows: the funnel's name, the position, the image URL printed by `fgrove references step <funnel-id> <position>`, and what is borrowed. Give one to every energy screen, the mirror, the plan reveal, the email screen and the paywall.
- `content` lets the page draw the screen before it is built. Its `kind` and fields:
  - `question`: `headline`, `options`, optional `eyebrow`, `multi`
  - `authority`: `headline`, `stat`, `statLabel`, `rating`, `body`
  - `info`: `headline`, `body`, `visual` (`bars`, `compare` or `level`), `labels` (two)
  - `mirror`: `headline`, `rows` (pairs of label and value), `level` (0 to 100)
  - `projection`: `headline`, `body`, `from`, `to`
  - `loading`: `headline`, `steps`
  - `plan`: `headline`, `body`, `weeks`
  - `email`: `headline`, `body`, `cta`
  - `paywall`: `headline`, `benefits`, `plans` (`name`, `price`, `per`, optional `badge`), `cta`, `terms`
- `imageUrl` is the address printed by `fgrove agent screenshot` for a screenshot of the built step at the phone width used for QA, over the full length of the screen: a paywall or another long screen scrolls on the page. When the step scrolls inside its own container, set the browser height to that container's `scrollHeight` before the capture; once present, the page shows it instead of the drawing.

The page is a view of the run, not its record: Pre-work, the arc, the copy and `Design.md` still live in the project's files as the skills describe, and missing proof stays marked `[PROOF: …]` on the page as in the copy.
