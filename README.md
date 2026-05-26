# ATS Playground GitHub Copilot CLI Plugin

Intelligent job opportunity assessment skills for GitHub Copilot CLI sessions. **Save 80–90% on LLM costs with local preprocessing before assessment.**

- **Fast Setup**: Install in seconds
- **Cost-Effective**: Preprocess jobs locally to reduce token usage
- **Intelligent**: Uses Claude 3.5 Sonnet with semantic chunking
- **User-Friendly**: Interactive reviews and cost transparency

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Skills](#skills)
- [Configuration](#configuration)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## 🚀 Quick Start

```bash
# 1. Install the plugin
gh copilot -- plugin install pluto-atom-4/copilot-plugin-ats-playground

# 2. Verify installation
gh copilot -- plugin list

# 3. Start using skills in a session
gh copilot

# 4. In the interactive session, use skills:
> /ats-preprocessing --help
> /ats-nlp-setup --validate
> /ats-assessment --cv cv.json
```

## ✨ Features

### 1. **NLP Setup** (`/ats-nlp-setup`)
Configure NLP models and spaCy environment for preprocessing.

```bash
> /ats-nlp-setup --model en_core_web_md --validate
```

- Installs and validates spaCy models
- Configures environment variables
- Provides model selection guidance

### 2. **Preprocessing** (`/ats-preprocessing`)
Clean and chunk job postings locally before assessment.

```bash
> /ats-preprocessing --source jobs.json --show-estimates
```

- Removes HTML and cleans text (MarkItDown)
- Segments by sentences (semantic chunking)
- Counts tokens with tiktoken
- **Estimates cost before LLM API calls**
- Shows 80–90% savings compared to raw HTML

### 3. **Assessment** (`/ats-assessment`)
Assess job matches using Claude with local preprocessing.

```bash
> /ats-assessment --cv cv.json --jobs jobs.json --min-score 75
```

- Evaluates CV-to-job fit by category
- Provides structured scoring and reasoning
- Tracks actual vs estimated costs
- Generates markdown reports

## 📦 Installation

### Prerequisites

- **GitHub Copilot CLI**: `gh copilot --version` (should be ≥1.0.0)
- **Authenticated with GitHub**: `gh auth status`
- **Python 3.11+**: For running ATS Playground commands
- **Git**: For cloning repositories

### Step 1: Install Plugin

```bash
gh copilot -- plugin install pluto-atom-4/copilot-plugin-ats-playground
```

### Step 2: Verify Installation

```bash
# List installed plugins
gh copilot -- plugin list

# Should see: ats-playground (v1.0.0)
```

### Step 3: Install ATS Playground Dependencies

The skills require the main ATS Playground repository:

```bash
# Clone the main repository
git clone https://github.com/pluto-atom-4/ats-playground.git
cd ats-playground

# Set up Python environment
uv sync
uv run python -m spacy download en_core_web_md
uv run playwright install

# Create environment file
cp .env.example .env
# Add ANTHROPIC_API_KEY to .env
```

### Step 4: Configure Plugin

The plugin automatically discovers the ATS Playground installation. To use a custom location:

```bash
# Set environment variable
export ATS_PLAYGROUND_HOME=/path/to/ats-playground
gh copilot
```

## 🎯 Usage

### Interactive Mode

Start an interactive Copilot session and use skills within it:

```bash
# Start session
gh copilot

# Use skills in the interactive prompt
> /ats-nlp-setup --validate

# Or get help for a skill
> /ats-preprocessing --help
```

### Non-Interactive Mode

Execute skills directly:

```bash
# Run a single command
gh copilot -p /ats-preprocessing --show-estimates
```

### Skill Help

Get detailed help for any skill:

```bash
> /ats-nlp-setup --help
> /ats-preprocessing --help
> /ats-assessment --help
```

## 📚 Skills Reference

### `/ats-nlp-setup`

**Purpose**: Configure NLP models for preprocessing

**Options**:
- `--model MODEL` - Model name (default: en_core_web_md)
- `--validate` - Validate model installation
- `--list-models` - Show available models

**Example**:
```bash
> /ats-nlp-setup --model en_core_web_md --validate
✅ spaCy model 'en_core_web_md' is installed and valid
```

**Output**:
- Confirmation of model installation
- Path to model files
- Available languages and components

---

### `/ats-preprocessing`

**Purpose**: Preprocess job postings with cost estimation

**Options**:
- `--source FILE` - Input JSON file with jobs
- `--show-estimates` - Display token/cost estimates
- `--interactive` - Interactive verification before assessment
- `--save-clean` - Save cleaned text to file
- `--output-dir DIR` - Output directory for cleaned files

**Example**:
```bash
> /ats-preprocessing --source jobs.json --show-estimates --interactive
Processing 10 jobs...

Job 1: Senior Software Engineer
  Clean text: 650 tokens
  Estimated cost: $0.002
  [Review?] (y/n)
```

**Output**:
- Cleaned text (HTML removed)
- Semantic chunks (sentence-based)
- Token count (tiktoken)
- Cost estimate (before LLM)
- Interactive review prompts

---

### `/ats-assessment`

**Purpose**: Assess job-to-CV match using Claude

**Options**:
- `--cv FILE` - CV file (JSON or markdown)
- `--jobs FILE` - Jobs file (JSON)
- `--min-score NUM` - Minimum match score (0-100)
- `--output-dir DIR` - Output directory for reports
- `--show-reasoning` - Show detailed reasoning
- `--track-costs` - Show actual vs estimated costs

**Example**:
```bash
> /ats-assessment --cv my-cv.json --jobs jobs.json --min-score 75
Assessing 10 jobs against CV...

Job 1: Senior Software Engineer @ Google
  Overall match: 85/100
  Technical skills: 90/100
  Seniority: 80/100
  Location: 75/100
  
  Cost: $0.002 (estimated: $0.002) ✅
```

**Output**:
- CSV with scores and metadata
- Markdown report with reasoning
- Cost tracking (actual vs estimated)

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in your ATS Playground directory:

```bash
# Required
ANTHROPIC_API_KEY=sk-ant-...           # Claude API key

# Optional (with defaults)
SPACY_MODEL=en_core_web_md             # NLP model
DATABASE_PATH=data/ats_playground.db   # SQLite location
LOG_LEVEL=INFO                         # Logging level
PLAYWRIGHT_HEADLESS=true               # Browser automation
```

### Custom Skill Configuration

Create `.copilot-plugin-config.json` in your home directory:

```json
{
  "ats-playground-home": "/path/to/ats-playground",
  "auto-confirm-preprocessing": false,
  "max-cost-per-run": 0.10,
  "token-estimate-multiplier": 1.1
}
```

## 💡 Examples

### Example 1: Preprocess and Estimate

```bash
# Create sample jobs file
cat > jobs.json << 'EOF'
[
  {
    "id": "job-1",
    "title": "Senior Software Engineer",
    "company": "Google",
    "html": "<h1>Senior Software Engineer</h1><p>10+ years experience...</p>"
  }
]
EOF

# Run preprocessing with cost estimates
> /ats-preprocessing --source jobs.json --show-estimates
Processing 1 job...

Job 1: Senior Software Engineer
  Raw HTML: 6,000 tokens
  Clean text: 650 tokens
  Estimated cost: $0.002

💾 Savings: 89% (vs raw HTML)
```

### Example 2: Assess Jobs with CV Match

```bash
# Create CV file
cat > cv.json << 'EOF'
{
  "name": "Jane Doe",
  "title": "Software Engineer",
  "experience": "8 years",
  "skills": ["Python", "JavaScript", "AWS", "Docker"]
}
EOF

# Assess jobs
> /ats-assessment --cv cv.json --jobs jobs.json --min-score 70
Assessing 10 jobs...

Job 1: Senior Software Engineer @ Google
  Overall match: 85/100
  Technical skills: 90/100 (Python, AWS match)
  Seniority: 80/100 (8 years vs 10+ required)
  Location: 70/100 (NYC available)

  Recommendation: ✅ Good fit, apply now

Report saved to: assessments/report-20260526.md
```

### Example 3: Interactive Review Before Assessment

```bash
# Review and confirm before expensive API calls
> /ats-preprocessing --interactive
Processing 5 jobs...

Job 1: Senior Software Engineer
  Title: Senior Software Engineer
  Company: Google
  Extracted text: 650 tokens
  Estimated cost: $0.002

  Review this job? (y/n/e)
  > y

Job 2: ...
```

## 🔧 Troubleshooting

### Plugin Not Found

**Problem**: `gh copilot -- plugin install` fails

**Solution**:
```bash
# Verify GitHub Copilot CLI is installed
gh copilot --version

# Check authentication
gh auth status

# Update GitHub CLI
gh upgrade
```

### Model Not Found

**Problem**: `Error: spaCy model 'en_core_web_md' not found`

**Solution**:
```bash
> /ats-nlp-setup --model en_core_web_md

# Or install manually
python -m spacy download en_core_web_md
```

### ANTHROPIC_API_KEY Not Set

**Problem**: `Error: ANTHROPIC_API_KEY not configured`

**Solution**:
```bash
# Add to .env
echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env

# Or export in shell
export ANTHROPIC_API_KEY=sk-ant-...
```

### Cost Estimate Too High

**Problem**: Token count is higher than expected

**Solution**:
The estimate includes prompt overhead (system message, formatting, etc.). Actual costs shown after assessment.

### Plugin Installation Fails

**Problem**: `Error: Failed to install plugin`

**Solution**:
```bash
# Check GitHub CLI version (need ≥2.20.0)
gh --version

# Try installing from branch
gh copilot -- plugin install pluto-atom-4/copilot-plugin-ats-playground@main

# Check permissions
gh auth status --scopes
```

### Skill Not Found in Session

**Problem**: `/ats-preprocessing --help` shows "unknown command"

**Solution**:
```bash
# Verify plugin installed
gh copilot -- plugin list

# Restart session
exit
gh copilot

# Check plugin manifest
cat ~/.copilot/plugins/ats-playground/plugin.json
```

## 📖 Documentation

- **ATS Playground Main Repository**: https://github.com/pluto-atom-4/ats-playground
- **CLAUDE.md**: Detailed developer guide
- **CONTRIBUTING.md**: Contribution guidelines
- **docs/PREPROCESS.md**: Technical preprocessing details
- **docs/ASSESS.md**: Assessment algorithm documentation

## 🤝 Contributing

Contributions welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

## 🙋 Support

- **Issues**: [GitHub Issues](https://github.com/pluto-atom-4/copilot-plugin-ats-playground/issues)
- **Discussions**: [GitHub Discussions](https://github.com/pluto-atom-4/copilot-plugin-ats-playground/discussions)
- **Main Repository**: https://github.com/pluto-atom-4/ats-playground

---

**Made with ❤️ for intelligent job assessment automation**
