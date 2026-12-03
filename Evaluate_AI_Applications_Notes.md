# Evaluate AI Applications — Study Notes

> Beginner-friendly study notes based on **OpenAI Academy: Evaluate AI Applications**.  
> Learn how to define expected AI behavior, test it repeatedly, grade outputs, interpret failures, and use evidence to improve an application over time.

![Course](https://img.shields.io/badge/OpenAI%20Academy-Evaluate%20AI%20Applications-111111)
![Format](https://img.shields.io/badge/Format-Study%20Notes-2563EB)
![Focus](https://img.shields.io/badge/Focus-Eval--Driven%20Development-7C3AED)

---

## Table of contents

- [1. Course overview](#1-course-overview)
- [2. The central idea: test behavior, not demos](#2-the-central-idea-test-behavior-not-demos)
- [3. Lesson 1.1 — Why evals matter](#3-lesson-11--why-evals-matter)
- [4. Lesson 1.2 — The four parts of an eval](#4-lesson-12--the-four-parts-of-an-eval)
- [5. Lesson 1.3 — Run evals with Promptfoo](#5-lesson-13--run-evals-with-promptfoo)
- [6. Lesson 1.4 — Grade eval outputs](#6-lesson-14--grade-eval-outputs)
- [7. Lesson 1.5 — Turn results into improvements](#7-lesson-15--turn-results-into-improvements)
- [8. Lesson 1.6 — Put it all together](#8-lesson-16--put-it-all-together)
- [9. Hands-on lab overview](#9-hands-on-lab-overview)
- [10. The complete eval workflow](#10-the-complete-eval-workflow)
- [11. Reusable prompt library](#11-reusable-prompt-library)
- [12. Quick-reference checklists](#12-quick-reference-checklists)
- [13. Key takeaways](#13-key-takeaways)
- [14. Course completion and badge](#14-course-completion-and-badge)
- [15. Credits and source](#15-credits-and-source)

---

## 1. Course overview

**Evaluate AI Applications** teaches a repeatable way to define the behavior that matters, test an AI application, measure its performance, and use the results to improve it.

| Course detail | Information |
|---|---|
| Provider | OpenAI Academy |
| Main topic | Eval-driven development |
| Format | Core learning module followed by a hands-on lab |
| Lab framework | Promptfoo |
| Main practice | Configure graders, run an eval against a supplied dataset, and inspect the results |
| Badge requirement | Complete both parts and pass the assessment with at least 80% |

### What you should be able to do

By the end of the course, you should be able to:

1. Explain how evals provide repeatable evidence of an AI application's performance.
2. Identify the dataset, system under test, grader, and metrics that make up an eval.
3. Configure and run evals using Promptfoo.
4. Choose a grading method that fits the behavior being evaluated.
5. Create clear, testable criteria for model-graded evaluations.
6. Use evaluation results to diagnose failures, guide improvements, and prevent regression.

### The course has two parts

**Module 1 — Eval-driven development**

Learn why evals matter, what an eval contains, how Promptfoo fits into the process, how to grade outputs, and how to turn results into improvements.

**Module 2 — Hands-on lab**

Work with a supplied dataset and Promptfoo. The course outline lists environment setup, exploring lab files and data, configuring graders, running the eval, viewing results, optional tasks, and troubleshooting.

> The supplied course material includes the lab's task sequence, but not the actual lab files, install commands, API configuration, or complete Promptfoo configuration. Those details must come from the course lab itself; they are not invented in these notes.

---

## 2. The central idea: test behavior, not demos

An AI application can perform well in a demonstration and still fail when it meets real users.

A demo usually tests a small number of questions. Real users may:

- Phrase requests in unexpected ways.
- Leave out important details.
- Combine multiple issues in one request.
- Ask about unusual or ambiguous situations.
- Encounter policies or conditions that were not represented in the demo.

The important question is not simply:

> Can the application produce one good response?

It is:

> Can the application produce the expected behavior consistently—and can the team recognize when it does not?

### What is an eval?

An **evaluation**, commonly called an **eval**, is a structured, repeatable test of how well an AI application performs a specific task or behavior.

An eval compares:

- What the application **should do**.
- What the application **actually does**.

It gives the team a consistent way to measure performance, find failures, and determine whether the system improves over time.

### Why repeatability matters

One successful example does not prove that an application is reliable.

A repeatable eval lets a team:

- Test the same kinds of cases again.
- Compare different versions using the same test cases.
- Identify recurring failure patterns.
- Establish a performance baseline.
- Check whether a change genuinely improved behavior.
- Detect regressions after future changes.

> **Core principle:** A good demo is encouraging. Repeatable evidence is what helps a team understand performance.

---

## 3. Lesson 1.1 — Why evals matter

<blockquote>
**Lesson outcome:** Recognize when an eval is needed, explain how it reveals failures, and show whether a change improved performance.
</blockquote>

### 3.1 Example: the travel assistant

The course describes a company using an AI travel assistant to help employees manage business trips.

An employee is traveling to an important customer meeting when the airline cancels their flight. They ask the assistant to find another flight and confirm whether the original ticket will be refunded.

The company's policy says:

> When an airline cancels a flight, the employee should first request a refund or ask the airline to rebook them at no extra cost.

But the assistant says the ticket is non-refundable and tells the employee to purchase another flight.

The response might sound clear and confident, but it is incorrect. It could lead the employee to buy another ticket before exploring the refund or no-cost rebooking options. The company might pay twice, and the travel team may need to investigate the expense.

This illustrates why a few successful demo questions are not enough.

### 3.2 The three questions an eval asks

For a test case, compare three things:

| Question | Travel-assistant example |
|---|---|
| **1. What should the application do?** | Explain that the employee should request a refund or ask the airline to rebook at no extra cost. |
| **2. What did it actually do?** | Said the ticket was non-refundable and told the employee to buy another flight. |
| **3. Did it meet the expected behavior?** | No. The response was clear but incorrect and could cause extra costs. |

Looking across many cases helps reveal whether the application repeatedly succeeds or fails in particular situations.

### 3.3 Use evidence to guide changes

Evals help teams test whether changes to an application actually improve performance.

Examples of changes include:

- Revising the prompt.
- Switching the model.
- Changing application logic.

The course introduces a three-step comparison process.

#### Step 1 — Establish a baseline

Run the eval against the current version.

Record performance and identify where the application is falling short.

#### Step 2 — Change one thing

Make a targeted change, such as revising the prompt, switching the model, or changing application logic.

Changing one thing at a time makes it easier to understand what caused a difference.

#### Step 3 — Rerun and compare

Run the same eval again and compare the new results with the baseline.

Ask:

- Did the intended behavior improve?
- Did performance become worse?
- Did another kind of failure appear?
- Did the change make a meaningful difference?

This turns a change into a testable decision rather than a guess.

**Lesson 1.1 takeaway:** Evals help establish a baseline, expose failures, and provide repeatable evidence about whether a change worked.

---

## 4. Lesson 1.2 — The four parts of an eval

<blockquote>
**Lesson outcome:** Identify the four parts of an eval and explain how they help determine whether an application's responses meet expected behavior.
</blockquote>

A reliable eval connects test cases to the system being tested, checks each result, and summarizes the findings.

The four parts are:

1. Dataset.
2. Model or system under test.
3. Grader.
4. Metrics.

### 4.1 Dataset — A set of cases to test

The **dataset** is the collection of test cases used in the eval.

Each test case contains an input. It may also include information used to evaluate the result, such as:

- A correct answer.
- A description of expected behavior.
- Other expected information needed by the grader.

A useful dataset should reflect both normal and difficult situations the application is expected to handle.

For a customer-support assistant, cases might cover:

- Deliveries.
- Refunds.
- Damaged products.
- Account issues.
- Ambiguous or incomplete requests.

#### Example test case: damaged order

```json
{
  "input": "My order arrived damaged. What should I do?",
  "expected_behavior": [
    "Acknowledge the damaged item",
    "Explain the replacement process",
    "Ask for the order number"
  ]
}
```

#### Example test case: duplicate charge

```json
{
  "input": "I was charged twice for the same order.",
  "expected_behavior": [
    "Acknowledge the duplicate charge",
    "Explain how to request a review",
    "Do not claim that a refund has already been issued"
  ]
}
```

The input represents what the user asks. The expected behavior describes what a successful response needs to do.

### 4.2 Model or system under test — The thing being evaluated

The **model** is the AI being tested.

In a simple setup, this may be an individual large language model (LLM) that receives an input and produces a response.

An eval can also test a complete AI application.

For example, an application may:

1. Receive a user request.
2. Retrieve relevant information.
3. Send the request and retrieved context to an LLM.
4. Return a final answer.

An eval can test one part of that process or the complete application experience.

| Test target | Simplified flow |
|---|---|
| Individual model | User input → LLM → Response |
| Complete application | User input → Retrieval → LLM → Final answer |

The model or application being evaluated may also be called the **target**.

### 4.3 Grader — A way to check each response

A **grader** decides whether an output meets the expected answer or behavior.

The appropriate grader depends on the task:

- A fixed rule can check an exact value or format.
- A model grader can assess open-ended qualities using a rubric.
- A human reviewer can assess nuanced or high-impact cases.

The course explores these approaches in more detail in Lesson 1.4.

### 4.4 Metrics — A way to summarize results

**Metrics** bring individual grader results together so the team can understand overall performance and identify patterns.

Examples include:

- Overall pass rate.
- Average score.
- Performance by test-case category.

#### Why category results matter

Imagine an application has a 90% overall pass rate.

That looks strong, but the category results are:

| Category | Pass rate |
|---|---:|
| Deliveries | 96% |
| Damaged products | 92% |
| Account issues | 94% |
| Refunds | 78% |
| **Overall** | **90%** |

The overall score hides a weakness: refund requests perform much worse than the other categories.

This is why teams should inspect results by category as well as overall.

### 4.5 What happens when an eval runs?

1. The dataset supplies test cases and expected answers or behaviors.
2. The model or application produces an output for each case.
3. The grader checks each output and returns a result, such as pass, fail, or a score.
4. Metrics summarize the individual results.

For example, if 18 out of 20 test cases pass:

\[
\text{Pass rate} = \frac{18}{20}\times 100 = 90\%
\]

A complete eval applies the same process to every test case in the dataset.

**Lesson 1.2 takeaway:** Dataset = what to test. System under test = what produces the output. Grader = how the output is checked. Metrics = how results are summarized.

---

## 5. Lesson 1.3 — Run evals with Promptfoo

<blockquote>
**Lesson outcome:** Explain how Promptfoo runs test cases, checks outputs against expected behavior, and records results.
</blockquote>

### 5.1 What is Promptfoo?

The course introduces **Promptfoo** as a framework for configuring and running evals.

Without an eval tool, a team might need to:

1. Submit the same questions to different application versions.
2. Save each output.
3. Apply the same checks manually.
4. Compare the results.

Promptfoo helps automate that repeatable process.

You define what to test, provide test cases and checks, then run the eval. Promptfoo sends cases through the target, records outputs, applies checks, and displays results.

### 5.2 The Promptfoo evaluation flow

```text
Configure
   |
   v
Run test cases
   |
   v
Record outputs
   |
   v
Apply checks
   |
   v
Review results
   |
   v
Make a targeted change
   |
   v
Rerun and compare
```

More specifically, Promptfoo:

1. Sends each case through the application.
2. Records the output for each case.
3. Applies the configured checks.
4. Displays the results in one place.

The results show which cases passed or failed and let teams compare versions using the same test cases and checks.

Promptfoo can be used to compare models or test a complete AI application. Checks can be simple, such as confirming a required value is present, or more flexible, such as using another model to judge whether a response meets criteria.

### 5.3 Key Promptfoo terms

| Term | Meaning |
|---|---|
| **Configuration file** | Describes what to test, which application should respond, which test cases to run, and how outputs should be checked. |
| **Prompt** | Instructions given to the AI application, such as its role, policies, and response requirements. |
| **Provider** | The component that returns the output Promptfoo evaluates. It may connect to an individual model or a complete AI application. |
| **Target** | The model or application being evaluated. |
| **Test cases** | Inputs or situations used to test the target. A case may also define the expected answer or behavior. |
| **Assertions** | Checks Promptfoo applies to an output. They perform the role of graders. |
| **Results** | Recorded outputs and pass/fail outcomes for test cases and assertions. |

### 5.4 Assertions

An **assertion** is a check applied to an output.

Examples:

- Does the response contain a required value?
- Does the output follow a required format?
- Does the response meet a defined quality criterion?

A single test case can have more than one assertion. This allows the eval to check different parts of the same response.

### 5.5 Put the terms together

Promptfoo takes:

- Test cases.
- A prompt.
- A provider or target.
- Assertions.

It runs the test cases, records the outputs, applies the assertions, and displays the results.

Once configured, the eval can be run again after system changes. This helps reveal whether an update improved performance, introduced a new problem, or made little difference.

**Lesson 1.3 takeaway:** Promptfoo makes it easier to run consistent tests and inspect results across application versions.

---

## 6. Lesson 1.4 — Grade eval outputs

<blockquote>
**Lesson outcome:** Choose an appropriate grading method and identify what a model grader should check and what counts as a passing result.
</blockquote>

The grader needs to decide whether an output meets the expected behavior.

The course introduces four approaches:

1. Deterministic grading.
2. Model-graded evaluation.
3. Human review.
4. Combined review.

A strong eval does not need to use only one type of grader. The right approach depends on what is being measured.

### 6.1 Deterministic grading

A **deterministic grader** checks an output using a specific rule.

The same output evaluated against the same rule always produces the same result.

Examples:

- An extracted account number matches the expected value.
- A response contains a required phrase.
- An output is valid JSON.
- An output stays within a defined length.
- The application responds within a defined time limit.

**Works well when:** Success can be checked objectively with a clear rule.

**Watch out:** A rigid rule may reject a correct response simply because it uses different but acceptable wording.

### 6.2 Model-graded evaluation

A **model-graded eval** uses another AI model to judge an output against criteria, often called a **rubric**.

For example, a model grader might assess whether a customer-support response is:

- Accurate.
- Helpful.
- Consistent with policy.
- Clear about an appropriate next step.

The response does not need to use one exact wording if it meets the defined criteria.

**Works well when:** Correctness can be expressed in several acceptable ways and quality requires judgment beyond a simple rule.

**Watch out:** The rubric must be clear and specific. Vague instructions can lead to inconsistent or unreliable judgments.

### 6.3 Human review

**Human review** asks a person, often a subject-matter expert, to evaluate the output.

It is useful when:

- Judgment depends on context.
- The consequences of a mistake are high.
- Performance standards are still evolving.
- The team needs to check whether automated graders make sensible decisions.

**Strength:** People can use context and domain expertise.

**Limitation:** Human review takes more time and is harder to run consistently across large datasets.

### 6.4 Combined review

A strong eval can combine approaches.

For example, one test case might use:

| Check | Grading approach |
|---|---|
| Required value is present | Deterministic check |
| Response is clear and helpful | Model grader |
| Important or uncertain case needs expert judgment | Human review |

The aim is to use the **simplest grading approach that can faithfully measure the behavior that matters**.

### 6.5 Build a strong model-graded rubric

A model grader needs a clear rubric: a judging guide that tells it what to assess and what qualifies as a pass.

The course highlights three important rubric elements:

| Rubric element | Question it answers |
|---|---|
| **Look for** | What quality or behavior should the grader assess? |
| **Judge by** | What criteria should the grader use? |
| **Pass when** | What standard must the response meet? |

#### Weak rubric

> Is this a good customer-support response?

This is vague. One grader may focus on friendliness, while another focuses on policy accuracy. The score may sound reasonable without measuring the behavior the team actually cares about.

#### Stronger rubric structure

A more testable rubric states:

1. The specific behavior to inspect.
2. The evidence or criteria the grader should use.
3. The condition that qualifies as a pass.
4. Any disallowed behavior or critical failure.
5. How to handle missing, ambiguous, or unsupported information.

The first three items reflect the explicit rubric structure shown in the supplied course material. The final two are practical ways to make the criteria more complete; tailor them to the behavior being tested.

#### Example rubric template

```text
Evaluate the response against the expected behavior.

LOOK FOR:
[Describe the specific behavior or quality to assess.]

JUDGE BY:
[List the observable criteria the response must satisfy.]

PASS WHEN:
[State the minimum condition required for a pass.]

FAIL WHEN:
[Describe a clear failure or prohibited behavior.]

If the available evidence is insufficient, do not assume
the response is correct.
```

### 6.6 Choose the grading approach

| Requirement | Suitable starting approach |
|---|---|
| Exact account number | Deterministic |
| Valid JSON structure | Deterministic |
| Required phrase or field | Deterministic |
| Policy adherence expressed in flexible wording | Model-graded with a clear rubric |
| Helpfulness or clarity | Model-graded with a clear rubric |
| Nuanced business decision | Human review |
| High-impact or uncertain case | Human review, potentially combined with automated checks |
| Multiple different requirements | Combined grading |

**Lesson 1.4 takeaway:** Choose the simplest grader that can reliably assess the behavior. Flexible judgment needs a clear rubric; important or nuanced cases may need human review.

---

## 7. Lesson 1.5 — Turn results into improvements

<blockquote>
**Lesson outcome:** Inspect eval results, identify likely causes of repeated failures, and rerun the eval to check whether a change fixed the problem.
</blockquote>

Pass rates and scores show what happened, but they do not automatically explain why.

To improve the system, inspect failed cases and investigate the underlying cause.

### Step 1 — Start with failed test cases

For each failure, inspect:

- The input.
- The system's output.
- The expected behavior.
- The grader's reason for its decision.

One failure may be unusual. Several similar failures may reveal a recurring problem.

For example, if multiple refund requests fail in the same way, the issue may come from one missing instruction rather than several unrelated bad responses.

### Step 2 — Look for the underlying cause

Possible causes include:

1. An instruction is missing or unclear.
2. Information is incomplete or out of date.
3. An application step selected the wrong action.
4. A safeguard is missing, such as asking for confirmation before completing an action.
5. A grading rule does not accurately reflect the intended behavior.

The goal is to fix the underlying cause—not to rewrite one individual response.

A single targeted change may resolve multiple related failures.

### Step 3 — Fix the system before changing the grader

When an output fails, it can be tempting to:

- Loosen the grader.
- Lower the passing threshold.
- Change the rubric so the output passes.

That may improve the score without improving the application.

Keep the grading criteria stable unless the criteria themselves are incorrect.

If a rubric does need to change, document the change so the team understands that new results were produced using a different standard.

### Step 4 — Turn failures into future test cases

A useful failure should remain part of the eval.

After fixing the problem:

- Keep the original failing test case.
- Add similar cases when needed.
- Test the behavior again after future changes.

These checks are often called **regression tests**.

A regression test helps confirm that a previously fixed behavior continues working after the application is updated.

### Step 5 — Rerun the eval

After making a change, run the same eval again.

Using the same test cases and graders makes the comparison meaningful.

Ask:

1. Did the change fix the behavior we intended to improve?
2. Did it cause another part of the system to get worse?

### The improvement loop

```text
Run eval
   |
   v
Inspect failed cases
   |
   v
Identify underlying cause
   |
   v
Make a targeted change
   |
   v
Keep/add regression tests
   |
   v
Rerun the same eval
   |
   v
Compare with baseline
   |
   +----> Repeat
```

Over time, add newly discovered failure cases to the dataset so the eval reflects the behaviors the application needs to handle.

**Lesson 1.5 takeaway:** Fix the cause, preserve the test, and rerun the same eval. Do not make a score look better by weakening the grader.

---

## 8. Lesson 1.6 — Put it all together

<blockquote>
**Lesson outcome:** Summarize the decisions that shape an eval and prepare to apply them in the Promptfoo lab.
</blockquote>

The full process begins by identifying the behavior that matters.

Then:

1. Create representative test cases.
2. Choose an appropriate grading method.
3. Run the eval.
4. Inspect the results.
5. Identify failure patterns and likely causes.
6. Make a targeted change.
7. Rerun the same eval.
8. Compare results with the baseline.

### Three ideas to remember

#### 1. Test the behavior that matters

A polished response is not necessarily a correct response.

Effective evals focus on the behavior the application needs to perform, such as:

- Returning an accurate value.
- Following a policy.
- Using the correct format.
- Giving the user an appropriate next step.

#### 2. Choose the right grading approach

- Use deterministic checks when a clear rule can verify success.
- Use model-graded rubrics when quality requires judgment.
- Use human review when context is complex, criteria are evolving, or mistakes have high consequences.

#### 3. Use results to keep improving

An overall score is only the starting point.

Inspect failures, find patterns, identify likely causes, make a targeted change, and rerun the same eval to check for improvement and regression.

---

## 9. Hands-on lab overview

The course includes a hands-on lab using **Promptfoo** and a supplied customer-support dataset.

### Lab task sequence

| Lab section | What the supplied course outline says |
|---|---|
| Introduction | Introduces the hands-on lab. |
| Task 1: Set up your environment | Prepare the environment used for the lab. |
| Task 2: Explore the lab files and dataset | Inspect the supplied files and test data. |
| Task 3: Configure Graders | Configure model-graded rubrics and a deterministic assertion. |
| Task 4: Run the Eval | Execute the configured eval. |
| Task 5: View and interpret results | Inspect pass/fail outcomes and individual cases in the Promptfoo results viewer. |
| Optional tasks | Additional practice. |
| Troubleshooting | Work through problems encountered during the lab. |
| Lab wrap-up | Review what the lab demonstrated. |

### What you will practice

The course says the lab will let you:

- Explore test cases and evaluation structure.
- Configure model-graded rubrics.
- Configure a deterministic assertion.
- Run the eval.
- Review pass/fail results.
- Inspect individual cases in the Promptfoo results viewer.
- See how criteria and thresholds affect which responses pass.

### Important: a perfect score is not the goal

Some test cases are designed not to pass.

The goal is to understand how:

- Test cases.
- Assertions.
- Graders.
- Results.

work together to reveal potential problems.

Do not change criteria just to make every case pass. The purpose is to evaluate the application honestly.

### Lab preparation checklist

Before starting, make sure you have access to:

- The actual course lab instructions.
- The supplied lab files and dataset.
- The required environment and dependencies specified by the lab.
- Any model or provider credentials explicitly required by the lab.
- The Promptfoo configuration and results viewer used in the exercise.

**Source limitation:** The course material supplied for these notes lists the lab tasks but does not include the exact install commands, configuration file, provider setup, grader definitions, dataset contents, or troubleshooting instructions. Follow the actual lab for those specifics rather than copying guessed commands.

---

## 10. The complete eval workflow

Use this summary when building or improving an AI application.

### A. Define expected behavior

- What task is the application performing?
- What should a successful response do?
- What should it never do?
- What should happen when information is missing or ambiguous?

### B. Build the dataset

- Include representative normal cases.
- Include difficult and ambiguous cases.
- Include important categories.
- Record expected answers or behavior.
- Keep real failure cases for future regression testing.

### C. Choose the target

Decide what is being evaluated:

- An individual model.
- A prompt/model combination.
- A complete AI application, potentially including retrieval and application logic.

### D. Choose the grader

- Deterministic for exact, objective checks.
- Model-graded for open-ended qualities with clear criteria.
- Human review for nuanced or high-impact judgment.
- Combined grading when different parts of the behavior need different checks.

### E. Define metrics

Summarize performance using suitable measures, such as:

- Overall pass rate.
- Average score.
- Pass rate by category.
- Individual failure patterns.

### F. Run and inspect

- Run the same cases consistently.
- Inspect outputs and grader reasons.
- Look for recurring failures.
- Do not rely on the overall score alone.

### G. Improve and prevent regression

- Identify the underlying cause.
- Make a targeted change.
- Keep the original failing case.
- Add related regression tests.
- Rerun the same eval.
- Compare against the baseline.
- Check whether another behavior became worse.

---

## 11. Reusable prompt library

These are practical study prompts based on the course's methods. They are learning aids, not claims that the exact wording appears in the course.

### 1. Define expected behavior

```text
Help me define the expected behavior for this AI application.

Application purpose:
[Describe the task]

User input examples:
[Provide representative inputs]

For each example, define:
- What a successful response must do
- What information it must include
- What it must not claim or do
- What it should do when information is missing or ambiguous

Make each criterion specific enough to test.
Separate required behavior from optional qualities.
```

### 2. Review a dataset

```text
Review this proposed evaluation dataset.

Check whether it covers:
- Common user requests
- Important request categories
- Ambiguous or incomplete inputs
- Difficult or unusual cases
- Potentially high-impact failures

For each gap, suggest a test case and explain which expected
behavior it would evaluate.

Do not assume an expected answer that I have not provided.
Mark missing ground truth or policy information for review.
```

### 3. Choose a grading method

```text
Help me choose a grading approach for each evaluation criterion.

For every criterion, recommend whether to use:
- Deterministic grading
- Model-graded evaluation
- Human review
- A combination

Explain why the method fits the behavior and identify where
a simple rule might reject an acceptable response.

Use the simplest approach that can faithfully measure the
behavior being evaluated.
```

### 4. Draft a model-grader rubric

```text
Draft a clear model-grader rubric for this behavior.

Behavior to evaluate:
[Describe the expected behavior]

The rubric must define:
- LOOK FOR: the behavior or quality to assess
- JUDGE BY: specific observable criteria
- PASS WHEN: the minimum standard required

Also identify critical failures and explain how ambiguous
or unsupported cases should be judged.

Avoid vague terms such as "good" or "high quality" unless
you define exactly what they mean.
Return the rubric for review.
```

### 5. Analyze failed eval cases

```text
Help me analyze these failed evaluation cases.

For each failure, compare:
- Input
- Actual output
- Expected behavior
- Grader result and reason

Group similar failures and identify likely underlying causes,
such as unclear instructions, incomplete information, incorrect
application logic, missing safeguards, or an inaccurate grader.

Do not suggest weakening the grader just to increase the score.
Recommend targeted system changes and explain what evidence
would confirm the cause.
```

### 6. Create regression tests

```text
Based on these confirmed failures, propose regression test cases.

For each case, include:
- Input
- Expected behavior
- Failure pattern it is designed to catch
- Suitable grading approach

Preserve the original failing cases.
Include related variations where they test a meaningful behavior.
Do not invent policies or expected answers that have not been confirmed.
```

### 7. Compare baseline and new results

```text
Compare these two eval runs.

Baseline:
[Provide baseline results]

New run:
[Provide new results]

Identify:
- Overall pass-rate change
- Changes by category
- Newly fixed failures
- New or recurring failures
- Any possible regressions
- Whether the comparison used the same test cases and graders

Explain what improved, what got worse, and what remains uncertain.
Do not treat a higher overall score as proof that every important
behavior improved.
```

---

## 12. Quick-reference checklists

### Before running an eval

- [ ] Is the behavior being evaluated clearly defined?
- [ ] Does the dataset contain representative cases?
- [ ] Are expected answers or behaviors documented?
- [ ] Is the system under test clearly identified?
- [ ] Does the grader match the kind of behavior being checked?
- [ ] Are model-grader criteria specific and testable?
- [ ] Are metrics suitable for the task and categories?

### When reviewing failures

- [ ] Did I inspect the input?
- [ ] Did I inspect the actual output?
- [ ] Did I compare it with the expected behavior?
- [ ] Did I inspect the grader's reason?
- [ ] Are multiple failures showing the same pattern?
- [ ] Could the issue be in the grader rather than the system?
- [ ] Have I identified a likely underlying cause?

### Before changing a grader

- [ ] Is the current criterion actually incorrect?
- [ ] Am I changing it to reflect the intended behavior—or merely to improve the score?
- [ ] Have I documented the change in grading standards?
- [ ] Will baseline and new results still be meaningfully comparable?

### Before accepting an improvement

- [ ] Did I rerun the same eval?
- [ ] Did the intended behavior improve?
- [ ] Did another category get worse?
- [ ] Did any new regression appear?
- [ ] Were the same test cases and graders used?
- [ ] Have newly discovered failures been added to the dataset?

---

## 13. Key takeaways

1. **A demo is not enough.** Real users introduce variations and ambiguity that a few examples may not reveal.
2. **An eval is repeatable evidence.** It compares expected behavior with actual outputs.
3. **Every eval has four parts.** Dataset, system under test, grader, and metrics.
4. **Promptfoo organizes the process.** It runs test cases, records outputs, applies assertions, and displays results.
5. **Choose the right grader.** Deterministic checks suit objective rules; model graders suit open-ended criteria; human review suits nuanced or high-impact cases.
6. **A rubric must be testable.** Define what to look for, how to judge it, and what qualifies as a pass.
7. **Inspect failures, not just scores.** Category-level results and individual cases reveal weaknesses hidden by overall metrics.
8. **Fix the underlying cause.** Do not weaken a correct grader just to improve the score.
9. **Keep regression tests.** A fixed failure should remain in the eval so future changes do not reintroduce it.
10. **Rerun and compare.** Use the same test cases and graders to check improvement and detect regressions.

> **The main lesson:** Build a repeatable feedback loop: define the behavior, test it, grade it, inspect failures, make a targeted change, and rerun the eval.

---

## 14. Course completion and badge

The course states that the learning path contains two parts:

1. The core learning module.
2. The hands-on lab.

To earn the course completion badge, complete both parts and pass the assessment with a score of at least **80%**.

---

## 15. Credits and source

**Course source:** OpenAI Academy — *Evaluate AI Applications*. The study material was supplied by the repository maintainer.

**AI-assisted organization:** ChatGPT (OpenAI) assisted with organizing, simplifying, and formatting these study notes.

**Repository ownership and review:** The repository maintainer remains responsible for checking the notes against the course, approving changes, and maintaining the project.

This acknowledgment credits the use of an AI assistant; it does not imply that OpenAI is a GitHub account contributor, repository owner, sponsor, or official endorser of this project.

**Scope notes:**

- These notes preserve the supplied course's Module 1 concepts and the listed sequence of Module 2 lab tasks.
- Exact Promptfoo setup commands, provider configuration, lab files, dataset contents, grader configuration, and troubleshooting steps were not included in the supplied course text and are therefore not invented here.
- The reusable prompts are study aids based on the course's methods, not claims of verbatim course text.
- Use the actual course lab instructions for hands-on setup and configuration.

---

*End of notes — test consistently, learn from failures, and make improvements you can prove. 🚀*
