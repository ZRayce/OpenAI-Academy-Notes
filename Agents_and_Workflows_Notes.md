# Agents and Workflows — Study Notes

<p align="center">
  <img alt="OpenAI Academy" src="https://img.shields.io/badge/OpenAI%20Academy-Learning-412991?style=for-the-badge" />
  <img alt="Level" src="https://img.shields.io/badge/Level-Intermediate-blue?style=for-the-badge" />
  <img alt="Duration" src="https://img.shields.io/badge/Duration-~90%20minutes-2ea44f?style=for-the-badge" />
</p>

> Beginner-friendly notes for **Agents and Workflows**, an OpenAI Academy course about directing AI agents to complete structured work, reviewing their outputs, and turning successful processes into reusable workflows.

---

## Table of contents

- [1. Course overview](#1-course-overview)
- [2. The big mindset shift](#2-the-big-mindset-shift)
- [3. The agent job framework](#3-the-agent-job-framework)
- [4. Choosing Chat or an agent](#4-choosing-chat-or-an-agent)
- [5. The practical workflow: build a project brief](#5-the-practical-workflow-build-a-project-brief)
- [6. Improve and package the workflow](#6-improve-and-package-the-workflow)
- [7. More ChatGPT Work capabilities](#7-more-chatgpt-work-capabilities)
- [8. Responsible use and human review](#8-responsible-use-and-human-review)
- [9. Reusable prompt templates](#9-reusable-prompt-templates)
- [10. Quick reference](#10-quick-reference)
- [11. Key takeaways](#11-key-takeaways)
- [12. Source](#12-source)

---

## 1. Course overview

| Detail | Information |
|---|---|
| Course | Agents and Workflows |
| Provider | OpenAI Academy |
| Level | Intermediate |
| Estimated duration | About 90 minutes |
| Format | Self-paced |
| Main focus | Directing agents, reviewing their work, and improving repeatable workflows |

### Who is this course for?

Learners who are comfortable using AI for individual tasks and want to move toward more structured, agent-assisted work. The course recommends completing **AI Foundations** and **Applied AI Foundations** first.

### What you should learn

- Give an agent a clear job instead of asking only for an answer.
- Provide relevant context and define the expected output.
- Review an agent's work for accuracy, missing information, and unsupported assumptions.
- Improve a workflow after seeing its first result.
- Decide when to use connected tools, Skills, scheduled tasks, or Workspace Agents.
- Keep human judgment and approval in the right places.

### Course completion

The course states that earning its badge requires completing the learning pathway and passing the assessment with a score of **at least 80%**. The badge is delivered through Accredible to the email associated with the learner's Academy or ChatGPT registration.

---

## 2. The big mindset shift

The central idea is simple:

**Move from asking AI questions to assigning AI a clearly defined job.**

### Asking versus directing

| Asking AI | Directing an agent |
|---|---|
| “Summarize this.” | “Use these files to create a project brief.” |
| Usually produces an answer in the conversation. | Can produce a concrete work product, such as a document. |
| Often handles one immediate request. | Can work through multiple steps using provided context. |
| You decide what to do with the answer. | You still review the result, then decide whether it is ready to use. |

An agent is useful when you want it to work with context, follow steps, and create something you can inspect.

### The agent is not the decision-maker

The agent can organize information and prepare a draft. **You remain responsible** for deciding whether the information is accurate, whether anything is missing, whether the result needs changes, whether it is appropriate to share, and whether an action needs human approval.

A first draft is a starting point, not the finish line.

---

## 3. The agent job framework

A good assignment gives the agent enough information to work without having to guess.

| Part | The question it answers | Example |
|---|---|---|
| **Goal** | What are we trying to create or move forward? | Create a weekly team update draft. |
| **Context** | What information should the agent use? | Project notes, meeting notes, task list, and blocker notes. |
| **Constraints** | What boundaries must it follow? | Keep it internal; do not send it; do not invent owners or dates. |
| **Output** | What should the result look like? | A concise update with progress, blockers, next steps, owners, and open questions. |
| **Review checks** | What should I verify before using it? | Check facts, dates, owners, sensitive information, and uncertainty. |

### Why this structure matters

Without clear direction, an agent may have to guess which sources matter, what format to use, what the finished result should contain, what it is allowed to do next, and what must remain under human review.

### A simple assignment formula

```text
GOAL:
What should be accomplished?

CONTEXT:
Which files, notes, or approved sources should be used?

CONSTRAINTS:
What must the agent avoid doing or assuming?

OUTPUT:
What should it create, and in what format?

REVIEW CHECKS:
What must be verified before the result is used?
```

---

## 4. Choosing Chat or an agent

Not every task needs an agent. Choose the simplest approach that can do the job well.

| Use Chat when… | Use an agent when… |
|---|---|
| You need a quick answer or explanation. | You need to combine information from several sources. |
| You want to brainstorm ideas. | You need a concrete work product. |
| You are rewriting a short piece of text. | You need to create or update files. |
| You want to think through pros and cons. | You need help with a multi-step workflow. |
| You are still figuring out what you want. | You may want to repeat the workflow later. |

Some work can begin in Chat and move to an agent when the desired output becomes clear.

**Rule of thumb:** Chat is useful for thinking and conversation. An agent is useful when you are ready to direct work toward a reviewable result.

### What makes a good first workflow?

The course recommends choosing work that is:

1. **Useful** — saves time or reduces messy organizing work.
2. **Concrete** — has a specific job.
3. **Easy to review** — a person can check the result.
4. **Clear in its output** — produces something visible, such as a brief, checklist, update, tracker, or document.

Examples include a Daily Work Brief, Weekly Team Status Brief, Meeting Prep and Follow-Up, Monthly Metrics Narrative, and Launch Readiness Brief.

---

## 5. The practical workflow: build a project brief

The course's main exercise turns scattered project information into a structured project brief.

### The problem

Project details are often spread across meeting notes, feedback documents, research notes, messages, and planning documents. Rebuilding the whole picture manually can take time. The agent's job is to organize the available information into a first draft.

### The seven-step workflow

```text
1. Gather context
       ↓
2. Define the goal
       ↓
3. Specify the output
       ↓
4. Generate a draft
       ↓
5. Review carefully
       ↓
6. Improve the instructions
       ↓
7. Reuse what works
```

### Step 1 — Gather context

Context is the information the agent should use before it begins.

The course lists examples such as:

- **Files:** Word documents, PDFs, spreadsheets, slide decks, Markdown, and text files.
- **Notes:** planning notes, research notes, and personal reminders.
- **Scripts:** video scripts, talk tracks, and call scripts.
- **Meeting context:** agendas, summaries, decisions, and action items.
- **Project documents:** briefs, plans, roadmaps, trackers, and status updates.
- **Messages:** email summaries, comments, and stakeholder feedback.
- **Data:** spreadsheet rows, survey responses, metrics, and customer feedback.
- **Prior drafts:** earlier versions, outlines, templates, and examples.

You can provide context by uploading or pasting it into a conversation, or by directing the agent to an available folder, file, document, or connected application.

**Important:** Give the agent enough relevant context to do the job, but do not encourage it to fill gaps by guessing.

### Step 2 — Check that the agent can access the context

Before asking for a finished document, ask the agent to inspect and summarize the provided folder or files.

Think about whether it can identify:

- Main project goals.
- Important stakeholders.
- Risks or concerns.
- Decisions already made.
- Information that is unclear or incomplete.

This is a context check. It helps catch missing or inaccessible source material before drafting begins.

### Step 3 — Direct the agent

The project brief assignment has three central parts:

| Part | What to specify |
|---|---|
| Goal | What the brief should help the reader understand or do. |
| Context | Which notes, files, messages, or project details to use. |
| Output | The document or other work product to create. |

### Step 4 — Review the first draft

A useful project brief draft should begin to show:

- Project summary.
- Project goals.
- Key stakeholders.
- Known risks.
- Decisions already made.
- Next steps.
- Open questions.
- Missing information that still requires review.

### Step 5 — Record improvements

| Review question | Examples |
|---|---|
| What worked well? | Good summary, useful structure, clear stakeholder list. |
| What needs improvement? | Missing context, unclear risks, incomplete decisions. |
| What needs further review? | Dates, owners, assumptions, sensitive information. |

The goal is to identify specific changes rather than simply saying that the document needs to be better.

---

## 6. Improve and package the workflow

Once you have reviewed the first draft, direct the agent to improve the existing document.

Possible improvements include making metadata easier to read, clarifying the summary, making the document more action-oriented, improving visual hierarchy and scanability, and refining the styling without changing the underlying facts.

### Improvement checks

- Is the document easier to scan?
- Is the summary clearer and more useful?
- Were the original facts preserved?
- Does the visual styling match the intended format?

### What is a Skill?

A **Skill** is a reusable set of instructions that teaches ChatGPT Work how to complete a particular workflow.

A Skill can include instructions, required inputs, examples, output format, preferences, supporting resources, boundaries, and review checks.

A saved prompt reminds you what to ask. A Skill can preserve more of the workflow itself: the inputs, steps, output expectations, and quality checks.

### When should a workflow become a Skill?

A Skill is a good fit when:

- The task is narrow and repeatable.
- The required inputs are understood.
- The output format is consistent.
- The instructions can explain what not to assume.
- Human review requirements are clear.

A Skill may be premature when the task changes every time, the source material is unpredictable, or the output format is still being worked out.

### Two creation paths described in the course

| Path | Best for |
|---|---|
| **Create with chat** | Most workflows; describe the Skill and let Work help generate it. |
| **Create with editor** | More precise control over the name, trigger description, instructions, and supporting resources. |

Availability and sharing options may depend on workspace settings and permissions.

---

## 7. More ChatGPT Work capabilities

The course introduces four capabilities that can support a workflow as it becomes more connected, repeatable, or shared.

### Capability decision guide

| Capability | Use it when… | Example |
|---|---|---|
| **Plugins** | The agent needs approved context from another source or connected app. | Read project updates from an approved tracker. |
| **Skills** | You want to reuse a stable workflow. | Generate the same style of project brief each time. |
| **Scheduled tasks** | A stable review should happen later or recur. | Prepare a weekly project update draft every Friday. |
| **Workspace Agents** | A proven workflow needs to become a governed, shared team assistant, if available. | A team-wide assistant that prepares consistent account briefs. |

Do not add complexity just because a capability exists. Start with a prompt when that is enough.

### 7.1 Plugins — bring in approved context

Plugins let Work use approved tools or sources available in the workspace. Depending on the workspace, these may include files, messages, calendars, project systems, and other connected applications.

Use a plugin when the main challenge is getting the right context, not writing a better prompt.

A responsible plugin routine:

1. Name the exact source to use.
2. Ask Work to summarize the source before drafting.
3. Ask it to cite or list the source items when that matters.
4. Separate facts from recommendations.
5. Compare the result with the original source before sharing or taking action.

A plugin provides access to context; it does **not** guarantee that the resulting answer is correct.

### 7.2 Skills — preserve a repeatable method

A strong Skill should define:

- The job it performs.
- Required inputs.
- Steps to follow.
- Required output format.
- What it must never assume or invent.
- What requires human review.
- Final quality checks.
- One or two examples of good output.

If the workflow is still changing significantly, keep testing it before packaging it.

### 7.3 Scheduled tasks — run stable work later

Scheduled tasks can run a task later or on a recurring schedule. They may be combined with plugins or Skills.

**Good candidates:**

- Every Friday, prepare a weekly project update draft.
- Every Monday, check for new campaign blockers and draft a prep note.
- Before a recurring meeting, summarize open questions from approved sources.
- At month-end, prepare a finance review draft.

**Weak candidates for unsupervised scheduling:**

- Automatically sending customer updates.
- Approving contract language.
- Deleting records.
- Publishing final launch messaging.
- Making external commitments without review.

**Course recommendation:** Run the workflow manually first. Refine the instructions, confirm the sources, and make sure the output is reviewable before scheduling it.

A good scheduled task specifies when it should run, which source or context it should use, what output it should produce, what to do when information is missing, and what must remain under human review.

### 7.4 Workspace Agents — support shared team workflows

A Workspace Agent may be appropriate when a proven workflow needs to be used by several people with consistent instructions, approved tools, ownership, permissions, and review expectations.

Before creating one, a team should consider:

- Who owns the workflow?
- Which sources and tools are approved?
- Which instructions must stay consistent?
- What must the assistant never do independently?
- How will the team review and improve the workflow?

Workspace Agents are not a replacement for the people responsible for the work. They help teams follow a shared process and produce consistent starting points for review. Availability depends on the workspace.

---

## 8. Responsible use and human review

The course repeatedly emphasizes that the human remains responsible for judgment, review, access, and approval.

### Responsible workflow checklist

- [ ] Did the agent use the correct sources?
- [ ] Is anything missing, uncertain, or unsupported?
- [ ] Did it invent owners, dates, decisions, or commitments?
- [ ] Did it preserve the underlying facts while improving readability or design?
- [ ] Does anything need approval before it is sent, shared, scheduled, or published?
- [ ] If connected sources were used, did the workflow stay within the intended context and permissions?
- [ ] If the workflow will repeat, is it stable enough to reuse or schedule?

### Keep review close to the work

“Check the output” is too vague to be a strong review instruction.

A better instruction is:

> Verify the owners, dates, source support, decisions, missing information, and sensitive details before sharing the document.

Specific checks make a workflow easier to review consistently.

### The human responsibility principle

An agent can gather information, organize it, draft a document, improve the document, and help repeat the process.

**You remain responsible for judgment and final approval.**

---

## 9. Reusable prompt templates

These templates are based on the course's frameworks. Replace the bracketed sections with your own information.

### Template A — Inspect context before drafting

```text
Review the files and notes I provided for [project/task].

Do not create the final document yet.

First:
1. List the sources you can access.
2. Summarize the main information in each source.
3. Identify project goals, stakeholders, decisions, risks, and open questions.
4. Separate confirmed facts from assumptions or interpretations.
5. Flag missing, unclear, conflicting, or unsupported information.

Do not invent details. Tell me what context is missing before moving forward.
```

### Template B — Create a project brief

```text
GOAL
Create a clear project brief for [project name].

CONTEXT
Use only the relevant information in [list the supplied files or approved sources].

CONSTRAINTS
- Do not invent facts, dates, owners, decisions, or commitments.
- Mark unclear or missing information for review.
- Separate confirmed facts from assumptions and recommendations.
- Keep sensitive information appropriate to the intended audience.

OUTPUT
Create a [Word document / other specified format] containing:
1. Project summary
2. Goals and intended outcomes
3. Key stakeholders
4. Current status
5. Decisions already made
6. Known risks and blockers
7. Next steps
8. Open questions
9. Missing information requiring review

REVIEW
Before finishing, check that the document is supported by the provided sources and flag anything that needs human verification.
```

### Template C — Improve an existing draft

```text
Review the existing [document name] and improve its clarity and usability.

Focus on:
- A clearer, more action-oriented summary
- Easier-to-scan sections and metadata
- Consistent formatting and visual hierarchy
- Clear presentation of risks, decisions, and next steps

Preserve the underlying facts. Do not invent or silently change information.

After editing, summarize:
1. What you changed
2. What information you preserved
3. What remains unclear or incomplete
4. What still needs human review
```

### Template D — Turn a tested workflow into a Skill

```text
Create a reusable Skill for this workflow: [workflow name].

The Skill should define:
1. The job it performs
2. The inputs the user must provide
3. The steps to follow
4. The required output format
5. What must never be assumed or invented
6. What requires human review
7. Final quality checks
8. One example of a good result

Keep the Skill focused on one narrow, repeatable task.
Do not add actions or permissions that are not required for the workflow.
```

### Template E — Create a safe scheduled review

```text
Schedule a recurring [weekly/monthly] review for [time and day].

Use only [approved source/context].

Prepare:
- A summary of what changed
- Important risks or blockers
- Open questions
- Recommended next steps
- A checklist for human review

If information is missing, conflicting, or unavailable, flag it instead of guessing.

Create a draft for review only. Do not send, publish, delete, approve, or make external commitments.
```

---

## 10. Quick reference

### Which capability should I start with?

```text
Need a quick answer or to think something through?
    → Chat

Need a concrete output from provided context?
    → Direct an agent

Need information from an approved connected source?
    → Consider a Plugin

Need to repeat a stable workflow?
    → Consider a Skill

Need a stable review to run later or recur?
    → Consider a Scheduled task

Need a proven workflow shared and governed across a team?
    → Consider a Workspace Agent, if available
```

### The complete workflow in one line

**Gather context → Define the goal → Specify the output → Generate a draft → Review carefully → Improve the instructions → Reuse what works.**

### Three assets from the course

By the end of the course, the learner should have:

1. **A Project Brief** — a structured document created from project context.
2. **A Project Brief Workflow** — a repeatable process for creating future briefs.
3. **A Project Brief Skill** — if Skills are available, a reusable version of the workflow's instructions and output expectations.

---

## 11. Key takeaways

1. **Assign work, not just questions.** Give the agent a goal and a concrete result to create.
2. **Context keeps work grounded.** Provide relevant sources and check that the agent can access them.
3. **Good direction reduces guessing.** State the goal, context, constraints, output, and review checks.
4. **Choose the simplest useful capability.** A prompt may be enough; add plugins, Skills, scheduling, or team agents only when the workflow needs them.
5. **Review before use.** Check facts, missing information, assumptions, sensitive details, and approvals.
6. **Improve before reusing.** Test the workflow manually, refine it, and package it only when it is stable.
7. **Humans remain accountable.** The agent can prepare work, but people retain responsibility for judgment and final approval.

---

## 12. Source

- **Course:** Agents and Workflows
- **Provider:** OpenAI Academy
- **Course level:** Intermediate
- **Estimated duration:** Approximately 90 minutes
- **Notes:** This document reorganizes and simplifies the supplied course material for study and review. Product availability, interface labels, and workspace capabilities may vary.
