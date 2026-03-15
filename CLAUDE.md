# ConsciStack

Consciousness research team stack — a set of Claude Code skills that provide specialist perspectives for analyzing consciousness.

## Usage

- `/manager <question>` — primary entry point; orchestrates specialists and synthesizes
- `/manager framework <question>` — build a structured framework
- `/manager evaluate <claim>` — evaluate a theory or claim
- `/manager critique <text>` — deep critical analysis
- `/manager synthesize <topic>` — multi-perspective synthesis
- `/manager explore <topic>` — open-ended exploration

Individual specialists can be invoked directly:
`/philosophical`, `/neurological`, `/technical`, `/metaphysical`, `/biological`, `/rhetoric`, `/artistic`

QA team: `/qa-lead`, `/qa-engineer`

## Project structure

```
conscistack/
├── manager/           # Orchestrator skill
├── philosophical/     # Philosophy of mind
├── neurological/      # Neuroscience
├── technical/         # Computational models, information theory
├── metaphysical/      # Ontology, first principles
├── biological/        # Evolutionary biology, embodied cognition
├── rhetoric/          # Argumentation, framing
├── artistic/          # Aesthetics, creativity, subjective experience
├── qa-lead/           # Framework evaluation
├── qa-engineer/       # Logic verification
├── references/        # Dynamic reference library (convention-based folders)
├── templates/         # Output format templates
└── setup              # Installation script
```

## Adding a new specialist

1. Create `conscistack/<name>/SKILL.md` following the standard format
2. Create `references/<domain>/` if new reference material is needed
3. Update `references/index.md` with the new domain
4. Run `./setup` to register the new skill

## Adding references

Drop files into `references/<domain>/`. Any folder is valid — the Manager discovers them at runtime. Update `references/index.md` when adding new domain folders.
