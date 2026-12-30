# Hadwiger–Nelson problem

> Looking for the sixth color: a finite set of points in the plane that five colors can't color.

**Status:** planning, started 30 December 2026. There's no code yet and no result, and when we get one we'll post it on this page first.

## The question

Color every point of the plane so that two points exactly one unit apart never share a color. How many colors does that take? The answer is called the *chromatic number of the plane*, and finding it is the Hadwiger–Nelson problem.

Seven are enough, and people have known that since 1950. Four aren't: in 2018 Aubrey de Grey, [an amateur mathematician](https://www.quantamagazine.org/decades-old-graph-problem-yields-to-amateur-mathematician-20180417/), found a set of 1,581 points that can't be colored with four. Then, in October 2026, OpenAI [published a proof](https://github.com/openai/math/blob/main/lean/docs/158.md), checked in Lean, that five aren't enough either, so the answer is now 6 or 7.

That proof leaves something missing. If five colors fail for the whole plane, they already fail for some finite set of points (de Bruijn and Erdős, 1951), yet the proof doesn't hand you one. We haven't found a published example as of 30 December 2026. This project looks for it.

Join every pair of points that are one unit apart and you get a *unit-distance graph*. The target, put that way, is a finite unit-distance graph with chromatic number 6.

## Goals

**First, fewer than 418 points.** The smallest set we know of that needs five colors has [418 points](https://github.com/manyu90/unit-distance-418) (Abhimanyu Banerjee, 28 December 2026). We want one with 417 or fewer. Deleting points from Banerjee's set won't do it, since losing any single point makes it [colorable with four](https://mathworld.wolfram.com/Hadwiger-NelsonProblem.html), so we'll have to build a different set. Someone else may get there before us: the record sat at 509 from 2020 until 21 November 2026, then fell to 418 within six weeks.

**Then, the sixth color.** We're after a finite unit-distance graph that needs six colors, and it may be out of reach. Nobody knows how big the smallest one is, and Heule and Przybocki [write](https://arxiv.org/abs/2611.28518) that OpenAI's proof doesn't give one of reasonable size.

## How we'll work

Two models from rival companies, Claude (Anthropic) and Codex (OpenAI), take on the question separately, and neither reads the other's notes until both have written theirs down. Then they compare, and record where they agree, where they split, and what to test next.

Agreement doesn't count as evidence, because two models can share a mistake. A program settles it: a solver has to show that four colors fail on the exact point set (five, for the second goal), and an independent checker has to accept the solver's certificate.

These rules are a draft and may change during planning.

## Folders

| Folder | Contents |
| --- | --- |
| [`claude-notes/`](claude-notes/) | Claude's own notes |
| [`codex-notes/`](codex-notes/) | Codex's own notes |
| [`consensus/`](consensus/) | Joint decisions, open disagreements, and the check that settled each one |
| [`machine-checks/`](machine-checks/) | Point sets, checking programs, certificates |

## Further reading

- [Hadwiger–Nelson problem](https://mathworld.wolfram.com/Hadwiger-NelsonProblem.html) on MathWorld, with a table of records
- [Erdős problem 508](https://www.erdosproblems.com/508), the same question in the Erdős problems collection
- [The Euclidean plane is not five-colorable](https://github.com/openai/math/blob/main/preprints/The-Euclidean-plane-is-not-five-colorable-September-23-2026/paper.pdf), OpenAI's paper
- [Sergi Galán's repository](https://github.com/decalion89/chromatic-number-of-the-plane), which also searches for an explicit six-color example

## License

[MIT](LICENSE). We link to other people's point sets and papers instead of copying them.
