# My AI-Assisted Programming Workflow

This is the workflow I use when I want AI to help me build software properly, not just throw random code at me.

I do not start by asking ChatGPT, Claude, or any coding agent to directly build the whole project. I first create a structured project context. That context becomes the working memory for the AI.

This approach helps with:

- reducing hallucination
- reducing repeated explanations
- reducing token waste
- keeping the project consistent across sessions
- making the AI behave more like a junior engineer working inside a real project

It is not perfect, but it is much better than casual prompting.

---

# The core idea

AI works better when the project has written context.

Instead of depending on the chat history alone, I keep the project state in markdown files. These files act like the source of truth for the project.

I usually create and maintain files like:

- `README.md`
- `architecture.md`
- `PRD.md`
- `user_stories.md`
- `initialisation_prompt.md`
- `bugs.md`

Then I also recommend adding:

- `decisions.md`
- `constraints.md`
- `current_state.md`
- `task_queue.md`
- `engineering_rules.md`
- `assumptions.md`

This gives the AI a stable operating environment.

---

# Why this approach works

Most people use AI like this:

1. they explain the idea in chat
2. they ask AI to build
3. the project grows
4. the chat gets messy
5. the AI starts forgetting things
6. requirements drift
7. architecture changes randomly
8. bugs repeat
9. tokens get wasted on re-explaining context

My method fixes that by moving important context out of the chat and into files.

That means:

- the AI does not need to guess as much
- the same project can continue across many sessions
- the AI can read the current state instead of hallucinating it
- decisions are preserved
- bugs become lessons instead of being forgotten

---

# The overall workflow

My workflow is phase-based and document-driven.

It usually goes like this:

1. I discuss the project idea with AI
2. I shape the project into clear documents
3. I define the rules and constraints
4. I give those documents to the coding agent
5. I work phase by phase
6. after each phase, I update the documents to match reality
7. I log every important bug in `bugs.md`
8. I keep the AI aligned with the latest project state

This is important:

**I do not treat the first plan as final truth. I keep rewriting the documents as the project evolves.**

That is one of the biggest strengths of the workflow.

---

# The mindset behind the files

Not every file does the same job.

One common mistake is to create a bunch of docs without defining what each one is responsible for. Then the AI reads everything as equal truth, which causes confusion.

So every file should have a clear purpose.

---

# File-by-file structure

## 1. `README.md`

## Purpose
This is the human-friendly overview of the project.

It should answer:
- what the project is
- why it exists
- what stack it uses
- how to run it
- how the repo is organised
- how to contribute or continue development

## What to include
- project name
- short summary
- main features
- tech stack
- setup instructions
- environment setup
- run commands
- test commands
- folder structure
- current status summary
- important notes for developers

## What not to do
Do not turn `README.md` into the PRD or architecture document. It should stay readable and practical.

---

## 2. `PRD.md`

## Purpose
This is the product truth.

It explains what the product should do and why.

## What to include
- product summary
- problem statement
- goals
- non-goals
- target users
- core features
- success criteria
- constraints from a product view
- MVP scope
- future scope

## Good questions for the PRD
- Who is this for?
- What problem does it solve?
- What matters most in version 1?
- What is intentionally not included yet?
- What would count as success?

## Why this file matters
Without a PRD, the AI often invents features or over-builds things.

---

## 3. `architecture.md`

## Purpose
This is the technical truth.

It explains how the system is structured.

## What to include
- high-level architecture
- frontend and backend structure
- database choices
- authentication approach
- APIs and integration flow
- deployment approach
- major modules and responsibilities
- state management strategy
- error handling strategy
- security considerations
- tradeoffs

## Good sections to keep
- system overview
- data flow
- folder/module structure
- dependencies
- rationale for major technical choices

## Why this file matters
Without it, the AI tends to keep changing structure from session to session.

---

## 4. `user_stories.md`

## Purpose
This translates the product into user-facing behavior.

## What to include
For each story:
- story ID
- story statement
- context
- acceptance criteria
- priority
- current status

## Recommended format
Example:

### US-01: User login
**Story**  
As a user, I want to log in so I can access my account.

**Acceptance criteria**
- user can enter email and password
- invalid credentials show a clear error
- successful login redirects to dashboard
- session persists correctly
- logout works

**Priority**  
High

**Status**  
In progress

