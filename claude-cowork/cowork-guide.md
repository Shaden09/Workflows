# Claude CoWork Guide

## What is Claude CoWork?

Claude CoWork is a collaborative session mode where Claude works alongside you on sustained, complex tasks. For this workflow, CoWork sessions are where raw research becomes applied insight — where academic findings get translated into frameworks, content, and strategies for helping women untrap their expertise.

## How CoWork Fits the Workflow

```
NotebookLM (intake) → Obsidian (capture) → CoWork (synthesis & application)
                                                    │
                                            ┌───────┴───────┐
                                            │               │
                                      Frameworks      Content Seeds
                                      & Models        & Drafts
                                            │               │
                                            └───────┬───────┘
                                                    │
                                              Back to Obsidian
                                              (store outputs)
```

## Weekly CoWork Session Structure

### Setup (5 minutes)
1. Open a new CoWork session
2. Share your context: "I research IO Psychology, Adult Learning, Behavioral Economics, and Psychology to help women who write, teach, or speak untrap their expertise so they can publish, pitch, or present without negotiating with fear at the finish line."
3. Share this week's literature notes and insight bridges from Obsidian (copy-paste or upload)

### Synthesis Round (20 minutes)
Use the **Research Synthesis** prompt (see `prompts/research-synthesis.md`)
- Feed in 3-5 literature notes from the week
- Ask Claude to find patterns across them
- Identify what's new vs. what reinforces existing understanding

### Application Round (20 minutes)
Use one of:
- **Fear at the Finish Line Analysis** (`prompts/fear-finish-line-analysis.md`) — when you have research about avoidance, stalling, or self-sabotage
- **Content Development** (`prompts/content-development.md`) — when you want to turn an insight into a talk, post, or workshop
- **Framework Builder** (`prompts/framework-builder.md`) — when you're seeing a model emerge from the research

### Capture Round (10 minutes)
1. Copy Claude's synthesis memo into Obsidian → `08-CoWork-Outputs/`
2. Tag with relevant domains and concepts
3. Link to the source literature notes
4. Extract any content seeds into `06-Content-Seeds/`

## Monthly Deep Synthesis Session

Once per month, run a longer CoWork session (60-90 minutes):

1. **Feed Claude your month's theme tracker updates** — all four domains
2. **Ask for meta-patterns:** "Across everything I've shared this month, what patterns am I not seeing?"
3. **Stress-test a framework:** Share your current best model and ask Claude to challenge it
4. **Produce a draft:** Use Content Development prompts to write a first draft of something publishable
5. **Generate next month's research questions:** What gaps has this month revealed?

## Tips for Effective CoWork Sessions

- **Be specific about your audience.** Always ground Claude in the reality of your clients: women with deep expertise who stall at the point of making it public.
- **Push past the first answer.** Ask "what else?" and "what am I missing?" — the second and third synthesis passes are often the richest.
- **Bring tensions.** When two sources disagree or an insight feels uncomfortable, that's gold. Share it with Claude and explore the tension.
- **Name what you're building.** Whether it's a keynote, a chapter, a coaching framework, or a workshop — tell Claude the output format so it can shape the synthesis accordingly.
- **Save everything.** Even partial thoughts and rough frameworks. They compound over time in Obsidian.
