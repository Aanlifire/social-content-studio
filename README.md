# Social Content Studio

A public Codex skill for turning fragmented creator notes into review-ready social media drafts.
This skill is also included in the full suite: https://github.com/Aanlifire/social-media-automation-skills

## What This Skill Does

`social-content-studio` is designed for creators who already have raw material such as notes, transcripts, chats, or half-finished drafts, but need help turning those materials into publishable content.

The skill focuses on:
- clarifying unclear ideas through multi-turn discussion
- structuring scattered thoughts into a usable argument skeleton
- exploring possible solution paths after a judgment becomes clear
- rewriting content back into the author's own voice
- packaging content into review-ready social drafts for common Chinese social platforms

It is intentionally not a generic "write an article from scratch" skill.

## Repo Layout

- `social-content-studio/`
  The actual skill folder.
- `social-content-studio/SKILL.md`
  Main skill definition.
- `social-content-studio/agents/openai.yaml`
  UI metadata.
- `social-content-studio/references/`
  Supporting workflow references, templates, and examples.

## Typical Use Cases

- "Help me think through this note before writing."
- "Turn these fragmented thoughts into a clean argument skeleton."
- "Push this judgment one step further and discuss possible solutions."
- "Rewrite this so it sounds more like me."
- "Package this into review-ready drafts for WeChat and Xiaohongshu."

## Included Workflow Stages

1. Clarify the idea
2. Structure the argument
3. Explore solution paths if needed
4. Rewrite in the author's voice
5. Package into platform-ready drafts

## License

MIT

## Skill Path

If a tool or installer asks for the skill path inside this repository, use:

```text
social-content-studio/
```
