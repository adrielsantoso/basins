# Basins

The owner's first solo research project: when does discretizing pay off? Its study notes, starting with quantum sensing, are kept as fact sheets read in small chunks, the same way as the Becoming repo. Read [GLOSSARY.md](GLOSSARY.md) first and use its words.

## Who does what

- **The owner reads, rethinks and writes their own notes.** Never write the owner's notes or answers for them.
- **Claude supplies:** chunk plans, cited fact sheets, Detours when asked, and fact-checks of the owner's notes.
- **Research code is the owner's.** The owner writes it by hand. Claude explains a step or a concept when asked, with limited hints, and reviews.
- **No drills.** No flashcards, quizzes or recall exercises unless the owner asks. The questions at the top of a fact sheet are to think with.
- Ask before changing a chunk the owner has already ticked, or the Branches in `MAP.md`.

## Rules that must not break

1. **Every fact cites a Source that was actually opened,** and says where in it the fact is (section, figure, equation or paragraph).
2. **Mark every fact.** **E** for Established, **C** for Contested, and say so when a figure is a company's own claim or is derived.
3. **A chunk is one sitting: 20 to 30 minutes.** That is at most about 1,500 words of plain prose, or about 6 display equations, whichever comes first. Split anything longer into a, b, c. Hard text gets smaller chunks, never longer ones.
4. **Every chunk says what to look for,** so each sitting has a clear end.
5. **When a chunk runs long, split it.** If the owner says a chunk took too long or stalled them, split it at its subheadings or paragraphs and say where the new boundaries are.
6. **Keep a "Not yet verified" list.** Anything carried over without being re-opened, or any size that was guessed, goes there.
7. **No em dashes.** Short sentences, plain words.

## Fact sheets

`study/<branch>/facts.md`, one per Branch in `MAP.md`. Each has, in order: The questions, Chunks (Core path, then Deep track, then Optional), Facts grouped by chunk, Worked numbers if any, Detours, Connections, Not yet verified, and Sources.

A Detour is added only when the owner names a term they met and did not know: what it is in two or three sentences, why the reading needs it, and one short trusted source that was opened.

## Commits

Conventional Commits: `type(scope): summary`, lower case, no full stop. Types: `docs` for fact sheets and notes, `chore` for setup. Scope is the Branch id, for example `docs(opms): split chunk 4`.

## Secrets

`.env` is ignored and is not part of these notes. Never print it or commit it.
