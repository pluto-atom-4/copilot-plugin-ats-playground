# Skill: ats-assessment

Assess job matches using Claude 3.5 Sonnet with local preprocessing (80–90% cost savings).

## Description

This skill evaluates how well jobs match a candidate's CV using Claude, with cost-aware preprocessing. Each job is scored across categories (technical skills, seniority, location, recommendations) with detailed reasoning.

## Usage

```bash
/ats-assessment [--cv FILE] [--jobs FILE] [--min-score NUM] [--output-dir DIR] [--show-reasoning]
```

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `--cv FILE` | CV file (JSON or markdown) | cv.json |
| `--jobs FILE` | Jobs file (JSON) | jobs.json |
| `--min-score NUM` | Minimum match score (0-100) | 0 |
| `--output-dir DIR` | Output directory for reports | ./assessments |
| `--show-reasoning` | Show detailed scoring reasoning | false |
| `--track-costs` | Show actual vs estimated costs | false |

## Input Format

### CV File

```json
{
  "name": "Jane Doe",
  "title": "Software Engineer",
  "experience": "8 years in cloud infrastructure",
  "skills": ["Python", "Go", "AWS", "Kubernetes", "Docker"],
  "education": "BS Computer Science",
  "location": "San Francisco, CA",
  "preferences": {
    "min_salary": 150000,
    "remote": "hybrid",
    "relocation": false
  }
}
```

### Jobs File

```json
[
  {
    "id": "job-1",
    "company": "Google",
    "title": "Senior Software Engineer - Infrastructure",
    "location": "Mountain View, CA",
    "html": "<h1>Senior Software Engineer...</h1>"
  }
]
```

## Output Format

```
✅ Assessment Summary
═══════════════════════════════════════════════════════════════

CV: Jane Doe (Software Engineer, 8 years)
Jobs assessed: 10
Average match: 78/100

Job 1: Senior Software Engineer @ Google
  ├─ Overall match: 85/100 ✅ GOOD FIT
  ├─ Technical skills: 90/100 (Python, Go, AWS match)
  ├─ Seniority: 80/100 (8 years vs 10+ required)
  ├─ Location: 75/100 (Relocation not preferred)
  ├─ Compensation: 85/100
  │
  ├─ Reasoning:
  │   Your Python and AWS expertise align well with the
  │   infrastructure focus. Seniority slightly below
  │   preferred but experience is strong.
  │
  └─ Recommendation: ✅ APPLY NOW - Good fit

Job 2: ML Engineer @ Meta
  ├─ Overall match: 62/100 ⚠️  MODERATE FIT
  ├─ Technical skills: 55/100 (Missing TensorFlow, PyTorch)
  ├─ Seniority: 75/100
  ├─ Location: 65/100
  ├─ Compensation: 70/100
  │
  └─ Recommendation: ⚠️  APPLY IF INTERESTED - Consider learning ML

Cost Tracking:
  Estimated: $0.02 (10 jobs × 650 tokens avg)
  Actual: $0.021
  Difference: +5% (within expectations)

═══════════════════════════════════════════════════════════════

Report saved to: assessments/assessment-20260526.md
CSV export: assessments/assessment-20260526.csv
```

## Scoring Categories

### Technical Skills (0-100)

Evaluates how well your technical background matches the role.

- 90-100: Expert match (all key skills present)
- 75-89: Good match (most skills present)
- 60-74: Moderate match (some skills present, others learnable)
- 0-59: Poor match (few relevant skills)

### Seniority (0-100)

Evaluates experience level match.

- 90-100: Exceeds requirements
- 75-89: Meets requirements well
- 60-74: Close to requirements (slightly below/above)
- 0-59: Significant mismatch

### Location (0-100)

Evaluates location compatibility.

- 100: Exact match (same city)
- 75-99: Compatible (same region)
- 50-74: Possible (different region, relocation possible)
- 0-49: Difficult (far away, relocation not preferred)

### Compensation (0-100)

Evaluates salary alignment (if provided).

