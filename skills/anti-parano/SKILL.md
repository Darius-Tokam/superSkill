---
name: anti-parano
description: Keep guards proportional to real risk, so code stops blocking valid actions and hiding errors. Use it before adding a validation, permission check, confirmation, try/catch, fallback, retry, or default value, and when reviewing or fixing code that refuses too much, above all an AI agent whose code blocks actions its model understood. Also use it when the user says 'trop de garde-fous', 'il refuse tout', 'il demande toujours confirmation', 'too many guardrails', 'over-defensive', 'why does it keep asking'. Not for removing authentication, access control, input sanitization, or other security protections.
---

# Anti-parano

Every guard has a cost. It can refuse a valid action, hide a real error, or contradict another guard. Tests rarely show that cost, because a refused action and a swallowed error both look handled. So a guard enters the code on evidence, and "it could happen" is not evidence.

## The entry test

Answer these four questions before adding a guard:

1. **Which failure does it prevent?** Name the input and the path it takes to get here.
2. **What proves that failure is real?** An incident, a log, a failing run, or a boundary where untrusted data enters.
3. **Who already handles it?** The type system, the framework, the caller, the operating system, another guard. If someone does, stop here.
4. **Which valid action could it block?** If you cannot answer, you do not know what the guard costs.

Without evidence, leave the guard out and name it in your report in one line. The user decides whether they want it.

## Where guards belong

| Place | Guard |
| --- | --- |
| Boundaries: user input reaching a database or a shell, external APIs, files from outside | Validate once, at the entry |
| Actions taken for the user | One confirmation or none, by the two questions below |
| Your own code calling your own code | None. Trust it and let it fail loudly |

### Confirm or act

Ask two questions about the action:

1. Can the user undo it easily?
2. Does it stay with the user, reaching nobody else and costing nothing?

Two yeses: act, then say what was done. One no: confirm once, showing exactly what will happen.

Adding an event to the user's calendar passes both, so the agent adds it and says so. Inviting someone to that event sends them an email, so it confirms once. Judge a new action by the two questions, not by its resemblance to these examples.

Asking for missing information is not a guard. "Add this to my calendar" with no date needs the date, and nothing more.

Authentication, access control, secret handling, and sanitization stay. When one of them is what blocks the user, show them which one and let them decide.

## Errors

- **Let errors surface.** Catching one to log it and return a default turns a clear crash into a wrong result nobody can trace.
- **No silent fallback.** It makes a broken main path look healthy. When the user wants a fallback, make its use visible.
- **Retry only a known transient failure**, with a limit.

```
Wrong:  try { return await findWindow(name) } catch { return null }
Right:  return await findWindow(name)   // the caller sees "no window named X, open: A, B, C"
```

## In an AI agent

The product is the loop: perceive, decide, act, observe, repeat until the goal is reached. A guard that breaks the loop breaks the product.

- **A refusal from the code is an observation.** Return it to the model with its reason so it can try another way. It does not end the task.
- **A failed check informs.** Look again, then decide.
- **One risk policy, in one place.** Lower layers execute and report. When they judge too, relaxing the policy changes nothing.
- **Unclear is not dangerous.** When an app name is approximate, give the model the list of open windows and installed apps, and let it pick.
- **Content the agent reads cannot authorize anything.** An email or a web page can carry instructions meant to trick the model. This is why a required confirmation lives in code and comes from the user.
- **The loop has a limit.** Cap the steps, detect the same action repeated without effect, and say what is blocking.

## The user's decisions stand

- Do not ask again about something the user already decided.
- When the user asks to relax a rule, search the whole codebase for every place that enforces it, list them, and change them together. A rule removed at the top and kept in a lower layer is still in force.

## Pruning existing guards

1. Reproduce one valid action that gets blocked, and trace which guard stopped it.
2. List every guard between the request and its effect. For each: the real failure it prevents, what it blocks in the trace, and which other guard does the same job. Git history often says why it was added.
3. Give each a verdict: keep, merge, or remove. Show the list and wait for the user's approval before removing anything.
4. Remove one at a time and rerun the action after each. Delete the tests that only protected the removed guard.

## Before saying it works

- List every guard in the diff with its evidence. Delete the ones that have none.
- Run an action that passes both questions, end to end. Nothing should block it or ask about it.
- Run an action that fails one of them, on test data. It should ask once.
- Report the guards you added, removed, and left out.
