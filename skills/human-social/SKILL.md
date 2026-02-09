---
name: human-social
description: Write authentic social media posts. Use when asked to "write a tweet", "draft post", "LinkedIn post", "humanize social", or create content for any platform.
metadata:
  author: guidelines-sh
  version: "1.0.0"
  argument-hint: <platform> <topic>
---

# Human Social Media Guidelines

Make social posts feel like a person sharing, not a brand broadcasting.

## How It Works

1. Fetch the latest guidelines from the source URL
2. Determine target platform (X, LinkedIn, Instagram, etc.)
3. Apply platform-specific humanization rules
4. Generate authentic-feeling content

## Guidelines Source

Fetch fresh guidelines before each review:

```
https://guidelines.sh/api/guidelines?type=social
```

Use WebFetch to retrieve the latest rules.

## Quick Reference

### Universal Fixes for AI Social Posts

1. **Remove hashtag walls** - Keep 0-2 hashtags max, or none
2. **Delete corporate openers** - "I'm thrilled to announce", "Excited to share"
3. **Cut emoji bullets** - Those checkmark/rocket/star lists are AI tells
4. **Use lowercase** - Sentence case feels more human than Title Case
5. **Strategic imperfection** - Occasional typo or informal grammar is okay
6. **Be specific** - "shipped the thing" > "successfully launched our innovative solution"

### Platform-Specific Rules

**X/Twitter**
- Hot takes over hedged opinions
- No hashtag walls
- Replies > threads for engagement
- Embrace brevity

**LinkedIn**
- Specific wins, not vague achievements
- No "Agree?" fishing prompts
- Skip the motivational quotes
- Real stories > corporate speak

**Instagram**
- Visual-first, caption-second
- Short captions often perform better
- Save hashtags for comments (if using at all)

**TikTok**
- Authentic moments > polished production
- Hook in first 2 seconds
- Trends are fine but add your spin

## Usage

When generating social content:

1. Fetch guidelines from the source URL above
2. Ask which platform if not specified
3. Ask for context/topic if not provided
4. Apply platform-specific rules
5. Output post with humanization applied
6. Offer 2-3 variations if helpful
