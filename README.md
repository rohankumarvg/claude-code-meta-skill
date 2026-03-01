# One SKILL to Rule Them All

A meta-skill for Claude Code that creates other skills.

## What is this?

Claude Code has a feature called Skills - SKILL.md files that teach Claude new capabilities. PR reviews, commit messages, testing patterns, code style enforcement, whatever you need.

This is a **meta-skill**. It teaches Claude how to create well-structured skills following Anthropic's best practices.

## Install

```bash
mkdir -p ~/.claude/skills/creating-skills
curl -o ~/.claude/skills/creating-skills/SKILL.md https://raw.githubusercontent.com/rohankumarvg/claude-code-meta-skill/main/SKILL.md
```

Or just copy `SKILL.md` into `~/.claude/skills/creating-skills/`

## Usage

Open Claude Code in any project and say:

> "Create a skill for PR reviews"

> "Build me a skill that writes commit messages"

> "I need a skill for API documentation"

Claude will build the SKILL.md with proper YAML frontmatter, progressive disclosure, decision trees, and validation - then install it.

## What it handles

- Proper YAML frontmatter (name, description, triggers)
- Three skill types: instruction-only, code-assisted, domain reference
- Six patterns: workflow, decision tree, template, domain reference, code execution, conditional detail
- Quality rules (token budget, cut unnecessary explanations)
- Validation checklist before saving
- Automatic installation to ~/.claude/skills/

## Built with this

I've used this meta-skill to create 7+ production skills for n8n workflow building, node configuration, validation, expression syntax, and more.