## Why acceptance criteria matter
Without acceptance criteria, the AI often implements something that looks complete but is not actually done.

---

## 5. `initialisation_prompt.md`

## Purpose
This is the onboarding guide for the AI agent.

It tells the agent how to behave inside the project.

## What to include
- project summary
- current scope
- important files to read first
- coding rules
- architecture rules
- how to make changes
- what not to change without permission
- how to update docs
- how to log bugs
- how to handle uncertainty

## Recommended content
Your initialisation prompt should tell the AI things like:

- read the project docs before coding
- do not change architecture unless asked
- do not invent features outside the scope
- implement only the current task
- explain assumptions before coding
- update only relevant docs after finishing
- log bugs properly
- follow engineering rules
- prefer small, safe changes over broad rewrites

## Why this file matters
This file helps convert a general AI into a project-specific assistant.

---

## 6. `bugs.md`

## Purpose
This is the debugging history of the project.

It should not just be a list of complaints. It should be a learning log.

## What to include for each bug
- bug number
- date
- phase or feature area
- issue summary
- symptoms
- how it was discovered
- root cause
- fix applied
- why it happened
- prevention rule
- status

## Recommended format
Example:

### Bug 007
**Date:** 2026-04-03  
**Area:** Authentication  
**Issue:** Login worked but session was lost after refresh  
**How found:** Manual testing after successful login  
**Root cause:** Token was stored in memory, not persisted  
**Fix:** Store token in secure cookie and validate session on app load  
**Why it happened:** Initial auth flow only handled login response, not persistence  
**Prevention rule:** Always test auth flows across refresh and reload states  
**Status:** Fixed

## Why this file matters
This is one of the most underrated files in AI-assisted development.

It helps because:
- the same bugs are less likely to repeat
- the AI learns project-specific failure patterns
- debugging becomes more structured
- root causes are preserved

---

## 7. `decisions.md`

## Purpose
This records major project decisions and why they were made.

## What to include
- decision number
- date
- decision title
- options considered
- chosen option
- why it was chosen
- tradeoffs
- impact

## Example decisions
- why PostgreSQL instead of MongoDB
- why REST instead of GraphQL
- why JWT in cookies instead of localStorage
- why monolith instead of microservices
- why Tailwind instead of CSS modules

## Why this file matters
AI has a bad habit of re-opening already-settled decisions.

This file reduces that.

---

## 8. `constraints.md`

## Purpose
This file tells the AI what real-world limits exist.

## What to include
- budget constraints
- team size
- time constraints
- platform limitations
- hosting limitations
- library restrictions
- security restrictions
- language or framework restrictions
- compliance or legal needs
- performance boundaries

## Example constraints
- solo developer only
- must be cheap to deploy
- open-source tools only
- no paid APIs in MVP
- must run on low-spec machines
- must support mobile-first layout
- backend should stay simple for maintenance

## Why this file matters
The AI often gives technically valid but contextually bad suggestions unless constraints are explicit.

---

## 9. `current_state.md`

## Purpose
This is the “what is true right now” file.

It gives the agent current project reality.

## What to include
- completed work
- in-progress work
- blocked items
- known risks
- known gaps
- next immediate focus
- current phase

## Recommended format
- Completed
- In progress
- Blocked
- Known issues
- Next actions

## Why this file matters
The PRD says what the project should become.  
`current_state.md` says where the project actually is right now.

That distinction is very important.

---

## 10. `task_queue.md`

## Purpose
This turns big plans into small executable tasks.

## What to include
- ordered task list
- task status
- dependencies
- owner if needed
- notes

## Example
1. build login form
2. add frontend validation
3. create login API route
4. connect UI to API
5. store session securely
6. add tests
7. update docs

## Why this file matters
AI works better with concrete tasks than broad goals.

---

## 11. `engineering_rules.md`

## Purpose
This file defines coding discipline for the project.

## What to include
- naming rules
- folder structure conventions
- code style expectations
- testing standards
- error handling rules
- logging rules
- API response format
- validation rules
- security practices
- dependency rules
- documentation expectations

## Example rules
- use TypeScript strict mode
- no `any` unless justified
- validate all external input
- prefer explicit types
- do not mix business logic into controllers
- keep components small and focused
- write tests for critical paths
- update docs when behavior changes
- avoid broad refactors during feature tasks

