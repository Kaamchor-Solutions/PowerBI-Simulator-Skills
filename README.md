# Power BI-Style Analysis Helper

Use this project with ChatGPT, Claude, or another chat AI to explore spreadsheet data and plan a report inspired by Microsoft Power BI. You do **not** need to know how to code to try the included example.

> **Important:** This is not Microsoft Power BI. It does not open or create real Power BI reports, connect to your Power BI account, or publish dashboards. It provides instructions an AI can follow and an optional, limited helper for some simple data checks.

## Try the included example

The example uses made-up sales information. It is safe to use for learning and does not describe real people or sales.

1. Open [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) and copy its text. In your AI chat app, paste it into the first message, or into the app's project/custom instructions if it has that feature. If your app cannot keep project instructions, paste the text at the beginning of the chat.
2. Open the [example sales files](examples/demo_sales/). Download these three files and attach them to your chat: `customers.csv`, `products.csv`, and `orders.csv`. On GitHub, open each file and choose **Download raw**.
3. Paste this request into the chat:

   > Please look at the three example files I attached. In everyday language, explain what each file contains, how the information might fit together, and suggest a simple one-page sales dashboard. Tell me what you were actually able to inspect. Clearly label suggestions and estimates, and do not make up results.

4. Ask follow-up questions in ordinary language—for example, “What does each row represent?” or “What should I check before trusting these totals?”

The AI app must be able to read the attached files for this to work. Its file and analysis features vary. If it cannot open the files, ask it to explain what it needs, or paste a small, non-sensitive sample instead.

## Use your own data

You can try the same approach with a spreadsheet or data file your AI app accepts:

- Paste the instructions from [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md), then attach only the files needed for your question.
- Ask the AI to explain the tables, suggest how they may relate, draft formulas, or sketch a report layout.
- Ask it to say which files it could actually read and to separate checked results from suggestions or assumptions.

**Protect your information.** Only share data you are allowed to share. Check your AI app's privacy and file-handling settings before uploading anything. Remove or disguise names, account numbers, and other sensitive details when possible. A summary can still contain sensitive information, even if it does not show the original rows.

## What the output looks like

Here is part of the report the helper produces for the included example. The request ([`net-sales-by-category-request.json`](examples/demo_sales/net-sales-by-category-request.json)) declares the two relationships, groups orders by product category, and asks for net sales as `Quantity * UnitPrice * (1 - DiscountPct)`:

```sh
python scripts/bi_report.py --config examples/demo_sales/report-request.json --output demo-report.md
```

> **Net sales by category**
>
> Fact table: `Orders` · Rows used: 10 / 10 · Filtered out: 0
>
> | Products.Category | Net Sales | Order Count | Rows |
> |---|---|---|---|
> | Accessories | 635 | 5 | 5 |
> | Computers | 595 | 3 | 3 |
> | Software | 475 | 2 | 2 |
>
> Only declared direct fact-to-dimension lookups, explicit filters, and listed aggregation operations are implemented; no DAX context, M query, or Power BI engine is present.

Total net sales come to 1705 across 10 orders. The same report also lists each file's columns and checks that every order's customer and product exist. These numbers were computed by the helper from the made-up files, not estimated by an AI; an AI using the skill is told to quote them rather than invent its own. A longer sample is in [`docs/sample-output.md`](docs/sample-output.md).

## Install

For an AI coding agent (Claude Code, Codex CLI, Gemini CLI, OpenCode, Kilo Code), pick one of the first two routes. Each one Each one installs only the skill's own files (no tests, no CI), in a folder named `powerbi-simulator`.

### Option 1: download the release zip

