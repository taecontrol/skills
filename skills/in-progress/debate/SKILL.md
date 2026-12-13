---
name: debate
description: "Debate a disputed proposal (a spec, design, plan, change, or pull request) between its author and a fresh critic on another model, each argument with proof, until they agree or the point goes to the human, and record each point's result. Use when a critic, second opinion, review, or reviewer comment contradicts the author's position; when findings or comments must be sorted into real and hypothetical before acting on or answering them; or when asked to debate or defend a design."
---

# Debate

Someone objects to a proposal. The debate settles each **point** of dispute between its **author** and a **critic**, with proof, so the human decides only what the two cannot settle, and every point ends with a recorded result.

- **Author:** whoever holds the proposal's context and its decisions, usually this conversation. When its context runs short, a fresh agent with the proposal and the record of its decisions takes the role.
- **Critic:** a fresh agent on a model other than the author's. It runs on the model and effort the human names in the conversation; when they have not named one, choose a model other than the author's, say which, and start.
- **Human:** decides what facts cannot settle, such as scope, cost against benefit, how much risk to accept, and anything that reverses a decision they or another person with authority made.

**Proof** is what a reader can repeat: `run` (a command, test, spike, or session in the running product, with its output), `read` (`file:line` or a source), or `inferred` (reasoning from what was run or read). The author's own claims need proof as much as the critic's.

## 1. Points

When the objections already exist, such as review findings, a second opinion, or comments from people, number each one as a point with its claim and its source. Otherwise start the critic blind: give it the proposal, the code or evidence it rests on, and its constraints with their sources, without the author's reasoning or preference, and ask for every point where the proposal is wrong, unproven, or carries more than its outcome needs, each with proof.

Done when every point is numbered with its claim and its source.

## 2. Positions

The author answers every point with one position and its proof: **concede** (the point holds), **narrow** (it holds for less than it claims, and says how much), or **defend** (it does not hold, and shows why). Class each point's case as live or improbable by `strategic-programming`'s definition; an improbable case gets its line, as that skill says, and ends as an accepted cost.

Done when every point has a position with proof.

## 3. Replies

Give the critic the positions. When step 1 took existing objections, start the critic here, with the proposal, the points, and the positions. It answers each position: **agree**, **counter** with new proof, or **hold** its point without new proof. A point is **settled** when the critic agrees and the proof can bear the claim: when the point turns on behavior someone could run, the proof is `run`, so run it before the point settles, with `spike` when it needs its own setup. A new point raised in a reply gets the next number and goes through step 2.

Repeat steps 2 and 3 for the open points. A point is **stuck** when the critic holds it, or when it is still open after its third reply.

Done when every point is settled or stuck.

## 4. The human

Put the stuck points to the human, with every settled point that needs their decision (a change of scope, a cost they must accept, or the reversal of a decision someone made) and every recommendation they already received that the debate changed. Ask only once every position and reply in step 3 is in. Write each question with `writing-for-people`, so the human can decide without opening the proposal: the point in plain words, each side's position, what each option costs, measured or read rather than estimated, and your recommendation.

Done when every question has the human's answer or is recorded as open.

## 5. Record

Every point ends in one result, and the result goes where the proposal's decisions live, such as `shape`'s agreement, an issue, an ADR, the pull request's description, or a review thread, so the next agent or reviewer finds it:

- **Changed:** the proposal changes, and so does every record that states the old decision. When the change alters what the human accepted in `shape`'s agreement, they accept it again. A change in behavior gets a test that goes red without it.
- **Defended:** the proposal stays. The proof goes in the reply to whoever raised the point, such as a review thread; a point the critic raised goes with its proof into the proposal's decisions.
- **Accepted cost:** a case the proposal leaves as it is, with what happens when it occurs, in the agreement's Not doing, the ADR the decision belongs to, or the pull request's description.
- **Follow-up:** work for later, in an issue written with `issue`.
- **Open:** a question the human left unanswered, where its answer will be needed.

Done when every point has its result in that place.

## Done

Every point is numbered and has a position with proof; every reply is in; each stuck point and each decision for the human has their answer or is recorded as open; and every point's result is where the proposal's decisions live.
