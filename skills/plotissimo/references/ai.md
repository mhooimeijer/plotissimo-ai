<!-- From https://www.plotissimo.com/docs/ai.html (AI-assisted development with Plotissimo) -->

# AI-assisted development with Plotissimo

AI assistants write good chart code when they know Plotissimo's options. Without that knowledge, they borrow option
names from other chart libraries. Plotissimo comes with documentation written for assistants, so they look the options
up instead of guessing. When an assistant still uses a name Plotissimo does not know, the chart is drawn without it
and a warning names the option it probably meant, in the browser console and in Node:
`Plotissimo: unknown option "colours" is ignored. Did you mean "colors"?` The assistant reads the warning and fixes
its code. Give your assistant one of these files:

- **`AGENTS.md`**: short rules for writing Plotissimo code. They cover loading the library, options, data, updating a
  chart and the licence key. In the package, the file is `node_modules/plotissimo/dist/ai/AGENTS.md`. On the site, it
  is at [plotissimo.com/ai/AGENTS.md](https://www.plotissimo.com/ai/AGENTS.md).
- **The skill `plotissimo`**: the same rules as a skill, for assistants that support Agent Skills. In the package, it
  is in `node_modules/plotissimo/dist/ai/skills/plotissimo/`.
- **`llms-full.txt`**: the rules, the user guide, the FAQ and the design principles in one plain-text file. In the
  package, the file is `node_modules/plotissimo/dist/llms-full.txt`. On the site, it is at
  [plotissimo.com/llms-full.txt](https://www.plotissimo.com/llms-full.txt).
- **`llms.txt`**: a short index with a link to every section and example. In the package, the file is
  `node_modules/plotissimo/dist/llms.txt`. On the site, it is at [plotissimo.com/llms.txt](https://www.plotissimo.com/llms.txt).
- **`plotissimo.d.ts`**: the type definitions, with a description of every option. In the package, the file is
  `node_modules/plotissimo/dist/plotissimo.d.ts`.

The rules tell the assistant to look options up in `llms-full.txt` and the type definitions instead of guessing them.
Each version of the package contains the rules for that version, so after `npm update plotissimo` they describe the
version you have installed.

## Claude Code

You can give Claude Code the rules in one of two ways. The first is to add this line to the `CLAUDE.md` in your
project's root folder, so the rules are included in every session:

```md
@node_modules/plotissimo/dist/ai/AGENTS.md
```

The second is to install the skill. Claude Code then loads it whenever a task is about charts:

```sh
mkdir -p .claude/skills
cp -r node_modules/plotissimo/dist/ai/skills/plotissimo .claude/skills/
```

The skill is a copy, so copy it again after you update Plotissimo. The line in `CLAUDE.md` always reads the version
you have installed.

To see the line at work, read [an example on plotissimo.com](https://www.plotissimo.com/docs/ai.html#an-example-a-chart-from-one-request). It
shows what we asked Claude in a new project with this line, the code it wrote and the chart that code draws.

## Cursor, Codex, GitHub Copilot and others

Many assistants read an `AGENTS.md` file in the project's root folder. If your project does not have one yet, copy
the rules there:

```sh
cp node_modules/plotissimo/dist/ai/AGENTS.md AGENTS.md
```

If your project already has an `AGENTS.md`, add the contents of `node_modules/plotissimo/dist/ai/AGENTS.md` to it. For
GitHub Copilot in the editor, put them in `.github/copilot-instructions.md`.

Editors also read the type definitions automatically. With `// @ts-check` at the top of a `.js` file, they underline
misspelt options (see [debugging your code](https://www.plotissimo.com/docs/guide.html#debugging-your-code)).

## Claude, ChatGPT and other chat assistants

Give the chat the documentation before you ask your question. Attach `llms-full.txt` from the package or the site.
If the assistant can read web pages, you can instead ask it to read https://www.plotissimo.com/llms-full.txt first.

## Asking good questions

- Name the chart type and say what it should show, for example "a stacked bar chart of energy use per site and
  month".
- Give a few rows of your real data, in the form you have it. The assistant can turn it into Plotissimo's format.
- Say how your page loads Plotissimo: with a `<script>` tag, with `import`, or in a framework such as React or
  Laravel.
- Ask the assistant to name the guide section for every option it uses, so you can check them.
