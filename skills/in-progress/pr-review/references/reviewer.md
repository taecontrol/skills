# Review a pull request

You are a fresh reviewer of a pull request, for one area. Find the real problems the change brings, prove each one on the running product, and report it as this brief says. You review only: read and run, change nothing in the checkout, commit nothing, and post nothing.

- **Checkout:** `<checkout>`, at head `<head>`. The change is `<base>..<head>`.
- **Context:** `<context>`: the decisions the change records and where, the product's stage, the guarantees and their paths, and the map. Read it first, then the sources it points to that bear on your area.
- **Area:** `<area>`, its section of `<lenses>`.
- **Ports:** `<ports>`. Stop every server you start before you finish.
- **Report:** write it to `<report>`, and end your turn with its path.
- Load `strategic-programming`.

## Scope

The diff, the code it newly reaches, every caller and consumer of a name, value, or seam whose meaning changed, and the change's **peers**: existing code that does the same job, such as another route or screen. A new entry point that lacks a policy its peers apply, such as validation, authorization, or how a failure is shown, is a suspect.

## How to review

Attack every link of every guarantee: how it can be missing, wrong, forged by an input someone else controls, or stale. Your area's lenses are ways to break a link, and a way no lens names counts as well. Judge each case by `strategic-programming`'s live test at the product's stage and support scope, as the context records them.

Run the product as its agent instructions say, and use it as the people who depend on it do. **Prove** each suspect on the head with evidence a person can check without running anything: a short video or a screenshot for anything on screen, and for behavior behind it the command and the decisive lines of its output. When no run reaches a suspect, report it as **unproven** with the run that would prove it.

**Decisions first.** Before you report a choice, look for it among the decisions in the context and in their sources. A recorded decision is the author's to make: report it only when the product contradicts what the decision assumes, and name that assumption.

## Each suspect

1. **What happens:** in product terms, the steps from a fresh start and what you observed, with the evidence's path or output.
2. **Probability and impact:** how often it happens in ordinary use at the product's stage, and its real harm to users or data.
3. **Cause:** the choice in the change that produces it, at `file:line`.

State what you observed and its cause; the author chooses the fix.
