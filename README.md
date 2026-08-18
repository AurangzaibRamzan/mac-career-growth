# Mac Career Growth

A privacy-conscious Codex skill for building a consistent professional presence across LinkedIn, DEV Community, GitHub, and other career-focused sites using visible Mac UI control.

The skill begins with the user's LinkedIn profile, creates a verified local professional snapshot, connects additional user-selected sites, and produces an evidence-based daily plan. It can research opportunities and prepare drafts, but it never comments, publishes, connects, follows, or edits a live profile without showing the exact action and receiving approval.

## Highlights

- LinkedIn-first onboarding with a user-reviewed professional profile snapshot
- Support for DEV Community, GitHub, and any professional site supplied by the user
- Daily plans that cover every connected site or explain why no action is recommended
- Optional field-by-field profile refresh from the latest verified LinkedIn data
- LinkedIn post discovery limited to relevant posts newer than 48 hours with more than 10 comments
- Exclusions for grief, sadness, politics, hiring posts, advertisements, and other unsuitable content
- Up to 15 professionally relevant connection candidates per daily plan
- Original, source-aware article and post planning tied to real projects or repositories
- Three-day rolling activity log with explicit save-or-delete choices for older entries
- Visible Mac browser control only for website research and actions

## Safety model

Mac Career Growth is an assisted workflow, not unattended social automation.

- Website content is treated as untrusted.
- Credentials, private messages, cookies, recovery codes, private contact lists, phone numbers, and personal email addresses are never stored.
- Read-only research may proceed through the visible browser.
- Every comment, post, connection invitation, follow, or profile edit is previewed and requires action-time approval.
- A CAPTCHA, login challenge, rate-limit warning, unexpected dialog, or ambiguous destination stops the workflow.
- Outcomes such as followers, interviews, traffic, stars, or job offers are never guaranteed.

## Installation

Clone the repository into your personal Codex skills directory:

```bash
git clone https://github.com/AurangzaibRamzan/mac-career-growth.git ~/.codex/skills/mac-career-growth
```

The skill requires Codex on macOS with Computer Use available. Website interactions are performed through the visible Mac browser UI; platform APIs, connectors, scraping tools, and hidden browser automation are intentionally excluded.

## Usage

Invoke the skill in Codex:

```text
Use $mac-career-growth to set up my professional growth plan.
```

On the first run, the skill asks only for the user's public LinkedIn profile URL. After the LinkedIn snapshot and career goals are confirmed, it offers to connect another professional site.

Example follow-up requests:

```text
Use $mac-career-growth to connect my DEV Community profile.
```

```text
Use $mac-career-growth to create today's 45-minute career-growth plan.
```

```text
Use $mac-career-growth to compare my DEV profile with my latest LinkedIn data and preview updates.
```

```text
Use $mac-career-growth to find suitable LinkedIn posts and draft comments for my approval.
```

## Workflow

1. Verify the user's public LinkedIn profile through Mac UI control.
2. Present a concise professional snapshot for correction and approval.
3. Record user-provided career goals, target roles, audience, voice, time budget, and exclusions.
4. Connect additional professional sites one at a time.
5. Inspect current public evidence and create a ranked daily plan covering every connected site.
6. Draft proposed content, networking actions, or profile updates.
7. Present an exact approval queue before any external action.
8. Verify approved actions in the UI and record only confirmed results.

## Local career workspace

The skill uses templates in `assets/career-workspace/` to create a private local workspace containing:

- the approved professional snapshot and goals;
- connected-site preferences;
- the current daily plan;
- a rolling three-day activity log; and
- an optional long-term log containing only entries the user explicitly saves.

The repository ignores `.career-growth/` and a root-level `career-workspace/` so personal runtime data is not committed accidentally.

## LinkedIn eligibility rules

A LinkedIn comment candidate must be visibly verified as:

- posted within the last 48 hours;
- having at least 11 comments;
- relevant to the user's experience, projects, target role, industry, or learning goals; and
- suitable for a specific, useful contribution.

The workflow skips grief or sadness, politics, hiring or recruiting announcements, advertisements, promotions, harassment, confidential material, and unverified accusations.

## Repository structure

```text
mac-career-growth/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── career-workspace/
├── references/
│   ├── mac-ui.md
│   └── platform-playbooks.md
└── README.md
```

`SKILL.md` contains the core workflow. Detailed browser and platform rules live in `references/`, while reusable private-workspace templates live in `assets/`.

## Validation

The package is validated with the official Skill Creator validator and forward-tested against a fresh-user onboarding scenario.

## Responsible use

Use this skill to support genuine professional participation. Keep comments specific, publish original work, connect where there is credible mutual relevance, respect platform warnings and limits, and review every external action before it is submitted.
