---
name: creating-skills
description: Creates well-structured Claude Code skills for any purpose. Use when the user asks to create, build, write, or generate a new skill, or when they say /creating-skills. Handles the full process from understanding requirements to writing SKILL.md with proper frontmatter, progressive disclosure, and bundled reference files.
---

# Creating Skills for Claude Code

## Workflow

### Step 1: Understand the skill's purpose

Ask (if not already clear):
- What task should this skill help with?
- Is it for a specific tool/domain or a general workflow?
- Should it include executable scripts, or just instructions?

### Step 2: Determine skill type

**Type A - Instruction-only** (no code):
Pure markdown guidance, workflows, templates. Good for: writing, analysis, review processes.

**Type B - Code-assisted** (with scripts):
Includes executable scripts Claude runs via bash. Good for: file processing, API operations, build tools.

**Type C - Domain reference** (knowledge base):
Organized reference material loaded on demand. Good for: API docs, schema references, style guides.

### Step 3: Write the skill

#### YAML Frontmatter (required)

```yaml
---
name: skill-name-here
description: Does X and Y. Use when the user asks about Z or needs to do W.
---
```

**name rules:**
- Max 64 chars, lowercase, hyphens only
- No "anthropic" or "claude" in the name
- Gerund form preferred: `processing-pdfs`, `analyzing-data`

**description rules:**
- Max 1024 chars, third person ("Processes files" not "I process files")
- Must include WHAT it does AND WHEN to use it
- Include trigger keywords users would naturally say

#### Body Structure

**Simple skill (under 200 lines):**
```
# Skill Title
## Quick start -> ## Workflow -> ## Rules
```

**Medium skill (200-500 lines):**
```
# Skill Title
## Quick start -> ## Decision tree -> ## Workflow A -> ## Workflow B -> ## Reference
```

**Complex skill (needs multiple files):**
```
# Skill Title
## Quick start -> ## Decision tree -> ## Core workflow
Detailed reference: See [reference.md](reference.md)
```

All references MUST be one level deep from SKILL.md. Never chain references.

#### File Organization

```
skill-name/
  SKILL.md              # Main file (always loaded when triggered)
  reference.md          # Detailed reference (loaded on demand)
  examples.md           # Usage examples (loaded on demand)
  scripts/              # Executable scripts (if needed)
```

### Step 4: Apply quality rules

**The token budget mindset:** Context window is shared. Every token competes with conversation history.

**Cut on sight:**
- Explanations of things Claude already knows
- Generic introductions ("This skill provides comprehensive guidance...")
- Restating what the description says
- Explaining how Claude should think

**Keep:**
- Specific commands, code, or templates Claude wouldn't know
- Domain-specific rules or constraints
- Project-specific context
- Decision trees

**Freedom levels:**
- High freedom (writing, reviews): Give guidelines, not exact steps
- Medium freedom (integrations, processing): Provide templates with parameters
- Low freedom (migrations, security): Exact commands, warn against modifications

**Common mistakes:**
1. Over-explaining (treat Claude as senior colleague, not intern)
2. Too many options (pick the best one, not five)
3. Nested references (keep everything one level from SKILL.md)
4. Vague descriptions ("Helps with documents" vs "Extracts text from PDFs")
5. Windows backslash paths (always use forward slashes)

### Step 5: Validate

```
Skill Checklist:
- [ ] name: lowercase, hyphens, under 64 chars, no reserved words
- [ ] description: specific, what + when, under 1024 chars, third person
- [ ] SKILL.md body under 500 lines
- [ ] No unnecessary explanations
- [ ] References one level deep
- [ ] Forward slashes in all paths
- [ ] Consistent terminology
- [ ] Clear sequential workflows
- [ ] If scripts: error handling, no magic numbers
```

### Step 6: Install

Save to: `~/.claude/skills/[skill-name]/SKILL.md`

Test by asking Claude to do something the skill covers in a new conversation.

## Skill Patterns

### Workflow Pattern
Multi-step process with checklist tracking. Use for: code reviews, deployments, data migrations.

### Decision Tree Pattern
Route to different workflows based on context. Use for: document processing, multi-format handling.

### Template Pattern
Produce structured output with consistent format. Use for: commit messages, reports, emails.

### Domain Reference Pattern
Lookup information organized by topic with bundled reference files. Use for: API docs, style guides.

### Code Execution Pattern
Run scripts with validate-and-retry cycles. Use for: file processing, data transformation, testing.

Most real skills combine 2-3 patterns. Common combos:
- Decision Tree + Workflow (route to different step-by-step processes)
- Workflow + Template (process that produces structured output)
- Domain Reference + Code Execution (look up info, then run scripts)
