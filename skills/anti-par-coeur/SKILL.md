---
name: anti-par-coeur
description: Build for the goal behind the user's example instead of hardcoding the example. Use it before writing code whenever the user illustrates a request with a sample phrase, input, or case ('when I say "click here", it should click'), when building an agent, assistant, chatbot, or voice command, and when about to match user text with a regex, keyword list, or phrase table. Also use it when the user says it only works for their example, 'ça marche juste pour mon exemple', 'c'est trop rigide', 'c'est codé en dur', 'il ne comprend pas si je le dis autrement'. Not for parsing fixed formats such as dates, IDs, or file paths.
---

# Anti-par-coeur

An example is one point of a goal. Code written for the example works on that point and breaks right beside it. The user then reports the next case, you add a branch for it, and the list never ends. Find the goal first, then build for the goal.

The classic failure:

```
User:   When I say "click here", I want the agent to click.
Wrong:  if (/click here/i.test(message)) click()
Right:  send the message to the model with a click(target) tool, and let it choose
```

The model already understood "press that button", "go ahead, confirm", and "the blue one at the bottom". The regex throws that understanding away. It also clicks on "whatever you do, don't click here".

## Before writing code

1. **State the goal in one sentence, without the example's words.** For the case above: "The agent performs the action the user wants, however they ask for it." If you need the example's words to say it, you have not found the goal yet.
2. **Write the variations.** Five requests that differ in wording, target, and context and must work. Two that resemble the example and must not trigger.
3. **Show the goal and the variations in a few lines, then continue.** The user can correct a wrong goal in seconds here, and only after a rewrite later. Stop and ask only when two readings of the goal lead to different builds.
4. **Check the design against the variations.** Each one should pass without its own branch. If one needs special code, the design is still built on the example.

## Who decides

| Question | Owner |
| --- | --- |
| What the user means, which target, what to do next | The model |
| Performing the action, reading the state, reporting the result | The code |
| Parsing a fixed format: date, email address, ID, path | The code, regex welcome |
| Whether an action needs a confirmation | The code, in one place |

**When the product has a model in it**, no deterministic code interprets the intent of a natural-language message in the model's place. Code may carry the message, store it, check its size and attachments, and prevent duplicates. Give the model the state it needs and let it choose among its tools. To test the rule, reword the same request: if the code takes a different path before the model has read it, the code is interpreting. Two exceptions hold: commands with an explicit syntax (`/new`, a menu entry), and a stop control, which has to work even when the model does not.

**When the product has no model**, the same trap shows up as a hardcoded sample: the file name from the screenshot, the column order of the one CSV you were shown, a price copied from the conversation. Read these from the input. If the goal requires understanding free text, tell the user it needs a model instead of imitating one with keywords.

**General does not mean configurable.** Cover the variations of what the user asked for. Do not add options, plugin systems, or features for requests nobody made.

## Tell the model what its tools can do

To the model, a capability nobody described does not exist. An agent can understand a request perfectly and still fail because a description left something out.

Each tool says what it does, what it works on, its limits, what it returns on failure, and when to prefer it over a neighboring tool.

- **Describe what the tool really does.** A description that promises too much sends the agent into actions that cannot succeed.
- **Do not list trigger phrases.** "Use this when the user says 'click here'" is the same hardcoding, moved into the description.

To check, ask the model what it can do from the descriptions alone, then compare with what the tools really do. Fix every gap.

## When a new case fails

The user says "it doesn't work when I say X". Do not add X. Find out why the design missed it:

- The model never received the information it needed.
- A tool's description did not tell the model it could do this.
- Some code decided before the model did.

Fix that cause, then rerun every variation with X added to the list. Naming X in the system prompt is the same patch in another place.

## Before saying it works

- Search the diff for the example's words, names, and values. Each hit outside tests and docs needs a reason.
- Run the variations for real, with the model in the loop, including the two that must not trigger.
- Add phrasings you did not design for. Ask the user for a few, or write them after the code is finished. A variation you coded against proves little.
- Report the goal, the score (`6 of 7`), the ones that failed, and anything you could not run.
