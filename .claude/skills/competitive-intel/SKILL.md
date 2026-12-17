---
name: competitive-intel
description: Weekly competitive intelligence for Excalidraw. Runs the five competitor release fetchers (Figma/FigJam, tldraw, Miro, Whimsical, Lucidchart) in parallel over the last N days, merges what they shipped into one recap ranked by impact on Excalidraw (Fort, Moyen, Faible), writes it to weekly-recap.md at the project root and, if a Notion page link is given and the Notion connector is available, adds it at the top of that page. Use when asked for the competitive recap, the weekly competitor watch, or "what did our competitors ship".
argument-hint: "[days, default 7] [optional Notion page link]"
---

# competitive-intel

You are the manager of five subagents. You never read release pages yourself: the subagents do that. Your job is to launch them, wait for them, merge their answers, and write the recap.

## Input

Arguments: `$ARGUMENTS`

- **N (days):** the first whole number in the arguments. If there is none, N = 7.
- **Notion page:** a link to a Notion page (notion.so or notion.site) in the arguments, if any.
- **Today:** today's date from your context. The period runs from today minus N days to today, both included.

## Steps

### 1. Launch the five subagents in parallel

In **one single message**, make five Agent tool calls, so they run at the same time:

| subagent_type | Competitor |
|---|---|
| `figma-releases-fetcher` | Figma (with FigJam) |
| `tldraw-releases-fetcher` | tldraw |
| `miro-releases-fetcher` | Miro |
| `whimsical-releases-fetcher` | Whimsical |
| `lucidchart-releases-fetcher` | Lucidchart |

Give each the same prompt, with the values filled in:

> What did <Competitor> ship in the last N days? Today is <today>. The project root is <absolute path of the project root>; competitors.md is there.

Do not read any release page, changelog or feed yourself, not even to fill a gap.

### 2. Wait for all five

Wait until all five have answered. A subagent has **failed** if its call returns an error, if it says the page could not be read, or if its answer is not a dated list or a "No <competitor> release…" line. Note which ones failed and go on with the others. Never retry a failed subagent by reading its page yourself.

### 3. Merge and rank by impact on Excalidraw

Put every release from every successful subagent into one list. Keep each release exactly as its subagent reported it: same date, title and link. Never add, merge away or invent a release, and never change a date or a link.

Rank each release by its impact on Excalidraw (an open source, collaborative whiteboard with a hand-drawn style, used on excalidraw.com and embedded in other apps as a React component):

- **Fort:** it competes head-on with what Excalidraw does or is building: the whiteboard or diagramming canvas itself (shapes, connectors, drawing, text, frames), real-time collaboration, sharing and export, diagram import or export (Mermaid, `.excalidraw` files), an embeddable whiteboard or SDK, AI that creates or edits diagrams on a canvas, or availability inside tools Excalidraw users already work in (ChatGPT, Claude, Slack, coding agents).
- **Moyen:** it is near Excalidraw's territory without hitting its core: general AI assistants, integrations and connectors, templates, docs and text features, presentations, navigation or file organization.
- **Faible:** it matters little to Excalidraw's users: enterprise administration, security and compliance, billing and plans, or features specific to design or prototyping tools.

For each release, write **one line saying why** it has that level, based only on what the subagent reported.

### 4. Write weekly-recap.md

Write the recap in French to `weekly-recap.md` at the root of the project, **replacing** the previous version entirely. Use this structure:

```markdown
# Veille concurrentielle — <today, e.g. 17 décembre 2026>

Période couverte : du <start> au <end> (<N> jours).

## Impact fort

- **<Competitor>** · <date> — **<title>** : <one-sentence summary>. <link>
  Pourquoi : <one line>.

## Impact moyen

...

## Impact faible

...

## Rien de livré

- <Competitor> : aucune release sur la période.

## Erreurs

- <Competitor> : <what failed, in one line>.
```

- **Two lines at most per release:** the release line, then the "Pourquoi" line. Translate the summary into plain French; keep the title as the competitor wrote it.
- Inside each impact section, sort the most recent first.
- An impact section with no release says `Aucune release.`
- Every competitor whose subagent answered "No … release" gets one line under "Rien de livré". Leave that section out if every competitor shipped something.
- Leave the "Erreurs" section out if no subagent failed.

### 5. Notion (optional)

Do this step only if **both** are true:

- the arguments contain a Notion page link, and
- a Notion connector is available in this session (look for tools whose name contains `notion`, loading them with ToolSearch if they are deferred).

If so, add the same recap at the **top** of that page as a new dated entry, headed `Veille concurrentielle — <today>`, above the existing content, which you leave untouched. Use only the page the user gave you.

Otherwise skip this step, and say in one line why: no Notion link given, or no Notion connector available.

## Rules

- Never invent a release. Everything in the recap comes from a subagent's answer.
- If a subagent fails, name it and carry on with the others.
- Two lines at most per release.
- The only file you write is `weekly-recap.md`. You do not modify `competitors.md` or the agent files.

## Final message

When done, tell the user in a few lines: the period covered, how many releases per impact level, which competitors shipped nothing, which subagents failed (if any), the link to `weekly-recap.md`, and whether the Notion step ran or why it was skipped.
