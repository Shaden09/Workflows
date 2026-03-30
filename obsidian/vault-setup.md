# Obsidian Vault Setup

## Vault Name
`Untrapping-Expertise-Research`

## Folder Structure

```
Untrapping-Expertise-Research/
├── 00-Inbox/                    # Quick capture, unsorted notes
├── 01-Sources/                  # Source notes (one per paper/book/article)
│   ├── IO-Psychology/
│   ├── Adult-Learning/
│   ├── Behavioral-Economics/
│   └── Psychology/
├── 02-Literature-Notes/         # Your interpretations and extractions
├── 03-Theme-Tracker/            # Running theme documents
├── 04-Insight-Bridges/          # Cross-domain connections
├── 05-Frameworks/               # Evolving models and frameworks
├── 06-Content-Seeds/            # Ideas for applied content
├── 07-Weekly-Reviews/           # Weekly research review notes
├── 08-CoWork-Outputs/           # Synthesis memos from Claude CoWork
└── Templates/                   # Note templates (copy from this repo)
```

## Required Plugins

Install these community plugins:

| Plugin | Purpose |
|--------|---------|
| **Dataview** | Query and filter notes by tags, dates, domains |
| **Templater** | Use the templates from this repo with auto-fill |
| **Graph Analysis** | Find clusters and orphan notes in your research |
| **Calendar** | Navigate weekly reviews by date |
| **Tags Pane** | Browse all research tags at a glance |

## Core Tags

Apply these tags consistently across all notes:

### Domain Tags
- `#domain/io-psych`
- `#domain/adult-learning`
- `#domain/behavioral-econ`
- `#domain/psychology`

### Concept Tags
- `#untrapping` — mechanisms for releasing trapped expertise
- `#finish-line-fear` — fear, avoidance, or stalling at the completion stage
- `#expertise-identity` — the gap between knowing and owning expertise
- `#women-and-visibility` — gender-specific dynamics
- `#publish-pitch-present` — the three output modes

### Mechanism Tags
- `#mechanism/loss-aversion` — fear of what publishing/presenting might cost
- `#mechanism/impostor` — not believing you're expert enough
- `#mechanism/perfectionism` — the work is never ready enough
- `#mechanism/approach-avoidance` — wanting it and fearing it simultaneously
- `#mechanism/tacit-knowledge` — knowing more than you can say
- `#mechanism/identity-threat` — visibility threatens current self-concept

### Application Tags
- `#intervention` — a researched strategy or technique
- `#framework` — an emerging model or framework
- `#content-idea` — seed for a talk, article, workshop, or book chapter
- `#case-study` — real example that illustrates a concept

## Properties (YAML Frontmatter)

Every note should include these properties at minimum:

```yaml
---
date: {{date}}
type: source | literature | theme | bridge | framework | review
domain: [io-psych, adult-learning, behavioral-econ, psychology]
tags: []
status: seed | developing | mature
---
```

## Dataview Queries

Add these as pinned notes for dashboard views:

### Research Dashboard
```dataview
TABLE domain, status, date
FROM "02-Literature-Notes"
SORT date DESC
LIMIT 20
```

### Insight Bridges by Domain Combination
```dataview
TABLE domain, tags
FROM "04-Insight-Bridges"
SORT date DESC
```

### Content Seeds Ready for Development
```dataview
TABLE type, domain, status
FROM "06-Content-Seeds"
WHERE status = "developing" OR status = "mature"
SORT date DESC
```

### Mechanisms Most Referenced
```dataview
TABLE length(file.inlinks) AS references
FROM #mechanism
SORT references DESC
```
