# Scope AI Solutions — Study Notes

> Beginner-friendly study notes based on **OpenAI Academy: Scope AI Solutions**.  
> Learn how to move from a broad business goal to a focused AI solution proposal—with clear responsibilities, boundaries, dependencies, and measurable pilot criteria.

![Course](https://img.shields.io/badge/OpenAI%20Academy-Scope%20AI%20Solutions-111111)
![Format](https://img.shields.io/badge/Format-Study%20Notes-2563EB)
![Level](https://img.shields.io/badge/Level-Intermediate-7C3AED)

---

## Table of contents

- [1. Course overview](#1-course-overview)
- [2. The central idea: scope before building](#2-the-central-idea-scope-before-building)
- [3. The Alder case study](#3-the-alder-case-study)
- [4. Lesson 1.1 — Frame AI opportunities](#4-lesson-11--frame-ai-opportunities)
- [5. Lesson 1.2 — Discover the support workflow](#5-lesson-12--discover-the-support-workflow)
- [6. Lesson 1.3 — Prioritize and define initial scope](#6-lesson-13--prioritize-and-define-initial-scope)
- [7. Lesson 1.4 — Design a support workflow with human review](#7-lesson-14--design-a-support-workflow-with-human-review)
- [8. Lesson 1.5 — Prepare for a pilot and finalize the solution brief](#8-lesson-15--prepare-for-a-pilot-and-finalize-the-solution-brief)
- [9. The complete solution-scoping method](#9-the-complete-solution-scoping-method)
- [10. Reusable prompt library](#10-reusable-prompt-library)
- [11. Quick-reference checklists](#11-quick-reference-checklists)
- [12. Key takeaways](#12-key-takeaways)
- [13. Course completion and badge](#13-course-completion-and-badge)
- [14. Source and scope](#14-source-and-scope)

---

## 1. Course overview

**Scope AI Solutions** teaches a practical way to identify valuable AI opportunities inside real workflows and turn the strongest candidate into a focused solution plan.

| Course detail | Information |
|---|---|
| Provider | OpenAI Academy |
| Duration | Approximately 45 minutes |
| Format | Self-paced |
| Level | Intermediate |
| Intended audience | Software developers and hands-on technical practitioners |
| Expected background | Ability to write and debug code, work with APIs, use an IDE, and use version control |
| Main focus | Opportunity discovery, workflow analysis, prioritization, solution scope, human review, and pilot planning |

### What you should be able to do

By the end of the course, you should be able to:

1. Identify use cases that are well suited to generative AI.
2. Examine an existing workflow and find work that is slow, repetitive, inconsistent, or difficult to scale.
3. Compare possible use cases by their expected value and feasibility.
4. Define the information, capabilities, and human responsibilities an AI solution requires.
5. Scope a focused pilot with clear, measurable success criteria.

### What you should leave with

The course aims to give you:

- A practical method for finding AI opportunities in real workflows.
- A way to compare potential improvement with what implementation requires.
- A clear problem statement and solution plan that helps a team decide whether an idea is worth building.

---

## 2. The central idea: scope before building

A broad goal such as:

> Improve customer support with AI.

is not yet a buildable solution.

That goal could lead to many different ideas:

- Route tickets to the right team.
- Summarize customer history.
- Retrieve relevant policies.
- Draft customer responses.
- Build an agent that takes actions across systems.

These ideas have different information needs, system connections, levels of human oversight, implementation effort, and ways to measure success.

### What is solution scoping?

**Solution scoping** is the process of turning a broad business opportunity into a focused, practical AI solution.

It involves:

1. Understanding the current workflow.
2. Identifying where work is slow, repetitive, inconsistent, or difficult to scale.
3. Finding where AI could meaningfully improve that work.
4. Comparing opportunities by expected impact and implementation complexity.
5. Defining what the first version will and will not do.
6. Identifying required information, capabilities, and human responsibilities.
7. Planning a pilot with measurable success criteria.

### Right-size the solution

The goal is not to add AI to every step. The goal is to address a real need without adding complexity the workflow does not require.

A right-sized solution should make clear:

- What problem it addresses.
- What the AI is responsible for.
- What people and existing systems remain responsible for.
- What information and access the solution needs.
- What is outside the first version.
- How the team will evaluate whether it works.

> **Core principle:** Start with the work and the problem—not with a predetermined AI feature.

---

## 3. The Alder case study

The course follows **Alder**, a fictional global online retailer exploring ways to improve customer support.

Alder's support team handles thousands of requests each week through email, live chat, and phone. Requests include late shipments, refunds, and account questions.

### Alder's broad goal

Improve customer support with AI.

### The current support process

| Step | What happens | Example |
|---|---|---|
| 1. Customer request | A customer contacts support and a ticket is recorded. | “My order was supposed to arrive yesterday. Where is it?” |
| 2. Ticket triage | A support agent reads the message and identifies the issue. | Categorizes it as a delivery problem. |
| 3. Routing | The agent selects the queue and team responsible. | Sends it to delivery support. |
| 4. Investigation | The person handling the case gathers needed information. | Checks order details, shipment tracking, and shipping policy. |
| 5. Response | A support agent explains the situation and next steps. | Responds to the customer. |

### Problems in the workflow

The process can create extra work:

- A ticket sent to the wrong team needs another handoff.
- Missing order details can require a follow-up with the customer.
- Support agents may search several systems before they can respond.
- As request volume grows, tickets can wait longer for attention.
- Customers may wait longer for answers.
- Agents repeat searches and checks across similar cases.

### The three opportunities Alder considers

1. **Better ticket routing:** Reduce unnecessary handoffs by recommending the right category and queue.
2. **Customer-history or policy support:** Reduce investigation time by making relevant information easier to find.
3. **An AI support agent:** Potentially check orders and answer customers directly.

The course's process is to investigate the work before selecting among these ideas.

---

## 4. Lesson 1.1 — Frame AI opportunities

<blockquote>
**Lesson outcome:** Identify a broad AI opportunity, distinguish potential impact from complexity, and record what still needs to be checked.
</blockquote>

### 4.1 Use case ideation

Use case ideation means identifying where AI capabilities could improve an existing process or give people a new way to complete a task.

For a support team, possible capabilities include:

- Helping people find answers.
- Supporting informed decisions.
- Completing repeated work with less manual effort.
- Retrieving information.
- Handling multiple steps in a workflow.

But ideas that sound valuable may require very different levels of investment.

### 4.2 Compare impact and complexity

The course introduces two dimensions for organizing early ideas.

| Dimension | Meaning | Questions to ask |
|---|---|---|
| **Impact** | The benefit the solution could create, such as less manual effort, better service quality, or support for more customers. | How significant could the improvement be? How many people or requests would it affect? |
| **Complexity** | The effort required to build and operate the solution, including information, system connections, expertise, and human oversight. | What must be prepared, integrated, maintained, or reviewed? |

### 4.3 The impact-and-complexity matrix

| | Easier to implement | More complex to implement |
|---|---|---|
| **Higher impact** | **Focus areas** — Meaningful value with manageable effort. Example: categorize high-volume tickets using established categories and recommend a queue. | **Major projects** — Valuable opportunities that require more development or integration. Example: an AI support agent that resolves requests across order, payment, and shipping systems. |
| **Lower impact** | **Simple successes** — Small improvements with limited overall value. Example: summarize a small set of resolved tickets for a support lead's weekly review. | **Thankless tasks** — Limited benefit relative to the effort. Example: build custom integrations for a rarely used internal report that is already quick to prepare. |

The matrix is a way to organize early thinking—not a substitute for discovery.

### 4.4 Validate assumptions behind an idea

A use case's position in the matrix depends on the organization's real situation.

For ticket routing, ask:

- Are ticket categories already agreed?
- Are there reliable examples to review?
- Do support agents agree on where different requests should go?
- How often are tickets routed incorrectly?
- Does incorrect routing create meaningful delays or extra work?

For example, faster categorization may have little effect if most delays happen after a ticket reaches the correct team.

The team should review a sample of actual tickets to determine whether routing is a meaningful problem.

### 4.5 What to record for each shortlisted idea

For every idea, capture:

- The expected benefit.
- The people or workflow that could benefit.
- The assumptions behind the expected benefit.
- What information or system access may be required.
- What remains unknown and needs checking.

High-impact ideas with manageable complexity are often a strong starting point. Lower-impact ideas requiring substantial effort are usually worth deprioritizing. Larger projects may still be valuable, but their investment and dependencies need clearer investigation.

**Lesson 1.1 takeaway:** A promising AI idea needs both a meaningful business benefit and a realistic understanding of the effort required.

---

## 5. Lesson 1.2 — Discover the support workflow

<blockquote>
**Lesson outcome:** Map the existing workflow and find where AI could make a meaningful improvement.
</blockquote>

### 5.1 Understand the work before choosing a feature

A simple process diagram shows the main steps, but it does not reveal where the most time and effort are spent.

Alder needs to understand what happens inside each step:

- What does the support agent read?
- Which systems do they check?
- What information is missing?
- Where do they ask a colleague for help?
- Where do tickets wait?
- What causes reassignment or follow-up?

### 5.2 Observe actual cases

A useful discovery activity is to walk through real support tickets with the people who handle them.

Review a mix of:

- Common requests.
- Reassigned tickets.
- Cases requiring extra investigation.

Follow a request from arrival to resolution. Observe what people do, what information they use, and where work becomes difficult.

This can reveal work that formal process documentation may leave out.

### 5.3 Ask questions at each workflow stage

| Workflow stage | What to understand | Example discovery questions |
|---|---|---|
| Request arrives | Where requests come from, their volume, and the information they contain. | Which requests are most common? What information is often missing at first? |
| Ticket triage | How agents identify the issue and determine urgency. | What do you read or check before categorizing a ticket? Which requests are hardest to categorize, and why? |
| Routing | How tickets reach the right team and what causes handoffs. | How do you choose the team? What usually causes an initial mismatch? |
| Investigation | Information, systems, and decisions needed to resolve an issue. | Where do you find order details and policies? Which searches or checks take the most effort? |
| Response and resolution | How responses are prepared, reviewed, and checked for resolution. | What needs approval before responding? Why does a customer contact support again about the same issue? |

### 5.4 Separate work time from waiting time

A delay can come from different causes:

- The issue requires a difficult investigation.
- The ticket was assigned to the wrong team.
- Customer information is missing.
- An approval is needed.
- A person is waiting for another team.

Each cause suggests a different improvement.

For example, if agents spend little time writing responses but substantial time finding the right policy, improving response drafting may have limited value. Making the policy easier to find could address more of the actual work.

**The most visible activity is not necessarily the biggest opportunity.**

### 5.5 Create a workflow map

Capture:

- Each step in the process.
- Who performs it.
- What information is required.
- Which systems are used.
- Where handoffs happen.
- Where information is missing.
- Where delays or repeated effort occur.

Where possible, record how often a problem happens and how much work or waiting time it adds.

This gives the team a foundation for connecting AI capabilities to specific needs.

**Lesson 1.2 takeaway:** Observe the real workflow. Do not choose a solution based only on assumptions or the most obvious activity.

---

## 6. Lesson 1.3 — Prioritize and define initial scope

<blockquote>
**Lesson outcome:** Compare opportunities, select a focused first use case, and make explicit what the first version will do, what people will do, and what stays outside scope.
</blockquote>

### 6.1 Turn workflow findings into concrete opportunities

After discovery, Alder identifies three opportunities.

#### Opportunity 1 — Improve ticket routing

Some tickets reach the wrong team because the initial category does not accurately reflect the customer's issue.

**Proposed capability:** Read each incoming request and recommend a category and support queue for a support agent to review before assignment.

**Potential benefit:** Reduce sorting effort and delays caused by incorrect routing.

**What to check:** Reviewing and correcting a recommendation must take less time than categorizing manually, without increasing incorrect assignments.

#### Opportunity 2 — Bring relevant policies into the workflow

Agents search several documents to find the policy that applies to a case.

**Proposed capability:** Surface relevant policy passages alongside the ticket.

**Potential benefit:** Reduce search time and help agents apply policies consistently.

**What to check:** Documents must be current and clearly maintained. Finding an outdated or incomplete policy faster is not an improvement.

#### Opportunity 3 — Identify recurring customer issues

Individual tickets are resolved, but patterns across cases can be difficult to spot.

**Proposed capability:** Group related requests and summarize recurring issues, such as repeated complaints about the same delivery problem.

**Potential benefit:** Help support and product teams identify issues affecting multiple customers.

**What to check:** Similar-looking tickets may have different causes. Findings need review, and someone must be responsible for acting on them.

### 6.2 Compare expected improvement with preparation required

Discovery helps make each opportunity more specific:

- How often does the problem happen?
- How much effort does it create?
- What work would the proposed capability remove?
- What work would remain?
- What information or rules need preparation?
- What could go wrong?
- Who would review the result?

Do not assume AI will compensate for conflicting rules, outdated policies, or missing information. Include fixing those foundations in the proposed work.

### 6.3 Compare the opportunities

The course provides the following **illustrative planning assumptions** for Alder.

> These are scenario estimates for comparing options. They are not measured AI results, guaranteed savings, or standard implementation timelines.

| Opportunity | Estimated benefit | Preparation required | Estimated time to limited pilot |
|---|---|---|---|
| Improve ticket routing | Saving one minute across 5,000 weekly tickets could free about 83 support hours, including review time. Reducing reassignments from 15% to 10% would avoid 250 handoffs per week. | Confirm category definitions, review historical examples, and show recommendations in the ticketing workflow. | 2–3 weeks, assuming ticket-system access is available. |
| Surface relevant policies | Saving two minutes on 600 policy-related tickets per week could free roughly 20 support hours, including checking retrieved information. | Resolve conflicting policies, confirm document owners, and connect approved sources to the support workflow. | 4–6 weeks, including document preparation. |
| Identify recurring customer issues | Reducing a support lead's weekly analysis from six hours to two could save four hours per week. Broader value depends on whether teams act on findings. | Organize historical tickets, review groupings, and agree who will investigate and act on findings. | 2–3 weeks, assuming historical tickets are accessible. |

### 6.4 Do not confuse capacity with direct cost reduction

The course makes an important distinction:

- Time saved can give support agents more capacity to handle other requests.
- It does **not automatically mean the company spends less on staffing**.
- Build and operating costs also matter.
- Mistakes and the consequences of mistakes matter.
- Pilot testing must establish whether the estimated benefit actually occurs.

### 6.5 Choose an initial focus

For this scenario, ticket routing is selected because:

- It offers the greatest estimated time saving among the options.
- It may reduce unnecessary handoffs.
- Alder's categories are assumed to be agreed.
- Reviewed ticket examples are available.
- Engineering is assumed able to display recommendations in the existing support system.

This makes routing a reasonable first investment in the fictional scenario.

The proposed first use case is:

> Recommend a category and support queue for incoming tickets, with a human support agent reviewing the recommendation before assignment.

Policy retrieval and recurring-issue analysis remain possible future opportunities. They do not need to be included in the first release.

### 6.6 Define what is inside and outside the first version

| Area | First-version decision |
|---|---|
| Information used | Ticket subject and message, company category definitions, and routing rules |
| Recommendation | Suggested category and support queue, with a short explanation |
| Human review | Agent accepts or corrects the recommendation before assigning |
| Unclear requests | Leave for manual triage when information is insufficient or no category fits |
| Outside scope | Investigate orders, issue refunds, change accounts, close tickets, or send customer replies |

#### Example

Customer message:

> My order hasn't arrived. Can you check where it is?

The application can recommend the delivery-support queue and explain that the request concerns a late shipment.

It does **not** look up the order or contact the shipping provider. Those steps remain with the team handling the case.

### 6.7 Handle exceptions explicitly

Consider this message:

> My order is late, and I want a refund.

Both delivery support and refunds could be relevant.

Alder's support lead must decide whether an existing routing rule determines which team receives the ticket or whether it should remain in manual triage.

The application should follow the agreed rule—not invent its own priority.

**Lesson 1.3 takeaway:** A good first use case is specific, valuable, and achievable. Define boundaries and exceptions before implementation.

---

## 7. Lesson 1.4 — Design a support workflow with human review

<blockquote>
**Lesson outcome:** Separate what the AI needs to do from the information it needs and the actions that remain with the application and support team.
</blockquote>

### 7.1 Identify what the AI needs to do

Alder's first version recommends a category and queue. A human support agent reviews the recommendation before assignment.

The customer message might be:

> My order hasn't arrived. Can you check where it is?

Resolving this issue would require checking the order and delivery status. Routing the ticket is a narrower task.

The application only needs to recognize the delivery issue and recommend the appropriate team.

### 7.2 Separate behavior, context, and action

Three questions translate the agreed scope into requirements.

| Requirement | Question | Alder's example |
|---|---|---|
| **Behavior** | What should the AI do? | Interpret the ticket and recommend a category and queue, with a short explanation. Flag requests that cannot be categorized with the available information. |
| **Context** | What does it need to know? | Ticket subject and message, supported categories, and rules for choosing between them. |
| **Action** | What needs to happen in another system? | The ticket must be assigned, but the support agent performs that step. The AI does not need permission to update the ticket. |

These are different design questions. The model's output is not the same as an action the application or a person performs.

### 7.3 Provide the information needed for the decision

The AI may recognize a delivery complaint, but it cannot reliably select Alder's internal queue without knowing how the company organizes support.

For example, Alder may distinguish:

- An order that has not shipped.
- An order marked as delivered but never received.

The routing guidance should explain whether these cases go to different teams and what to do when a message does not provide enough detail.

If a routing decision depends on information outside the ticket—such as a customer's service tier—the team must decide how that information will be provided or whether those cases should remain in manual triage.

### 7.4 Add capabilities only when the scope requires them

Order-system access might help resolve a delivery issue, but it is not automatically required to route the ticket.

Likewise, recommending a queue does not require permission to change the ticket assignment.

If a later version assigns tickets after approval, that introduces additional requirements:

- A connection to the ticketing system.
- Permission to update tickets.
- Checks for failed or incorrect assignments.

For the first version, the narrower requirement is to interpret a ticket using routing guidance and return a recommendation for review.

### 7.5 Design the workflow around the support agent

The recommendation should appear where agents already handle tickets.

Making agents copy requests into a separate tool and transfer results back could add work and reduce the benefit.

#### Proposed workflow

```text
New support ticket arrives
          |
          v
Application uses ticket + Alder's routing guidance
          |
          v
Usable recommendation available?
       /           \
     Yes            No
      |              |
      v              v
Show category,    Keep ticket for
queue, and reason manual triage
      |              |
      v              |
Support agent       |
reviews and accepts |
or corrects         |
      |              |
      +-------+------+
              |
              v
     Support agent assigns ticket
```

### 7.6 Example recommendation

**Customer message**

“My order was supposed to arrive yesterday. Where is it?”

**Suggested category:** Delivery issue  
**Suggested queue:** Delivery support  
**Reason:** The customer is asking about an overdue delivery.

**Available actions:**

- Accept suggestion.
- Change category or queue.

### 7.7 Walk through the experience before building

Review a sketch of the workflow with support agents and use example tickets.

Ask:

1. Can the agent quickly compare the suggestion with the customer's message?
2. Is correcting a suggestion straightforward?
3. Is it clear which tickets still need review or manual triage?

An accurate recommendation can still be a poor workflow if it is difficult to review. An unclear status can also leave a ticket waiting because someone assumes it has already been assigned.

**Lesson 1.4 takeaway:** Design the entire human-and-AI workflow, not just the model's response.

---

## 8. Lesson 1.5 — Prepare for a pilot and finalize the solution brief

<blockquote>
**Lesson outcome:** Confirm data, access, and safeguards; define fair pilot measures; and turn the proposal into a solution brief.
</blockquote>

### 8.1 Confirm the information the application will use

Alder's application depends on category definitions, routing rules, and example tickets.

| What to check | Why it matters |
|---|---|
| Current routing guidance | Category definitions and queue names must reflect current support operations. Conflicting rules need resolving. |
| Reviewed ticket examples | Historical assignments are not automatically correct. Experienced agents should check examples before using them as references or evaluation material. |
| Coverage of different requests | Include common issues, ambiguous messages, and cases requiring manual triage—not only easy examples. |
| Sensitive information | Tickets may contain personal or account details. Confirm what is needed and remove or mask unnecessary information. |

An old ticket assignment may reflect a previous routing rule. Using it without review could teach the application an outdated pattern.

### 8.2 Confirm system access and failure handling

Engineering needs to determine how the application will read tickets and display recommendations in the existing support system.

The first version needs only the access required for those tasks. The agent remains responsible for assignment.

The team should also agree on fallback behavior.

| Situation | Expected handling |
|---|---|
| Application unavailable | Tickets remain accessible through the existing manual process. |
| Recommendation names an unsupported queue | Flag it for manual triage rather than presenting it as valid. |
| Support agent spots a recurring mistake | Provide a clear way to report it so the team can investigate and update the guidance or application. |

A good workflow should remain usable when recommendations are imperfect—not only when everything works.

### 8.3 Assign owners to unresolved requirements

Every outstanding requirement needs someone responsible for resolving it.

In Alder's scenario:

- **Support lead:** Own routing guidance and example review.
- **Engineering:** Confirm system access and implement fallback behavior.
- **Appropriate privacy or security reviewer:** Confirm how ticket information should be handled.

Record what is ready, what remains unresolved, who owns it, and whether it must be addressed before the pilot.

### 8.4 Define what success looks like

Alder selected routing because it could reduce manual effort and unnecessary handoffs.

The earlier figures are estimates to test—not results the team can promise.

Before introducing the feature, establish a **baseline** using the current process. The team needs a fair comparison between normal triage and the AI-assisted workflow.

### 8.5 Pilot measures

The course describes three main measures.

| Measure | What to measure | Example indication of improvement |
|---|---|---|
| **Recommendation quality** | Whether suggested categories and queues follow agreed routing rules, using tickets reviewed by experienced support agents. | Recommendations meet an agreed quality target, with particular attention to urgent or sensitive requests. |
| **Triage effort** | Time spent reading, reviewing, correcting, and assigning tickets. | Average reduction of one minute per ticket, after including review and correction time. |
| **Reassignments** | Percentage of tickets moved to another team because the initial assignment was incorrect. | Reduction from an assumed 15% baseline toward 10%. |

### 8.6 Evaluate measures together

Do not judge the pilot using only one metric.

- Fast recommendations do not help if correcting them takes longer than manual triage.
- Fewer reassignments matter less if the review process creates substantial extra work.
- A strong overall quality score should not hide serious mistakes in urgent or sensitive categories.

The pilot should include the kinds of tickets Alder normally receives, including unclear messages and requests involving more than one issue.

Testing only straightforward delivery questions could make the feature appear more effective than it would be across the full queue.

Compare similar groups of tickets and account for differences in complexity and support-agent experience. Include cases where the application cannot provide a suggestion; they still contribute to overall workload.

### 8.7 Agree on decision criteria before reviewing results

Before the pilot, the support lead and engineering team should agree on:

- Acceptable recommendation quality.
- The improvement needed to justify the investment.
- Mistakes that would prevent expansion.
- How operating costs will be considered.

For example, confusing two general product queues may create extra work, while misrouting an urgent account-access request could delay important help.

If the pilot shows useful time savings, fewer incorrect assignments, and manageable operating costs, Alder has a basis for expanding.

If it falls short, the team can decide whether to:

- Revise the application.
- Improve routing guidance.
- Reconsider the approach.

### 8.8 Final solution brief

Alder can bring the decisions together in a concise proposal.

| Section | Alder's proposed solution |
|---|---|
| **Business need** | Reduce manual ticket-triage effort and unnecessary handoffs between support teams. |
| **Proposed capability** | Recommend a category and support queue, with a short explanation displayed alongside the ticket. |
| **People and responsibilities** | Support agents review recommendations, make corrections, and assign tickets. The application does not investigate or resolve customer issues. |
| **Required information** | Current category definitions, routing rules, and reviewed examples covering common and difficult requests. |
| **Safeguards** | Limit access to what the feature needs, exclude unnecessary sensitive information, and preserve manual triage when a recommendation is unavailable or unusable. |
| **Pilot targets** | Test a one-minute reduction in average triage effort and a reduction in incorrect reassignments from 15% to 10%, while meeting agreed recommendation-quality requirements. |
| **Open requirements and owners** | Support confirms guidance and examples; engineering confirms integration and operating costs; appropriate reviewers confirm data-handling requirements. |

**Important:** The time-saving estimates are pilot targets, not guaranteed benefits. Keep assumptions and unresolved questions visible in the brief.

### 8.9 Agree on the next step

Before starting a limited pilot, agree on:

- Who will participate.
- Which tickets will be included.
- Who will review the results.
- How long the pilot needs to run to provide a useful comparison.

Expansion should depend on the evidence. Policy retrieval and recurring-issue analysis can remain possible future opportunities rather than being added to the first release.

**Lesson 1.5 takeaway:** A solution is not ready just because the feature is described. The team also needs trusted information, access, safeguards, owners, and measurable decision criteria.

---

## 9. The complete solution-scoping method

The course's process can be condensed into five stages.

<details>
<summary><strong>Stage 1 — Find an opportunity</strong></summary>

Start with a business goal and identify where AI could support a specific activity.

Ask:
- What work is slow, repetitive, inconsistent, or difficult to scale?
- Who experiences the problem?
- What benefit could an improvement create?
- What assumptions still need checking?

Output: A shortlist of possible use cases with expected benefits and unknowns.
</details>

<details>
<summary><strong>Stage 2 — Map the workflow</strong></summary>

Observe real work and follow requests from beginning to end.

Capture:
- Steps and responsibilities.
- Information used.
- Systems involved.
- Handoffs.
- Missing information.
- Work time and waiting time.
- Repeated effort and exceptions.

Output: A workflow map grounded in actual cases.
</details>

<details>
<summary><strong>Stage 3 — Compare options and choose a focus</strong></summary>

Compare the possible benefits with the preparation and complexity required.

Consider:
- Frequency and scale of the problem.
- Work that could be reduced.
- Work that remains.
- Required data and integrations.
- Potential mistakes and their consequences.
- Build and operating costs.

Output: One focused first use case, with other ideas retained as possible future opportunities.
</details>

<details>
<summary><strong>Stage 4 — Define the solution and responsibilities</strong></summary>

Specify:
- **Behavior:** What should the AI do?
- **Context:** What information does it need?
- **Action:** What must happen in another system or by a person?

Then define:
- Human review and approval.
- Exception handling.
- Manual fallback.
- System access.
- What is explicitly outside scope.

Output: A proposed workflow with clear boundaries and responsibilities.
</details>

<details>
<summary><strong>Stage 5 — Prepare and evaluate a pilot</strong></summary>

Confirm:
- Data quality and current guidance.
- Representative, reviewed examples.
- Access and permissions.
- Privacy and security requirements.
- Failure handling.
- Owners for unresolved requirements.
- Baseline measurements and success criteria.

Output: A solution brief and limited pilot plan that supports a decision to proceed, revise, or reconsider.
</details>

### One-page scoping canvas

Use this structure to capture a new opportunity.

| Field | Questions to answer |
|---|---|
| Business goal | What outcome is the organization trying to improve? |
| Current workflow | How is the work done today? |
| Problem | Where is work slow, repetitive, inconsistent, or difficult to scale? |
| Evidence | What real cases, observations, or measurements support the problem? |
| Proposed use case | What specific part of the workflow could AI improve? |
| Expected benefit | What could improve, for whom, and at what scale? |
| Feasibility and complexity | What data, access, preparation, expertise, and oversight are required? |
| Behavior | What should the AI do? |
| Context | What information does it need? |
| Action | What should a person or system do with the result? |
| Human responsibilities | Who reviews, corrects, approves, or handles exceptions? |
| Out of scope | What will the first version explicitly not do? |
| Safeguards | What information and access are necessary? What happens when the solution fails? |
| Baseline | How does the current process perform? |
| Pilot measures | How will quality, effort, outcomes, and cost be evaluated? |
| Open requirements | What remains unresolved, who owns it, and must it be addressed before the pilot? |
| Decision criteria | What evidence supports expanding, revising, or reconsidering the solution? |

---

## 10. Reusable prompt library

These are study prompts adapted from the course's methods. They are practical ways to apply the concepts; they are not presented as verbatim course-provided prompts.

### 1. Identify workflow opportunities

```text
Help me identify potential AI opportunities in this workflow.

Business goal:
[Describe the desired business outcome]

Current workflow:
[Describe the steps, people involved, systems, and information used]

Known problems:
[Describe slow, repetitive, inconsistent, or difficult-to-scale work]

Analyze the workflow and identify specific opportunities where
AI could meaningfully improve the work.

For each opportunity, explain:
- The problem it addresses
- Who would benefit
- The expected improvement
- What evidence supports the opportunity
- What assumptions still need checking

Do not recommend a solution before examining the workflow.
Separate observed facts from assumptions.
```

### 2. Compare impact and complexity

```text
Compare these proposed AI use cases by impact and implementation complexity.

For each use case, assess:
- Expected benefit and who it affects
- Frequency or scale of the problem
- Information and data preparation required
- System connections and access required
- Human review and operational responsibilities
- Risks and consequences of mistakes
- Unknowns that need investigation

Place each opportunity in an impact-and-complexity matrix:
- Focus areas
- Major projects
- Simple successes
- Thankless tasks

Explain which assumptions require evidence.
Do not invent measurements, costs, or implementation timelines.
```

### 3. Discover a workflow

```text
Help me prepare a workflow-discovery session.

Workflow:
[Describe the process]

Create discovery questions for each step that explore:
- Who performs the work
- What information they need
- Which systems they use
- Where handoffs happen
- What causes rework or delays
- What is work time versus waiting time
- Which cases are difficult or ambiguous

Also suggest what kinds of real examples we should review.
Do not assume the documented workflow contains every activity.
```

### 4. Prioritize opportunities

```text
Help compare these workflow opportunities and recommend one
focused first use case for further investigation.

For each option, compare:
- Expected benefit
- Evidence and assumptions
- Preparation required
- Data and system dependencies
- Human oversight
- Risks and operating effort
- What can realistically be included in an initial pilot

Keep estimates clearly labeled as assumptions unless I provide
measured evidence.

Explain why one option is a better initial focus and what should
remain outside the first version.
```

### 5. Define behavior, context, and action

```text
Help scope the first version of this AI solution.

Proposed use case:
[Describe the specific workflow improvement]

Separate requirements into:
1. Behavior — what the AI should do
2. Context — what information it needs
3. Action — what a person or another system must do

Also define:
- Human review and approval
- Unclear or unsupported cases
- Manual fallback
- Required system access
- Capabilities that are not needed
- What is explicitly outside scope

Do not add features merely because they are technically possible.
Flag unresolved business rules and dependencies.
```

### 6. Design a human-reviewed workflow

```text
Design a proposed workflow for this AI-assisted process.

Show:
- How work enters the process
- What information the application uses
- What the AI recommends or produces
- How a person reviews and corrects it
- What happens when the result is missing or unusable
- What action remains with the person or existing system

Identify where the human review happens and how the workflow
continues if the application is unavailable.

Keep the proposed workflow within the agreed scope.
```

### 7. Prepare a pilot plan

```text
Help prepare a limited pilot for this scoped AI solution.

First identify:
- Required information and its owners
- Data quality and representative examples
- Required access and system dependencies
- Privacy and security review needs
- Fallback behavior
- Unresolved requirements and their owners

Then propose measurable pilot criteria using a baseline.

Include suitable measures for:
- Output or recommendation quality
- Human review and correction effort
- Workflow outcomes
- Operating effort or cost

Separate measured baseline values from planning assumptions.
Explain what evidence would support proceeding, revising,
or reconsidering the solution.
```

### 8. Draft a solution brief

```text
Using only the confirmed information I provide, draft a focused
AI solution brief.

Include:
- Business need
- Current workflow and problem
- Proposed capability
- People and responsibilities
- Required information
- System access and dependencies
- Human review and exception handling
- Safeguards
- What is outside scope
- Pilot measures and targets
- Open requirements and owners
- Decision criteria for next steps

Separate confirmed decisions, assumptions, and unresolved questions.
Do not present estimated benefits as guaranteed results.
Return the brief for review; do not treat it as approval to build.
```

---

## 11. Quick-reference checklists

### Before choosing an AI opportunity

- [ ] Is the business goal clear?
- [ ] Is there a real workflow and a specific problem?
- [ ] Have people who perform the work been consulted?
- [ ] Have actual cases or examples been reviewed?
- [ ] Is the expected benefit specific?
- [ ] Is the implementation effort understood well enough to compare?
- [ ] Are assumptions and unknowns visible?

### Before defining initial scope

- [ ] Is the first use case specific and focused?
- [ ] Is the AI's behavior clearly described?
- [ ] Is the required context or information identified?
- [ ] Are system actions separated from AI recommendations?
- [ ] Are human responsibilities explicit?
- [ ] Are ambiguous or unsupported cases handled?
- [ ] Is manual fallback defined?
- [ ] Is the first version's out-of-scope list explicit?

### Before starting a pilot

- [ ] Is routing or workflow guidance current and consistent?
- [ ] Have example records been reviewed by knowledgeable people?
- [ ] Do examples cover common, ambiguous, and difficult cases?
- [ ] Is unnecessary sensitive information removed or masked?
- [ ] Is access limited to what the feature needs?
- [ ] Is failure handling clear?
- [ ] Does each unresolved requirement have an owner?
- [ ] Has the current workflow baseline been measured?
- [ ] Are success criteria agreed before reviewing results?

### Before expanding a solution

- [ ] Does output quality meet the agreed target?
- [ ] Does human review and correction take acceptable effort?
- [ ] Has the workflow outcome improved?
- [ ] Are important or sensitive mistakes understood?
- [ ] Are operating costs manageable?
- [ ] Does the evidence justify expansion?
- [ ] Should the team proceed, revise, or reconsider?

---

## 12. Key takeaways

1. **Start with the business problem.** A broad ambition is not yet a solution.
2. **Study the real workflow.** Observe actual cases, people, handoffs, information gaps, and waiting time.
3. **Compare value with feasibility.** Consider both the possible benefit and the work required to deliver and operate the solution.
4. **Choose a focused first use case.** Do not include every promising idea in the first release.
5. **Make boundaries explicit.** Define what the AI does, what information it needs, what actions remain with people or systems, and what is outside scope.
6. **Design the human workflow.** Review, correction, manual triage, and fallback are part of the solution.
7. **Prepare the foundations.** Current guidance, reviewed examples, appropriate access, and clear ownership matter.
8. **Measure before and during the pilot.** Establish a baseline and evaluate quality, effort, outcomes, and operating costs together.
9. **Treat estimates as hypotheses.** Planning assumptions are not measured results or guaranteed savings.
10. **Use evidence to decide what happens next.** Proceed, revise, or reconsider based on the pilot.

> **The main lesson:** A good AI solution is not the biggest or most autonomous one. It is a right-sized response to a real workflow problem, with clear responsibilities and evidence of whether it helps.

---

## 13. Course completion and badge

The course states that earning an OpenAI Academy course badge requires both:

1. Completing the learning pathway.
2. Passing the assessment with a score of at least **80%**.

After both requirements are met, the course says **Accredible** will email a link to view the digital badge. The email goes to the address used to sign up for OpenAI Academy, or the email associated with the ChatGPT account if Academy registration used Sign-In with Chat.

The badge can be shared on LinkedIn, other social platforms, or internally with colleagues and team members.

---

## 14. Source and scope

These notes are based on the user-provided OpenAI Academy course material titled **Scope AI Solutions**.

The guide reorganizes and simplifies the supplied material while preserving its five-lesson structure, Alder scenario, impact-and-complexity framework, workflow-discovery questions, use-case comparisons, initial-scope decisions, human-review design, pilot measures, and solution-brief structure.

**Scope notes:**

- The Alder retailer and its figures are a fictional course scenario.
- The ticket-routing estimates are illustrative planning assumptions—not measured results, guaranteed savings, or standard implementation timelines.
- The adapted prompt library is a practical study aid based on the course's methods, not a claim that each prompt appears verbatim in the course.
- This guide is not a replacement for the original course or an organization's own workflow evidence, requirements, or review processes.
- Confirm current requirements, data permissions, system access, and operating constraints with the people responsible.

---

*End of notes — scope the problem, understand the workflow, and prove the value before expanding. 🚀*
