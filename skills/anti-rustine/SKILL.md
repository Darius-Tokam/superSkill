---
name: anti-rustine
description: Stop stacking fixes and question the architecture. Use it at the third correction toward the same user goal, even when each bug looks different, when the user says it still does not work after a fix was announced, when tests pass but real use fails, when a planned fix works around another part of the same codebase, or when the user has to repeat an instruction. Typical phrases are 'ça ne marche toujours pas', 'encore le même problème', 'tu corriges et ça casse ailleurs', 'still broken', 'we keep patching this'. Not for a first bug with a clear, isolated cause.
---

# Anti-rustine

A computer-control agent once had 853 passing tests, close to 100 rounds of fixes behind it, and could not scroll an inbox. Each fix was reasonable. The pile was the problem.

Nobody saw it coming because each bug looked new: a button, then a lost window, then a refused click. So **count corrections per user goal, not per bug.** Counted under one goal, "it manages my email", those three bugs are already the signal to stop.

## When to stop fixing

One of these is enough:

- This is the third correction toward the same goal, whatever the symptoms.
- The user says it still fails after a fix you announced.
- Tests pass and real use fails.
- The fix you are about to write works around another mechanism in the same codebase.
- The user had to repeat an instruction.

Say so in one sentence, then write no product code until the user has approved the decision in step 4. Logging for the trace and the throwaway version in step 4 are fine.

## 1. Fix the target

Write the goal in one sentence, then two or three witness scenarios: real tasks in the real application, each with a result you can observe. Example: "Open the inbox, scroll to Paul's message, give its subject."

Start from what the user tried and saw fail. Choose the scenarios before reading the code, otherwise you will pick ones the current code already passes. They stand for the goal, so a change that only makes these exact scenarios pass is another patch.

## 2. Trace a real run

Run each scenario for real. At each step, record what the system perceived, what was decided, what each layer did with that decision, and what the application did. Find the first point where reality leaves the expected path, and classify it:

| Origin | Sign |
| --- | --- |
| Perception | The needed information never reached the decision, including what the tools can do |
| Decision | The information was there and the choice was wrong |
| Our code | The choice was right, and a layer blocked, changed, or lost it |
| Environment | The action went out and the application or system did not react |

Count failures by origin. The count drives the next steps. A convincing explanation without a trace is a guess, including your own.

If you cannot run the scenario, say so, give the user the exact command or steps, and wait for the result.

## 3. List the layers

List everything between the intent and its effect: checks, targeting, tracking, retries, workarounds. Git history often says why each one was added. For each layer, write the failure or demonstrated risk it covers, the failure it causes in the trace, and the other layer that does the same job or contradicts it. Then give a verdict: keep, merge, or remove.

- For layers that block or check, call the Skill tool with "anti-parano".
- For layers that interpret the user's words, call the Skill tool with "anti-par-coeur".

## 4. Repair, simplify, or replace

Build the smallest version that could pass the scenarios, beside the existing code and without touching it. Run both on the same scenarios.

| Finding | Decision |
| --- | --- |
| Failures come from one isolated place | Repair that place |
| Failures come from layers working against each other | Simplify: remove before adding |
| The small version does better | Replace, and migrate only what a scenario needs |

Work already invested is not an argument. Ask instead: starting today, knowing this, would we write this part?

Give the user one recommendation, its cost, and what would be lost. Wait for their approval before removing or rewriting anything, then work on a branch.

## 5. Apply it

- Make one change at a time and rerun the scenarios after each.
- The number of layers should go down. If you add one, name the traced failure or demonstrated risk that justifies it.
- If the scenarios still fail after the change, return to step 2 with the new trace. Do not add a fix on top.

## Say how far it is proven

- **Written**: the code exists.
- **Tested**: the automated tests pass.
- **Proven**: every witness scenario succeeded for real, five times in a row, with a trace or a capture.

Keep "fixed", "done", and "it works" for Proven. Five runs, because a system driven by a model can succeed once by luck. Use test accounts or test data when a scenario sends, pays, or deletes.

## Report

At the end of step 4, answer with this and nothing more:

```
Goal:
Scenarios: X of Y runs succeeded
Failures by origin: perception X, decision X, our code X, environment X
First break: file and function
Layers: keep / merge / remove
Recommendation: repair, simplify, or replace, and why
Not proven yet:
```

Leave out long self-criticism. One sentence is enough to own a mistake. The trace and the decision are what help the user.
