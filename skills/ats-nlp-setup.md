# Skill: ats-nlp-setup

Configure NLP models and spaCy environment for preprocessing.

## Description

This skill handles the setup and validation of NLP models needed for the preprocessing pipeline. It ensures spaCy models are installed, configured, and validated before processing job postings.

## Usage

```bash
/ats-nlp-setup [--model MODEL] [--validate] [--list-models] [--reset]
```

## Options

| Option | Description | Default |
|--------|-------------|---------|
| `--model MODEL` | spaCy model to use | en_core_web_md |
| `--validate` | Validate installed model | false |
| `--list-models` | Show available models | false |
| `--reset` | Reset to default configuration | false |

## Input Format

No input required. This skill operates on the local environment.

## Output Format

```
✅ spaCy model 'en_core_web_md' is installed and valid
  Path: /usr/local/lib/python3.11/site-packages/en_core_web_md
  Languages: English
  Components: tok2vec, morphologizer, parser, ner, attribute_ruler, lemmatizer
```

## Configuration Options

### Model Selection

Available spaCy models:
- `en_core_web_sm` - Small model (~40MB), fastest
- `en_core_web_md` - Medium model (~40MB), recommended
- `en_core_web_lg` - Large model (~740MB), best accuracy

### Environment Variables

```bash
export SPACY_MODEL=en_core_web_md
export SPACY_DISABLE_TEA_CUP=1  # Disable tea cup emoji logging
```

## Examples

### Validate Default Model

```bash
> /ats-nlp-setup --validate
✅ spaCy model 'en_core_web_md' is installed and valid
```

### Use a Different Model

```bash
> /ats-nlp-setup --model en_core_web_lg --validate
Installing en_core_web_lg...
✅ Model installed successfully
```

### List Available Models

```bash
> /ats-nlp-setup --list-models
Available spaCy models:
  - en_core_web_sm (40MB) - Fastest
  - en_core_web_md (40MB) - Recommended ✓
  - en_core_web_lg (740MB) - Best accuracy
```

## Troubleshooting

### Model Not Found

**Problem**: `Error: spaCy model 'en_core_web_md' not found`

**Solution**:
```bash
python -m spacy download en_core_web_md
# Or use this skill:
> /ats-nlp-setup --validate
# (Will auto-install if missing)
```

### Installation Fails

**Problem**: `Error: Failed to download model`

**Solution**:
```bash
# Check internet connection
ping raw.githubusercontent.com

# Try manual installation
python -m spacy download en_core_web_md --direct

# Or use alternative model
> /ats-nlp-setup --model en_core_web_sm
```

### Model Size Too Large

**Problem**: `Error: Not enough disk space`

**Solution**:
Use a smaller model:
```bash
> /ats-nlp-setup --model en_core_web_sm --validate
```

## Related Skills

- `ats-preprocessing` - Uses the NLP model for chunking
- `ats-assessment` - Depends on preprocessing

## More Information

- [spaCy Models Docs](https://spacy.io/models)
- [ATS Playground Preprocessing](../../../docs/PREPROCESS.md)
