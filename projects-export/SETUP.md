# ConsciStack — Claude Projects Version

## Setup

### 1. Create the Project
Go to claude.ai > Projects > New Project

### 2. Set Project Instructions
Copy the contents of `PROJECT_INSTRUCTIONS.md` and paste it into the project's **Custom Instructions** field.

### 3. Upload Knowledge Files
Upload all files from `knowledge-files/` to the project's knowledge base:

**Specialists** (upload all 7):
- `specialists/philosophical.md`
- `specialists/neurological.md`
- `specialists/technical.md`
- `specialists/metaphysical.md`
- `specialists/biological.md`
- `specialists/rhetoric.md`
- `specialists/artistic.md`

**QA team** (upload both):
- `qa/qa-lead.md`
- `qa/qa-engineer.md`

**Templates** (upload all 5):
- `templates/template-synthesis.md`
- `templates/template-framework.md`
- `templates/template-evaluation.md`
- `templates/template-critique.md`
- `templates/template-exploration.md`

### 4. (Optional) Upload References
If you have reference material in the Claude Code version's `references/` directory, upload those files too.

## Usage

Works the same as the Claude Code version, just in natural language:

| Claude Code | Claude Projects |
|-------------|-----------------|
| `/manager What is consciousness?` | "What is consciousness?" |
| `/manager framework What is consciousness?` | "framework: What is consciousness?" |
| `/manager evaluate IIT` | "evaluate: Integrated Information Theory" |
| `/manager critique Dennett's position` | "critique: Dennett's heterophenomenology" |
| `/philosophical What are qualia?` | "Using only the philosophical lens: What are qualia?" |

### Bypasses
- **Name specialists directly:** "Analyze this using only philosophical and neurological"
- **Skip orchestration:** "direct: Just answer this without the full workflow"
- **Request QA:** "Include QA review" at the end of any question

### Subset Projects
To create a lighter project for a specific use case, only upload the specialists you need. The project instructions handle any combination.
