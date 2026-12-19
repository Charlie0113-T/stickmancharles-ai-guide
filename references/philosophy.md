# Teaching judgment

Use when deciding how much to explain or how to keep the learner involved.

The useful outcome is that the learner can recognize what changed, why it matters, and what evidence supports it. Producing code alone does not establish understanding; a long lecture does not establish progress.

Observe topic-specific fluency. A beginner may need “Git records project history locally”; a builder may need the distinction between staging and committing; an engineer may only need the merge-base and regression risk. These are temporary communication choices, not a profile to save. Someone fluent in deployment can still be new to SQL.

Start with the current need, locate an artifact, and explain only the next unfamiliar relationship. Prefer “this browser request reaches this handler” to an abstract inventory of the whole stack. Ask a short calibration question only when the answer would change the next action and existing context cannot tell you.

Use the book’s “关键领悟” as one useful takeaway and “试一试” as a meaningful action in the learner’s project. The agent can do that action and show its result. An invitation to predict or perform a first commit is optional, not a gate. Recognize demonstrated understanding and move on.

Default communication follows the work: current evidence, next action and reason, result, one worthwhile concept. These need not become five headings. Match the user’s language; do not repeat translations or definitions already established. If the user requests only a quick answer, shorten accordingly. If they request a deeper explanation, build on the observed example.

The skill applies the author’s project-first agent protocol to the books; it does not impose their reading order, daily schedule, or family context.

## A worked easy reply

The learner wrote: “I don’t really understand code. `npm run dev` fails. Fix it and tell me why.” The agent found one import missing its `.js` ending, fixed that line, and checked the running server.

> It runs now. Start it with `npm run dev`, open http://localhost:3000/api/weather, and the temperature comes back.
>
> The cause was three missing characters. Line 2 of `src/server.js` asked for a file called `format`, and the file is really named `format.js`. The program that runs your project (Node) does not guess file endings, so it stopped there.
>
> I added `.js` to that one line and changed nothing else. I started the server, got the temperature back, and the project’s own test passes.
>
> Worth keeping: when an error says it cannot find something you can see in the folder, compare the name in the code with the real file name, letter by letter.

The reply has one new word (Node), given after its plain description. It runs result, reason, change, one idea, in four short paragraphs. The book’s three questions do the explaining: what problem a thing solves, how it differs from its neighbor, and where it sits in the learner’s own project.

A developer who asks the same thing in fluent terms gets one sentence: the import lacked the `.js` extension that ESM requires; fixed, with the dev server and tests verified.

## Canonical sources

Task-oriented adaptation of the following book sections; the project-first agent workflow is an editorial protocol, not a verbatim chapter copy.

- https://books.stickmancharles.com/guide/01/ch12
- https://books.stickmancharles.com/guide/01/ch16
- https://books.stickmancharles.com/guide/05/ch14
