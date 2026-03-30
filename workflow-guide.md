# Research Workflow Guide

## The Weekly Research Cycle

This workflow runs on a weekly cadence with four phases. Each phase feeds the next, creating a compounding knowledge system.

---

## Phase 1: Source Intake (Google NotebookLM)

**When:** Monday–Tuesday
**Time:** 30–45 minutes

### What to feed NotebookLM

Add 3–5 new sources per week across your four domains:

- **Academic papers** from Google Scholar, JSTOR, PsycINFO
- **Podcast transcripts** from experts in your domains
- **Book chapters** you're currently reading
- **Industry reports** on women in leadership, publishing, speaking
- **Substack/newsletter posts** from researchers doing applied work

### How to use NotebookLM

1. **Upload sources** into the appropriate domain notebook (see `notebooklm/notebook-setup-guide.md`)
2. **Generate an Audio Overview** — listen during commute/exercise to absorb passively
3. **Ask targeted questions** of your sources using these prompts:

```
"What does this source say about why experts hesitate to share their knowledge publicly?"

"What mechanisms does this research identify for overcoming avoidance behavior at the point of completion?"

"How does this connect to self-efficacy theory and women's professional identity?"

"What practical interventions does this suggest for someone stuck between knowing and doing?"
```

4. **Save NotebookLM's responses** — copy key insights to capture in Obsidian (Phase 2)

---

## Phase 2: Knowledge Capture (Obsidian)

**When:** Wednesday–Thursday
**Time:** 30–45 minutes

### Process

1. **Create Source Notes** for each new source using the template (`obsidian/templates/source-note.md`)
2. **Write Literature Notes** that capture insights in your own words (`obsidian/templates/literature-note.md`)
3. **Update the Theme Tracker** with emerging patterns (`obsidian/templates/theme-tracker.md`)
4. **Create Insight Bridges** when you see connections across domains (`obsidian/templates/insight-bridge.md`)

### Linking Strategy

The power of Obsidian is in connections. Always link:

- Source notes → Literature notes (what you extracted)
- Literature notes → Theme tracker (which theme it supports)
- Insight bridges → Multiple literature notes (cross-domain connections)
- Everything → Your core concept tags:
  - `#untrapping` — mechanisms for releasing trapped expertise
  - `#finish-line-fear` — fear/avoidance at the completion stage
  - `#expertise-identity` — the gap between knowing and claiming expertise
  - `#women-and-visibility` — gender-specific dynamics of public expertise
  - `#publish-pitch-present` — practical application to output types

---

## Phase 3: Synthesis & Application (Claude CoWork)

**When:** Friday
**Time:** 45–60 minutes

### Process

1. Open a **Claude CoWork session** (see `claude-cowork/cowork-guide.md`)
2. Share your week's literature notes and insight bridges
3. Use the synthesis prompts to:
   - Identify cross-domain patterns you missed
   - Pressure-test your emerging frameworks
   - Generate applied content ideas from the research
   - Draft frameworks, models, or content outlines

### What CoWork produces

- **Research Synthesis Memos** — what the week's research adds to your understanding
- **Framework Iterations** — evolving models for how expertise gets trapped and untrapped
- **Content Seeds** — ideas for talks, posts, chapters, or workshops grounded in research
- **Question Lists** — what to investigate next week

---

## Phase 4: Review & Plan (Obsidian + CoWork)

**When:** Sunday
**Time:** 20 minutes

1. Complete the **Weekly Research Review** template in Obsidian
2. Identify gaps in your knowledge graph
3. Queue sources for next week's NotebookLM intake
4. Note which research domains need more attention

---

## Monthly Deep Dive

Once per month, dedicate a longer session (2–3 hours) to:

1. **Audit your Obsidian graph** — which nodes have the most connections? Which are orphaned?
2. **Run a Claude CoWork deep synthesis** — feed it your month's theme tracker updates and ask for meta-patterns
3. **Produce one piece of applied content** — a blog post, talk outline, workshop module, or framework visual that translates research into practice
4. **Update your research domains** files with new key findings (see `research-domains/`)
