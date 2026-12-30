# empirical-research

`empirical-research` helps you decide whether an idea is worth building. The agent runs the smallest check that can disprove the idea.

## Install

Run the [Skills CLI](https://skills.sh/docs/cli) in your project:

```sh
npx skills add edxeth/empirical-research-skill
```

## Use it

Try one of these prompts:

- "Would opening the copy of a note already on my phone let me type sooner? Try it on a slow connection. Check what happens if I just edited the note on my laptop."
- "Should we build guest checkout? Check where shoppers leave today. If they usually leave before we ask them to sign in, what should we investigate instead?"
- "Is a second AI review worth paying for? Try it on a few past changes with known bugs. Hide the fixes and show me what the second reviewer caught that the first missed."

The agent recommends whether to adopt, adapt, or reject the idea. If the evidence is inconclusive, you get the next check instead.

## Related skills

You can use [`design-principles`](https://github.com/edxeth/design-principles-skill) and [`project-goals`](https://github.com/edxeth/project-goals-skill) separately.

[Lauren Tan's proposal](https://x.com/poteto/status/2137630422595231887) and [frankchu91's community implementation](https://github.com/frankchu91/elemental-agent-skills/blob/0f5c49a581be891b50426ff5b3d81a0001ae62b2/skills/empirical-research/SKILL.md) inspired this skill.

[Skill instructions](skills/empirical-research/SKILL.md) · [MIT license](LICENSE) · [Changelog](CHANGELOG.md)