## Why this file matters
Without engineering rules, AI code style becomes inconsistent fast.

---

## 12. `assumptions.md`

## Purpose
This file tracks temporary assumptions.

## What to include
- assumption number
- assumption statement
- reason
- risk if wrong
- validation plan
- current status

## Example assumptions
- assuming English-only UI for MVP
- assuming single-admin workflow initially
- assuming user count remains low in phase 1
- assuming email is the only login method for now

## Why this file matters
AI often fills gaps with invisible assumptions. This file forces those assumptions into the open.

---

# Which files are the source of truth?

This part matters a lot.

Not all files should have equal authority.

A good order is:

- `PRD.md` = product truth
- `architecture.md` = technical truth
- `decisions.md` = decision truth
- `constraints.md` = real-world limits
- `current_state.md` = present progress truth
- `engineering_rules.md` = implementation rules
- `README.md` = onboarding summary

This helps when files seem to conflict.

For example:
- if `README.md` says one thing and `PRD.md` says another, the PRD wins
- if a user story suggests something that breaks architecture, architecture must be reviewed before implementation
- if the AI proposes a fancy solution that breaks `constraints.md`, the constraint wins

---

# How I create these files at the start

At the beginning of a new project, I usually do not write all files manually from zero.

I first discuss the idea with AI.

Then I use that discussion to create the first draft of:

- `README.md`
- `PRD.md`
- `architecture.md`
- `user_stories.md`
- `initialisation_prompt.md`
- `constraints.md`
- `engineering_rules.md`

Then I review and edit them myself.

That last part is important.

**AI can draft the documents, but I must approve the truth.**

I do not blindly trust the generated docs.

---

# How I edit these files properly

One of the biggest mistakes is telling the AI:

> rewrite all docs

This is risky.

When the AI rewrites freely, it may:
- remove important details
- change meaning
- erase rationale
- silently alter decisions
- simplify away useful context
- introduce contradictions

A better method is to update documents with control.

---

# My rule for editing project docs

I prefer this pattern:

1. read the current documents
2. compare them with what was actually achieved
3. update only the changed parts
4. keep past rationale unless it is now obsolete
5. if something becomes obsolete, mark it clearly
6. add progress instead of rewriting history blindly

This keeps the docs stable.

---

# Guardrails for document updates

When asking the AI to update docs, I use rules like these:

- do not remove important existing context unless explicitly told
- preserve past decisions unless they are officially changed
- only update sections affected by the completed phase
- if something is obsolete, mark it as obsolete instead of quietly deleting it
- keep the writing concrete, not vague
- do not reword for style if nothing changed in meaning
- add changelog notes for important updates
- do not invent progress that did not happen
- do not mark something complete unless it is actually complete

These guardrails are very important.

---

# How to run a project in phases

I strongly prefer phase-based development.

A phase can be something like:

- project setup
- authentication
- dashboard
- user management
- payments
- notifications
- reporting
- deployment

Each phase should have:
- clear goal
- scope boundary
- tasks
- acceptance criteria
- expected outputs
- update rules for docs after completion

This keeps the AI focused.

---

# What happens at the start of each phase

Before starting a phase, I make the AI read the right files.

Usually:
- `README.md`
- `current_state.md`
- `task_queue.md`
- `architecture.md`
- `engineering_rules.md`
- `user_stories.md`
- `bugs.md`
- `decisions.md`
- `constraints.md`

Then I ask it to summarise:
- what the current phase is
- what the task is
- what assumptions it is making
- what risks exist
- what files are likely to change

This is extremely useful.

It catches misunderstanding before coding starts.

---

# The pre-task reflection rule

Before coding, I want the AI to state:

- what it believes the task is
- what files are relevant
- what assumptions it is making
- what it will not touch
- how it will verify the task is done

This is a small step, but it improves reliability a lot.

It forces the model to think before generating code.

---

# How to give rules to the AI

The AI should not just know the project. It should know how to behave inside the project.

That is where rules come in.

I split rules into two types:

## 1. Project rules
These are specific to this product.

Examples:
- no paid services in MVP
- admin panel is phase 3 only
- keep API REST-based
- mobile-first design
- authentication must use cookies
- deployment target is low-cost VPS

## 2. Engineering rules
These are implementation rules.

Examples:
- do not use `any` unless justified
- validate all API input
- do not refactor unrelated code during feature work
- keep functions focused
- write tests for critical logic
- log errors consistently
- update docs when behavior changes

