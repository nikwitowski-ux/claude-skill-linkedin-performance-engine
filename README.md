# linkedin-performance-engine

A Claude Code skill that turns LinkedIn posting into a feedback loop. Logs every post's metrics, finds what's actually working, and updates the playbook the [`linkedin-ghostwriter`](https://github.com/nikwitowski-ux/claude-skill-linkedin-ghostwriter) skill pulls from.

## What it does

Five components, one loop:

1. **Data store** (`data/data_store.csv`) — append-only row per post: hook type, structure, topic, format, engagement.
2. **Pattern engine** (`data/pattern_analysis.md`) — recomputes what's working across hook × topic × format dimensions.
3. **Active rules** (`data/active_rules.md`) — the current data-backed playbook the ghostwriter reads before drafting.
4. **Inspiration hooks** (`data/inspiration_hooks.md`) — a curated bank of proven hook angles.
5. **Evolution log** (`data/evolution_log.md`) — append-only record of every rule change and why.

## Why it exists

Voice without data is guessing. Data without voice is generic. This skill is the data half — the ghostwriter handles voice, this handles "based on what's actually worked, what should we write next?"

## Install

```bash
git clone https://github.com/nikwitowski-ux/claude-skill-linkedin-performance-engine ~/.claude/skills/linkedin-performance-engine
```

The `data/` directory ships empty / template-only. Start logging your own posts and the engine learns from there. Pairs with [`linkedin-ghostwriter`](https://github.com/nikwitowski-ux/claude-skill-linkedin-ghostwriter).

## Trigger phrases

The skill activates when you say things like:
- "Log this post: [text + metrics]"
- "What's working on LinkedIn lately?"
- "Update the playbook"
- "Give me a hook idea"
- "Have we tried X before?"

## License

MIT — see [LICENSE](LICENSE).
