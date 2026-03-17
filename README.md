# ConsciStack

A multi-disciplinary consciousness research team implemented as [Claude Code](https://claude.com/claude-code) skills. ConsciStack transforms Claude from a single generic assistant into a coordinated team of 10 specialist researchers, each bringing a distinct disciplinary lens to questions about consciousness, mind, and subjective experience.

Inspired by [gstack](https://github.com/garrytan/gstack) — the concept of "explicit gears" applied to consciousness research instead of software engineering.

## The Team

| Specialist | Command | Domain |
|-----------|---------|--------|
| **Manager** | `/manager` | Orchestrator — selects specialists, coordinates analysis, synthesizes findings |
| **Philosophical** | `/philosophical` | Philosophy of mind, conceptual analysis, thought experiments, phenomenology |
| **Neurological** | `/neurological` | Neuroscience, neural correlates, brain mechanisms, empirical evidence |
| **Technical** | `/technical` | Computational models, information theory, formal frameworks |
| **Metaphysical** | `/metaphysical` | Ontology, first principles, the fundamental nature of reality and mind |
| **Biological** | `/biological` | Evolutionary biology, embodied cognition, comparative biology |
| **Rhetoric** | `/rhetoric` | Argumentation, framing, discourse analysis, how language shapes understanding |
| **Artistic** | `/artistic` | Aesthetics, creative expression, phenomenological description |
| **QA Lead** | `/qa-lead` | Framework evaluation, methodology review, scoring rubrics |
| **QA Engineer** | `/qa-engineer` | Logic verification, consistency checking, fallacy detection |

## How It Works

**The Manager** is the primary entry point. Give it a question and it will:

1. Parse your question and determine the best output mode
2. Select which specialists are relevant (from a focused few to the full team)
3. Scan the reference library for relevant material
4. Run each specialist's methodology against the question
5. Synthesize findings — identifying convergence, tension, and emergent insights
6. Optionally run a QA pass to stress-test the output

You can also invoke any specialist directly for a single-lens analysis.

### Output Modes

The Manager supports five output modes, inferred from context or specified explicitly:

| Mode | Invocation | Purpose |
|------|-----------|---------|
| **Framework** | `/manager framework <question>` | Build a new conceptual framework |
| **Evaluate** | `/manager evaluate <claim>` | Assess an existing theory or claim |
| **Critique** | `/manager critique <text>` | Deep critical analysis |
| **Synthesize** | `/manager synthesize <topic>` | Combine perspectives into a unified view |
| **Explore** | `/manager explore <topic>` | Open-ended investigation |

## Reference Library

ConsciStack includes a dynamic reference library at `references/`. Drop papers, notes, or documents into domain folders and the Manager will consult them at runtime.

```
references/
├── index.md              # Catalog of available domains
├── neurology/            # Brain imaging, neural correlates, etc.
├── philosophy/           # Philosophy of mind, phenomenology
├── metaphysics/          # Ontology, first principles
├── theory/               # Consciousness theories (IIT, GWT, etc.)
├── biology/              # Evolutionary, embodied cognition
├── rhetoric/             # Argumentation, discourse analysis
├── technical/            # Computational models, information theory
├── artistic/             # Aesthetics, creativity, expression
├── interdisciplinary/    # Cross-cutting works
└── <any-new-folder>/     # Add domains as needed
```

The folder structure is convention-based — any folder you add is automatically discoverable. Update `references/index.md` with a brief description when you create new domain folders.

## Installation

### Option A: Claude Code (CLI)

```bash
git clone https://github.com/hybridkris/conscistack.git ~/.claude/skills/conscistack
cd ~/.claude/skills/conscistack
./setup
```

The setup script symlinks each skill into `~/.claude/skills/` where Claude Code discovers them automatically.

### Option B: Claude Projects (Web)

ConsciStack also works as a Claude Project on claude.ai — no CLI required.

1. Create a new Project on [claude.ai](https://claude.ai)
2. Paste the contents of [`projects-export/PROJECT_INSTRUCTIONS.md`](projects-export/PROJECT_INSTRUCTIONS.md) into the project's **Instructions**
3. Upload all files from [`projects-export/knowledge-files/`](projects-export/knowledge-files/) to the project's **Files**

That's it — 14 files total (7 specialists, 2 QA, 5 templates). See [`projects-export/SETUP.md`](projects-export/SETUP.md) for full details.

**Usage in Claude Projects:**

| Claude Code | Claude Projects |
|-------------|-----------------|
| `/manager What is consciousness?` | "What is consciousness?" |
| `/manager framework <question>` | "framework: \<question\>" |
| `/manager evaluate <claim>` | "evaluate: \<claim\>" |
| `/manager critique <text>` | "critique: \<text\>" |
| `/philosophical <question>` | "Using only the philosophical lens: \<question\>" |

You can also bypass orchestration ("direct: just answer this") or request specific specialists ("analyze using only philosophical and neurological").

## Extending the Team

Adding a new specialist requires three steps:

1. Create `<name>/SKILL.md` following the standard skill format
2. Create `references/<domain>/` and add reference material (optional)
3. Run `./setup` to register the new skill

The Manager discovers new specialists automatically at runtime — no hardcoded list to update.

## Design Principles

- **Explicit gears** — Different questions need different thinking. Neurological analysis ≠ metaphysical reasoning ≠ rhetorical framing. Switch modes deliberately.
- **Dynamic references** — Knowledge is consulted at runtime, not baked into prompts. Add new material anytime without rebuilding.
- **Convention over configuration** — Drop a folder, run setup, it works. No config files to edit.
- **Disciplinary integrity** — Each specialist follows their own methodology faithfully. Tensions between disciplines are preserved, not smoothed over — they're often where the most interesting insights live.
- **Read-only by default** — Skills analyze and produce output in conversation. No files are modified unless you explicitly ask.

## License

MIT
