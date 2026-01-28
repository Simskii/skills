# Contributing to Skills

Thank you for your interest in contributing!

## Adding a New Skill

### 1. Create Your Namespace

Create a folder under `skills/` with your GitHub username or organization:

```
skills/
└── your-username/
    └── your-skill/
```

### 2. Required Files

Every skill must have a `SKILL.md` file with:

- **Frontmatter** - Metadata (name, description, license, etc.)
- **Overview** - What the skill does
- **Commands** - Available commands/tools
- **Examples** - Usage examples
- **Error Handling** - How to handle common errors

### 3. SKILL.md Template

```markdown
---
name: my-skill
description: One-line description
license: MIT
compatibility: curl, jq, bash
metadata:
  author: your-username
  version: "1.0.0"
---

# My Skill Name

## Overview

Brief description of what this skill enables.

## Commands

### Command 1

\`\`\`bash
./script.sh <arg1> [arg2]
\`\`\`

| Argument | Description |
|----------|-------------|
| arg1 | Required argument |
| arg2 | Optional argument |

## Examples

### Example 1: Basic Usage

User: "How do I..."

\`\`\`bash
./script.sh value
\`\`\`

## Error Handling

| Error | Solution |
|-------|----------|
| "Not found" | Try alternative search |

## Notes

Any additional information.
```

### 4. Best Practices

#### For SKILL.md

- Write for AI consumption - be explicit and unambiguous
- Include example dialogues showing user intent → action
- Document all edge cases and error scenarios
- Provide formatting guidelines for AI responses
- Include "when to ask clarifying questions" section

#### For Scripts

- Use environment variables for API keys (never hardcode)
- Include usage help (`--help` or no-args message)
- Return meaningful exit codes
- Output structured data (JSON preferred)
- Handle errors gracefully with helpful messages

#### For Documentation

- Keep README.md human-friendly
- Keep SKILL.md AI-friendly
- Include setup instructions
- Document all dependencies

### 5. Testing

Before submitting:

1. Test all commands work as documented
2. Verify error handling works
3. Check that AI can follow the instructions
4. Test with edge cases

### 6. Submitting

1. Fork this repository
2. Create your skill in `skills/your-username/skill-name/`
3. Test thoroughly
4. Submit a Pull Request

## Skill Categories

When creating skills, consider these categories:

- **Transport** - Public transit, flights, etc.
- **Weather** - Forecasts, alerts
- **Finance** - Stocks, crypto, banking
- **Utilities** - File conversion, calculations
- **APIs** - Wrappers for external services
- **Local** - Region-specific services

## Code of Conduct

- Be respectful and constructive
- Don't include harmful or malicious code
- Respect API terms of service
- Don't expose secrets or credentials
- Credit original sources

## Questions?

Open an issue if you have questions about contributing.
