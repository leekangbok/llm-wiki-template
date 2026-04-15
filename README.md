# LLM Wiki Template

## Overview

This project turns raw documents into structured knowledge using LLMs.

## Structure

* raw/: source documents (never modify)
* wiki/: generated knowledge
* schema/: rules for LLM behavior
* prompts/: automation prompts
* scripts/: execution scripts

## Usage

### 1. Add documents

```
cp your-file.md raw/
```

### 2. Build wiki

```
bash scripts/build.sh
```

### 3. Ask questions (optional)

```
codex ask "your question"
```

## Principles

* raw is source of truth
* wiki is disposable and regeneratable
* schema controls quality
