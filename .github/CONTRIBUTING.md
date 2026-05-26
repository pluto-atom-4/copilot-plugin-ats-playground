# Contributing to ATS Playground GitHub Copilot CLI Plugin

Thanks for your interest in contributing! This document provides guidelines for contributing to the plugin.

## Code of Conduct

Be respectful, inclusive, and constructive in all interactions.

## Getting Started

### Prerequisites

- GitHub Copilot CLI (≥1.0.0)
- Python 3.11+
- Git

### Setup Development Environment

```bash
# Clone this repository
git clone https://github.com/pluto-atom-4/copilot-plugin-ats-playground.git
cd copilot-plugin-ats-playground

# Clone the main ATS Playground repository
git clone https://github.com/pluto-atom-4/ats-playground.git ../ats-playground

# Set up development environment
cd ../ats-playground
uv sync
uv run python -m spacy download en_core_web_md
cp .env.example .env
# Add ANTHROPIC_API_KEY to .env
```

## Making Changes

### 1. Create a Feature Branch

```bash
git checkout -b feat/your-feature-name
```

### 2. Make Your Changes

- Update `plugin.json` if adding/modifying skills
- Update skill markdown files in `skills/`
- Update README.md if adding new features
- Add examples in `examples/` if relevant

### 3. Test Your Changes

```bash
# Test plugin installation
gh copilot -- plugin install ./

# Start a session and test skills
gh copilot

# In the session:
> /ats-nlp-setup --help
> /ats-preprocessing --help
> /ats-assessment --help
```

### 4. Commit and Push

```bash
git add .
git commit -m "feat: Add new feature description"
git push origin feat/your-feature-name
```

### 5. Create a Pull Request

- Provide a clear description of your changes
- Reference related issues (e.g., "Fixes #13")
- Include examples or screenshots if applicable

## File Structure

```
copilot-plugin-ats-playground/
├── plugin.json              # Plugin manifest
├── README.md                # Main documentation
├── .gitignore               # Git ignore file
├── LICENSE                  # MIT License
├── skills/
│   ├── ats-nlp-setup.md
│   ├── ats-preprocessing.md
│   ├── ats-assessment.md
│   └── resources/           # Supporting documents
│       ├── nlp-setup-template.md
│       ├── preprocessing-guide.md
│       └── assessment-examples.md
├── examples/
│   ├── interactive-mode.md
│   ├── non-interactive-mode.md
│   └── workflow-examples.md
└── .github/
    └── CONTRIBUTING.md      # This file
```

## Documentation Standards

When writing skill documentation (`.md` files), follow this structure:

```markdown
# Skill: skill-name

One-line description.

## Description
Detailed explanation of what the skill does.

## Usage
Usage examples with options.

## Options
Table of available options.

## Input Format
Example input format with explanation.

## Output Format
Example output with explanation.

## Configuration Options
Environment variables and settings.

## Examples
Real-world usage examples.

## Troubleshooting
Common issues and solutions.

## Related Skills
Links to related skills.

## More Information
Links to detailed documentation.
```

## Git Commit Messages

Follow conventional commits format:

```
feat: Add new skill for X
fix: Correct behavior in Y
docs: Update README with examples
style: Format code to match standards
test: Add tests for feature X
chore: Update dependencies
```

## Code Quality

- Keep documentation clear and concise
- Include examples for all features
- Test changes locally before pushing
- Update related documentation

## Testing Your Plugin

```bash
# Test plugin install
gh copilot -- plugin install ./

# Verify installation
gh copilot -- plugin list

# Test in interactive mode
gh copilot

# Inside the session:
> /skill-name --help
```

## Reporting Issues

When reporting issues, include:

- Plugin version
- GitHub Copilot CLI version
- Python version
- Operating system
- Steps to reproduce
- Expected vs actual behavior

## Questions?

- Open a discussion: [GitHub Discussions](https://github.com/pluto-atom-4/copilot-plugin-ats-playground/discussions)
- Check existing issues: [GitHub Issues](https://github.com/pluto-atom-4/copilot-plugin-ats-playground/issues)
- Main repo: [ATS Playground](https://github.com/pluto-atom-4/ats-playground)

Thank you for contributing! 🎉
