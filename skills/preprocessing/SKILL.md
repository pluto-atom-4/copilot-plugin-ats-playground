# Skill: ats-preprocessing

Preprocess job postings with MarkItDown, spaCy, and token counting for cost estimation.

## Description

This skill cleans job posting HTML, segments text semantically, and counts tokens to estimate LLM costs **before** making expensive API calls. Saves 80–90% on LLM costs compared to sending raw HTML.

## Usage

```bash
/ats-preprocessing [--source FILE] [--show-estimates] [--interactive] [--save-clean] [--output-dir DIR]
```

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `--source FILE` | Input JSON file with job postings | jobs.json |
| `--show-estimates` | Display token counts and cost estimates | false |
| `--interactive` | Prompt for review before processing | false |
| `--save-clean` | Save cleaned text to files | false |
| `--output-dir DIR` | Output directory for cleaned files | ./cleaned |

## Input Format

JSON file with job postings:

```json
[
  {
    "id": "job-1",
    "company": "Google",
    "title": "Senior Software Engineer",
    "html": "<h1>Senior Software Engineer</h1><p>10+ years experience...</p>",
    "url": "https://google.com/careers/..."
  }
]
```

## Output Format

```
✅ Preprocessing Summary
═══════════════════════════════════════════════════════════════

Job 1: Senior Software Engineer @ Google
  Status: ✅ Processed
  Raw HTML: 6,000 tokens
  Clean text: 650 tokens
  Chunks: 3 semantic chunks
  Estimated cost: $0.002
  
  Chunks:
    1. "Senior Software Engineer position... Requires 10+ years"
    2. "Technical skills: Python, Go, C++, Java"
    3. "Benefits: Health insurance, 401k, stock options"

═══════════════════════════════════════════════════════════════
Summary:
  Total jobs: 10
  Processed: 10
  Skipped: 0
  Total tokens: 6,500
  Estimated cost: $0.02
  
  💾 Savings vs raw HTML: 89% ($0.18 saved per 100 jobs)
```

## Configuration Options

### Chunking Strategy

By default, text is split at sentence boundaries (semantic chunking):

- **Advantages**: Preserves meaning, respects context
- **Chunk size**: 100–600 tokens (varies)
- **Example**: "Requires 5+ years MES. Must know Wonderware." stays together

### Cost Estimation

Token count uses tiktoken (OpenAI's tokenizer):

```
Cost = tokens × $0.003 / 1,000,000
Example: 650 tokens × $0.000003 = $0.00195 ≈ $0.002
```

## Examples

### Basic Preprocessing with Cost Estimates

```bash
> /ats-preprocessing --source jobs.json --show-estimates
Processing 5 jobs...

Job 1: Senior Software Engineer @ Google
  Clean text: 650 tokens
  Estimated cost: $0.002

Job 2: ML Engineer @ Meta
  Clean text: 720 tokens
  Estimated cost: $0.002

Summary:
  Total tokens: 3,400
  Estimated cost: $0.01
  Savings: 89% vs raw HTML
```

### Interactive Review Before Processing

```bash
> /ats-preprocessing --interactive
Job 1: Senior Software Engineer @ Google
  Raw HTML: 6,000 tokens
  Clean text: 650 tokens
  Estimated cost: $0.002
  
  Review? (y/n/e to edit)
  > y

Job 2: ...
```

### Save Cleaned Text

```bash
> /ats-preprocessing --save-clean --output-dir cleaned/
Saving cleaned text files...

✅ Job 1 saved: cleaned/job-1-senior-software-engineer.md
✅ Job 2 saved: cleaned/job-2-ml-engineer.md
```

## Preprocessing Steps

1. **HTML Cleaning** (MarkItDown)
   - Remove tags, scripts, styles
   - Extract semantic content
   - Preserve structure

2. **Text Normalization** (spaCy)
   - Tokenization
   - Sentence segmentation
   - Entity recognition

3. **Semantic Chunking**
   - Split at sentence boundaries
   - Preserve context and meaning
   - Create chunks of ~400 tokens

4. **Token Counting** (tiktoken)
   - Count tokens in each chunk
   - Estimate LLM cost
   - Track actual vs estimated after assessment

## Troubleshooting

### Input File Not Found

**Problem**: `Error: jobs.json not found`

**Solution**:
```bash
> /ats-preprocessing --source /path/to/jobs.json
# Or create sample file:
# echo '[{"id":"1", "title":"Job", "html":"..."}]' > jobs.json
```

### Invalid JSON Format

**Problem**: `Error: Invalid JSON in jobs.json`

**Solution**:
Ensure JSON has required fields:
```json
[
  {
    "id": "job-1",
    "title": "Job Title",
    "html": "<h1>Job Title</h1>..."
  }
]
```

### Token Count Higher Than Expected

**Problem**: Token estimate seems too high

**Solution**:
This is normal. Estimates include:
- Prompt overhead (system message, instructions)
- Special tokens for formatting
- Actual tokens from Claude may differ slightly
- Differences tracked in cost_tracking after assessment

### Preprocessing Stalls

**Problem**: Processing takes very long

**Solution**:
- Reduce number of jobs
- Use smaller spaCy model: `/ats-nlp-setup --model en_core_web_sm`
- Check available disk/memory

## Best Practices

✅ **DO**:
- Always preprocess before assessment (saves money)
- Use `--show-estimates` to verify costs upfront
- Use `--interactive` to review quality
- Save cleaned text for future reference

❌ **DON'T**:
- Send raw HTML to Claude (expensive)
- Skip preprocessing (wastes 90% of cost)
- Process without estimates (no cost control)

## Related Skills

- `ats-nlp-setup` - Setup NLP models used for preprocessing
- `ats-assessment` - Uses preprocessed chunks for evaluation

## More Information

- [Token Counting Guide](resources/preprocessing-guide.md)
- [Cost Estimation Math](../../../docs/PREPROCESS.md)
- [ATS Playground Architecture](../../../docs/ARCHITECTURE.md)
