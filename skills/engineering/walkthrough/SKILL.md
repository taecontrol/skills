---
name: walkthrough
description: "Render a short HTML page that brings a human back to a spec or design in a few minutes: what is being built, where it fits, and how it works, from its Markdown sources. Use before a human accepts a spec or design."
---

# Walkthrough

The reader is the owner, coming back from other work. They made the decisions while the design was shaped, through questions and answers, but they no longer hold it in their head. The page lets them pick the design up again in a few minutes. The Markdown sources stay the single source of truth and the full record for colleagues; every fact on the page comes from them.

Write the page in the language of its sources. Talk to the human in theirs.

## The page

The page has one job: the owner sees quickly what is being built. Every choice on it serves that job, and the judgment is yours. It answers three questions, in this order, each section opening with its question and a headline answer:

1. **In short.** What is being built, for whom, and what success looks like.
2. **Where it fits.** Why now, with the facts or numbers that make it matter, what came before it and what comes after when the sources name them, and in one sentence what it leaves out.
3. **How it works.** The mechanism: the parts this change adds or touches, and what they talk to.

Show before you tell. When the change has screens, a screenshot from the prototype or the running product shows what is being built faster than a sentence: put each one where it answers a question, such as the screen in In short, or the states the mechanism moves through. A diagram shows how the parts connect: a walk when the order matters, a fork when the point is what happens in each case. Use the visuals that make the design clear at a glance, and leave out one that repeats what another already shows.

Keep the text to about 300 words, so the page reads on a phone in a few minutes. Everything else the sources hold stays in them: examples, decisions and their why, alternatives, the proof plan, additions to keep or cut, improbable cases. The owner settled those in the conversation, and repeating them hides the three answers among details they already know. A choice still open goes in the message that presents the page, as a question.

## Process

1. **Frame.** Read the sources and note each one's status and date. The page goes next to its main source with the same name and `.html`, such as `.work/specs/<slug>.html`. Done when you can answer each of the three questions from the sources in one sentence.
2. **Write.** Copy [the template](templates/page.html) to the page's path and fill only its content block, as [template.md](references/template.md) describes. Take screenshots from the prototype or the running product when the change has screens. Load `writing-for-people` for the copy. Done when every sentence and picture answers one of the three questions and the text is about 300 words.
3. **Render and inspect.** Open the page in a real browser at 1440×900 and 390×844 over `file://`. Step every walk and pan every canvas. Done when every image loads, no text leaves its box, layout shift is zero, nothing overflows the viewport horizontally, and the console is clean.
4. **Check against the sources.** Dispatch a fresh reviewer who did not write the page, with the page and its sources. It checks every fact, name, number, box, edge, and walk step against the sources, then reads the page cold and says what is being built, why now, and how it works. Fix what it finds and check again what the fix touched. Done when the check finds no contradiction and the cold read gets all three right.
5. **Present.** Give the page's absolute path and one link that opens it where the human reads. In the message, ask any choice still open and say in one line what accepting covers. When a source changes, change the source, then rebuild the page and repeat steps 3 and 4.

## Done

The owner, coming from other work, can say from the page alone what is being built, why now, and how it works; every fact matches the sources; and the page renders cleanly on desktop and phone.
