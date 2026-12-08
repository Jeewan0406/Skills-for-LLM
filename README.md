# Plain English UI

A skill for Claude that answers in simple, plain English with scientist-level critical analysis, and shows answers as clickable card panels and numbered step guides in the chat.

It is written for readers whose first language is not English. The words stay easy, while the thinking stays at the level a PhD examiner would expect, and every fact, number, step and limit stays in the answer.

## What it does

- **Plain English answers.** Sentences carry one idea each, hard words are explained the first time they appear, and common AI phrases are left out.
- **Scientist-level analysis.** For questions about causes, quality, truth or choice, the skill separates source facts from its own reading, rates how strong the evidence is, tests whether a cause is real, names rival explanations, shows the evidence against, checks every number and says what would change its conclusion.
- **Step guides for tasks.** Setup and repair answers come as numbered steps with one action each, copy-ready code blocks for links and commands, an "Important limitation" section and one closing question.
- **A card panel for sets of things.** Options, tools and risks appear as cards with an icon, a numbered title, a short tag, two or three plain lines and a source link when a card states a fact.
- **Follow-up buttons.** Each card has a "Go deeper ↗" button, and the panel ends with buttons such as "Show the evidence against ↗", which send the next question for you.
- **Clean sources.** Each fact carries its own citation, and each source site is listed once at the end instead of after every step.
- **A backup layout.** When a chat cannot draw panels, the same cards appear as markdown tables with icons and dividers.

Every answer follows the same order, leaving out any part the question does not need:

answer → reasoning or analysis → step guide or panel → what it means → weak point → how sure → one closing question

## Install in Claude chat (claude.ai and the Claude app)

1. Turn on **Code execution and file creation** in Settings > Capabilities, because skills need it.
2. Download `plain-english-ui.zip` from this repository.
3. Open Customize > Skills, click the "+" button, then "Create skill" and "Upload a skill".
4. Upload the ZIP file and switch the skill on.

Do not upload GitHub's own "Download ZIP" file. That file puts the skill inside a folder with a different name, and Claude rejects a skill whose folder name does not match the skill name.

## Install in Claude Code

Copy the `plain-english-ui` folder into `~/.claude/skills/`. Claude Code cannot draw the card panel, so it uses the markdown backup layout there.

## How to use it

Ask any explanation, comparison, study or how-to question, and the skill starts by itself. You can also call it by name, for example:

```
/plain-english-ui What are the ways to keep a daily maintenance log?
```

## Good to know

- If you also use other writing skills that start on their own, such as an everyday English skill, switch them off. Two skills with different rules can pull an answer in different directions.
- Each follow-up button sends a normal message, so it uses the same amount of your limit as typing that question yourself.
- The skill never invents a number, source or result to fill a card. A card it cannot support is left out.

## Claude answer-style instruction

`claude-instruction/claude-system-instruction.md` is a full answer-style instruction for Claude's personal preferences (custom instructions) box. It covers coloured in-text citations with exact-spot links, a numbered APA 7 reference list with Location lines, honest verdicts with a one-line Checks score, plain English with university-level depth, and in-chat UI such as Rich Card View, stat tiles, step cards and diagrams matched to the idea. It is 32,752 characters, just under the 32,768-character limit, so any new rule needs a cut first.

## Files

| File | What it is |
|---|---|
| `plain-english-ui/SKILL.md` | The skill itself |
| `plain-english-ui.zip` | The same skill, packed for upload to Claude chat |
| `claude-instruction/claude-system-instruction.md` | The answer-style instruction for Claude's custom instructions box |