- 90-100: Exceeds expectations
- 75-89: Meets expectations
- 60-74: Below target but acceptable
- 0-59: Below minimum acceptable

## Examples

### Basic Assessment

```bash
> /ats-assessment --cv cv.json --jobs jobs.json
Assessing 10 jobs...

Job 1: Senior Software Engineer @ Google
  Overall match: 85/100
  Recommendation: ✅ APPLY NOW

Job 2: ML Engineer @ Meta
  Overall match: 62/100
  Recommendation: ⚠️  APPLY IF INTERESTED

Report saved: assessments/assessment-20260526.md
```

### Filter by Score and Show Reasoning

```bash
> /ats-assessment --min-score 75 --show-reasoning
Assessing 10 jobs (min score: 75)...

Job 1: Senior Software Engineer @ Google
  Overall: 85/100
  
  Reasoning:
  Your 8 years of Python/AWS experience directly matches
  the infrastructure focus. You're slightly below the
  10+ years preferred, but your cloud expertise is strong.
```

### Track Cost Accuracy

```bash
> /ats-assessment --track-costs
Assessing 10 jobs...

Cost Tracking:
  Job 1: Estimated $0.002, Actual $0.0021 (✅ 5% variance)
  Job 2: Estimated $0.002, Actual $0.0019 (✅ 5% variance)
  ...
  Total: Estimated $0.02, Actual $0.021 (✅ Average variance: 3%)
```

## Preprocessing & Cost Savings

Assessment automatically preprocesses jobs:

1. Cleans HTML → plain text
2. Chunks by sentences (semantic)
3. Counts tokens with tiktoken
4. Sends only clean chunks to Claude

**Cost Impact**:
- Raw HTML: ~6,000 tokens per job = $0.018/100 jobs
- Preprocessed: ~650 tokens per job = $0.002/100 jobs
- **Savings: 89%** 🎯

## Configuration Options

### Claude API Configuration

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export ANTHROPIC_MODEL=claude-3-5-sonnet-20241022
```

### Rate Limiting

Assessment respects Claude's rate limits:
- ~10 requests per minute
- ~50,000 tokens per minute
- Automatic exponential backoff on rate limits

### Output Format

Supports multiple output formats:
- `markdown` - Readable report with formatting
- `csv` - Spreadsheet-ready format
- `json` - Machine-readable format

## Troubleshooting

### API Key Not Set

**Problem**: `Error: ANTHROPIC_API_KEY not set`

**Solution**:
```bash
export ANTHROPIC_API_KEY=sk-ant-...
# Or add to .env:
echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env
```

### Rate Limited

**Problem**: `Error: Rate limited, max 10 RPM`

**Solution**:
- Wait a minute between requests
- Skill handles retries automatically
- Check token usage with `--track-costs`

### High Actual Costs vs Estimated

**Problem**: Actual cost is much higher than estimated

**Solution**:
This might indicate:
- Large prompt overhead
- Special tokens for formatting
- Claude returning longer reasoning
- Use preprocessing with `--show-estimates` to validate

### Assessment Skips Jobs

**Problem**: `Skipped 3 jobs (not confirmed)`

**Solution**:
Assessment only processes "confirmed" jobs by default.
To include unconfirmed jobs:
```bash
> /ats-assessment --include-unconfirmed
```

## Best Practices

✅ **DO**:
- Preprocess with `ats-preprocessing --show-estimates` first
- Review cost estimates before running assessment
- Use `--min-score` to focus on best matches
- Save reasoning with `--show-reasoning` for reference

❌ **DON'T**:
- Skip preprocessing (wastes money)
- Assess without cost estimates
- Process unreviewed jobs (quality issues)
- Ignore rate limits (causes failures)

## Related Skills

- `ats-nlp-setup` - Setup NLP models for preprocessing
- `ats-preprocessing` - Preprocess jobs before assessment

## More Information

- [Assessment Algorithm](../../../docs/ASSESS.md)
- [Cost Optimization](../../../docs/PREPROCESS.md)
- [ATS Playground Architecture](../../../docs/ARCHITECTURE.md)
