# yt-brief

Get AI-powered summaries of YouTube videos from your terminal.

## Installation

```bash
pip install yt-brief
```

## Requirements

Set at least one of the following environment variables:

```bash
export OPENAI_API_KEY=your-key-here
# or
export ANTHROPIC_API_KEY=your-key-here
```

## Usage

```bash
# Summarize a video (uses OpenAI by default)
yt-brief "https://youtube.com/watch?v=..."

# Use Anthropic instead
yt-brief "https://youtube.com/watch?v=..." --provider anthropic

# Save the summary to a file
yt-brief "https://youtube.com/watch?v=..." --output summary.md
```

## Output Format

The summary is returned as Markdown:

```markdown
# Video Title
**Duration:** 12 min

## Key Points
- ...

## Summary
...
```
