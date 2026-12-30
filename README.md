# empirical-research

`empirical-research` helps you decide whether an idea is worth building. The agent runs the smallest check that can disprove the idea.

## Install

Run the [Skills CLI](https://skills.sh/docs/cli) in your project:

```sh
npx skills add edxeth/empirical-research-skill
```

## Use it

Ask your agent:

> Should we cache parsed imports by filename and modification time?

Suppose the importer reads the date format from the environment. The agent can parse the same file twice with different date formats. If the results differ, the cache key misses an input.

The agent recommends whether to adopt, adapt, or reject the idea. If the evidence is inconclusive, you get the next check instead.

## Related skills

You can use [`design-principles`](https://github.com/edxeth/design-principles-skill) and [`project-goals`](https://github.com/edxeth/project-goals-skill) separately.

[Lauren Tan's proposal](https://x.com/poteto/status/2137630422595231887) and [frankchu91's community implementation](https://github.com/frankchu91/elemental-agent-skills/blob/0f5c49a581be891b50426ff5b3d81a0001ae62b2/skills/empirical-research/SKILL.md) inspired this skill.

[Skill instructions](skills/empirical-research/SKILL.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)
