# Lenses

Each lens is a set of questions to ask of the whole change, its callers, and its peers; most are ways to break a link of a guarantee's path. The lenses fall into two areas, one reviewer each.

## Use

- **Sessions.** Each example the change was checked with likely ran once, from a fresh start, and nobody uses a product that way. Drive the running product through the sessions people have: arrive at each flow from where they come from, carry on to what they do next, and keep the state every step leaves behind, in this change and in what it shares with the rest of the product. Make a read fail while the screen still shows what an earlier step left, such as cached data, a filter, or an open form. For a change with no screen, use it as its callers do: the sequence of calls a client makes, with retries and the state each call leaves.
- **Client state.** Data the server gives only once, such as a token, a secret, or a one-time link: what loses it? Check a remount, navigation, a failed refetch that replaces loaded data, a failed promise such as a clipboard write, and a lost response. Give each query a loading, error, and empty state.
- **What people see against what runs.** An approver, a user, or an audit log must see what actually runs, with nothing lost to truncation, previews, or summaries. Refusals and errors must show and be recorded as refusals, with their reason, on every path.

## Behind the screen

- **Ordering around side effects.** For each pair of side effects, such as write and commit, delete and audit, send and record: what state is left when the second throws, the process dies between them, or the response is lost after the commit?
- **Every way a resource ends.** List how each resource the change creates can end: success, error, timeout, abandoned midway, shutdown. Which of those paths release it? Resources include connections, locks, tokens, sessions, timers, and background tasks.
- **Shared fate.** What does one hung dependency, one dropped connection, or one hostile input do to the whole process and to other users? Every network call needs a timeout, and work sized by input, such as parsing and unbounded reads, needs a bound.
- **Concurrency.** Races between people's actions, such as cancel against complete and a double click; retries, duplicates, and idempotency; and two transactions on the same rows. Settle an interleaving by running it.
- **Check, then act.** For each check an action relies on, such as who is signed in, a row's state, or a balance, what another tab, request, or worker can change between the check and the act.
- **Trust boundaries.** Who controls each input: a header, a query parameter, a token claim, a body, a file, a value someone else stored? The code enforces its invariant for every input, tenant identity comes from the authenticated token, and secrets stay out of logs, responses, and previews.
- **Consumers.** For every new or changed name, error code, field, route, or event, who reads it, in this repository and across the stack: a code nothing handles, a field the client ignores, a caller that breaks.

## On a re-review

- **Fix code.** Every fix from the previous round needs evidence that it works: its scenario reproduced before the fix and gone after, on the product or in a test.
