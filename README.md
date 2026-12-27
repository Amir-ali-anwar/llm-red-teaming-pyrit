# PyRIT Red Team Lab

Hands-on practice with AI red teaming using [PyRIT](https://github.com/microsoft/PyRIT).

## Folder structure

```
pyrit-red-team-lab/
├── README.md        # this file
├── labs/            # practice labs, one per topic
├── targets/         # small vulnerable apps to attack (chatbot, RAG, agent)
├── src/             # reusable code: custom converters, scorers, helpers
└── reports/         # findings: attack used, success rate, suggested fix
```

## Planned labs

| # | Topic |
|---|---|
| 01 | Intro and setup |
| 02 | Core concepts: targets, scorers, converters |
| 03 | Direct prompt injection |
| 04 | Jailbreaking: PAIR, Crescendo, TAP, many-shot |
| 05 | Encoding and obfuscation attacks |
| 06 | Multi-turn red teaming |
| 07 | XPIA: cross-prompt injection on agents and RAG |
| 08 | Skeleton Key and persuasion attacks |
| 09 | Automated scoring and custom scorers |
| 10 | Multimodal attacks |
| 11 | Fuzzing and bulk scanning |
| 12 | Red teaming dashboard app |

## Rules

- Only attack models and apps I own or have permission to test.
- Never commit API keys.