Each [release](https://github.com/Kaamchor-Solutions/PowerBI-Simulator-Skills/releases) has `powerbi-simulator.zip`. It holds one folder, `powerbi-simulator/`, with `SKILL.md`, `protocols/`, `references/`, `scripts/`, `templates/` and the made-up `examples/demo_sales/` files. Unzip it into your agent's skills folder from the table below, or upload it where your assistant accepts a skill zip.

```sh
# Claude Code, personal scope
unzip powerbi-simulator.zip -d ~/.claude/skills/
```

To build the same zip from a checkout: `python scripts/build_archive.py --skill` (it writes `dist/powerbi-simulator.zip`).

### Option 2: Claude Code plugin marketplace

```text
/plugin marketplace add Kaamchor-Solutions/agent-skills
/plugin install powerbi-simulator@kaamchor
```

The marketplace lives in [Kaamchor-Solutions/agent-skills](https://github.com/Kaamchor-Solutions/agent-skills), the index of every Kaamchor skill. It becomes available when that repository is public.

### Where the folder goes

| Harness | Personal folder | Project folder |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/powerbi-simulator/` | `.claude/skills/powerbi-simulator/` |
| OpenCode | `~/.config/opencode/skills/powerbi-simulator/` (also reads `~/.claude/skills/` and `~/.agents/skills/`) | `.opencode/skills/powerbi-simulator/` |
| Kilo Code | `~/.kilo/skills/powerbi-simulator/` (also reads `~/.agents/skills/`) | `.kilo/skills/powerbi-simulator/` |
| Codex CLI | `~/.agents/skills/powerbi-simulator/` | `.agents/skills/powerbi-simulator/` |
| Gemini CLI | `~/.gemini/skills/powerbi-simulator/` or `~/.agents/skills/powerbi-simulator/` | `.gemini/skills/powerbi-simulator/` |

Then start the harness and type `/powerbi-simulator` (Claude Code) or ask for "the powerbi-simulator skill" by name.

To let the agent run the optional helper, install its one dependency in the same environment (only needed for `.xlsx` files):

```sh
python -m pip install -r ~/.claude/skills/powerbi-simulator/scripts/requirements.txt
```

### Option 3: chat apps (ChatGPT, Claude, Gemini) without skills

Paste [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) into the app's project or custom instructions, or at the start of a chat, as in [Try the included example](#try-the-included-example). This gives the app the instructions only: it cannot run the helper, and it can read your files only if the app itself supports attachments. [Using the project with different AI apps](docs/using-with-llms.md) has the details.

## What it can—and cannot—do

It can help you understand accessible tables, suggest how tables could fit together, draft formulas used in Power BI, and describe a report layout. If the optional helper is set up and run, it can also perform a limited set of clearly defined checks and calculations on supported files.

It **cannot** act as Power BI itself. It does not open `.pbix` or `.pbip` reports, connect to a Power BI account, create real interactive charts, refresh or publish a report, or run and verify general Power BI formulas. Suggested formulas and dashboard layouts are drafts—not tested Power BI results. The AI's ability to read files or calculate anything depends on the app and features you are using; instructions alone do not give it access.

## Want more detail?

- [What the helper supports and its limitations](docs/methods-and-limitations.md)
- [Using the project with different AI apps](docs/using-with-llms.md)
- [Optional setup and helper instructions](docs/installation.md) — this section is for people comfortable installing software; it is not needed to try the chat example.
- [Contributing](CONTRIBUTING.md), [security](SECURITY.md) and the [changelog](CHANGELOG.md)
- [Example files and their notes](examples/demo_sales/README.md)

## More Kaamchor skills

[Kaamchor-Solutions/agent-skills](https://github.com/Kaamchor-Solutions/agent-skills) is the index of every Kaamchor skill: smaller skills for meeting notes, briefs, workflows and presentations, plus the [SPSS Simulator](https://github.com/Kaamchor-Solutions/SPSS-Simulator-Skills) and [System Design Coach](https://github.com/Kaamchor-Solutions/System-Design-Coach).

## License and trademark

This is an independent community project. It is not affiliated with or endorsed by Microsoft. “Power BI” is a Microsoft trademark. The project is shared under the [MIT License](LICENSE).

## Who builds this

Built by [Kaamchor](https://bekaamchor.com/?utm_source=github&utm_medium=readme&utm_campaign=PowerBI-Simulator-Skills),
a small team that connects the tools a business already uses to AI, with a person keeping the
final say. If this looks like a problem you have,
[book a free 30-minute call](https://bekaamchor.com/contact?utm_source=github&utm_medium=readme&utm_campaign=PowerBI-Simulator-Skills)
or write to [hello@bekaamchor.com](mailto:hello@bekaamchor.com).
More: [demos](https://github.com/Kaamchor-Solutions/demos) ·
[all Kaamchor repos](https://github.com/Kaamchor-Solutions).