The more explicit these rules are, the better the AI behaves.

---

# Guardrails for the coding agent

These are some of the best guardrails to give any coding agent:

- do not invent features outside the current scope
- do not change architecture without approval
- do not change dependencies unless there is a clear reason
- do not rewrite large sections of code for small tasks
- do not mark work complete without verification
- do not assume hidden business logic
- do not silently ignore failing cases
- do not skip documentation updates after behavior changes
- do not treat guessed assumptions as facts
- ask for clarification only when absolutely necessary, otherwise list assumptions explicitly

These guardrails reduce damage from overconfident AI behavior.

---

# What should happen after each phase

At the end of a phase, I do not just move on.

I make the AI update the project memory.

This usually means updating:

- `current_state.md`
- `task_queue.md`
- `bugs.md`
- `README.md` if setup or usage changed
- `architecture.md` if technical structure changed
- `user_stories.md` if story status changed
- `decisions.md` if a new architectural or product decision was made
- `assumptions.md` if assumptions were validated or invalidated

This is the part that keeps the workflow strong over time.

---

# How to maintain `bugs.md` properly

A good bug log is chronological.

Each bug should be numbered in order.

Each entry should include:
- what happened
- how it was found
- what caused it
- what fix was applied
- why the issue happened
- how to prevent similar bugs later

The important part is not only the fix. It is also the lesson.

That is why I recommend adding:

**Prevention rule**

This turns `bugs.md` from history into process improvement.

---

# How to reduce hallucination further

My document workflow reduces hallucination, but there are more ways to strengthen it.

## 1. Make assumptions explicit
If the AI is guessing, I want that guess written down.

## 2. Keep the source of truth clear
Do not let summary docs override core docs.

## 3. Use acceptance criteria
This defines what “done” actually means.

## 4. Work in smaller scopes
The smaller the task, the lower the hallucination risk.

## 5. End each phase with verification
Reality beats confidence.

---

# The missing piece many people forget: verification

Docs improve thinking.  
Tests improve truth.

This is important.

Even a very well-briefed AI can still generate wrong code.

So every phase should include a verification loop.

That can include:
- lint check
- type check
- test run
- manual sanity check
- reviewing edge cases
- verifying against acceptance criteria
- updating docs only after actual success

Without verification, good documentation can still lead to confidently wrong output.

---

# Definition of done

Every project should have a “definition of done.”

This means a task is not complete just because code was written.

For me, “done” usually means:

- feature is implemented
- acceptance criteria are met
- lint passes
- types pass
- tests pass where relevant
- manual behavior is checked
- docs are updated
- bug log is updated if relevant
- task status is updated

This keeps the AI from declaring victory too early.

---

# A good prompt structure for each phase

A practical phase prompt can look like this:

> Read `README.md`, `current_state.md`, `task_queue.md`, `architecture.md`, `engineering_rules.md`, `user_stories.md`, `decisions.md`, `constraints.md`, and `bugs.md`.  
> Summarise the current task in your own words.  
> List assumptions, risks, and affected files.  
> Implement only the scoped task.  
> Do not change architecture, dependencies, or unrelated code unless necessary and clearly justified.  
> After implementation, verify against acceptance criteria and update only the relevant docs.  
> If a bug is discovered, add it to `bugs.md` in chronological order.

That kind of prompt works much better than:
> continue the project

---

# Common mistakes in AI-assisted development

## 1. Letting the AI own the truth
AI can help draft and update documents, but you should approve the important truths.

## 2. Rewriting docs too broadly
This causes drift and loss of detail.

## 3. Mixing current reality with future goals
That is why `PRD.md` and `current_state.md` should be separate.

## 4. No clear task queue
Then the AI wanders.

## 5. No engineering rules
Then style and implementation quality become inconsistent.

## 6. No decision log
Then settled choices keep getting reopened.

## 7. No bug memory
Then the same mistakes happen again.

## 8. No verification
Then hallucinations get committed into the codebase.

---

# A practical folder example

A simple project docs folder might look like this:

```text
/docs
  README.md
  PRD.md
  architecture.md
  user_stories.md
  initialisation_prompt.md
  current_state.md
  task_queue.md
  decisions.md
  constraints.md
  assumptions.md
  engineering_rules.md
  bugs.md