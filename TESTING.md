# Testing and known limits

Tests of Pathfinder run in October 2026. The users were simulated by AI models, so these results show whether the prompt holds together. They don't show whether it serves real people.

## Round 1: can people finish?

Fourteen simulated conversations (12 personas and 2 variants, from a high school student to a genealogist to a clinical pharmacist) went through an earlier version of the prompt. All 14 reached a finished build.

The rules about honesty mostly held with larger models and broke down with the smallest one tested, which often claimed to have verified things it hadn't.

## Round 2: full version against lean version

Five personas each used the full prompt once and the shorter "lean" prompt once. The lean version is the one published here.

| | Full | Lean |
|---|---|---|
| Design requirements met (average, 25-item checklist) | 0.85 | 0.89 |
| Claimed checks that never happened | 2 | 0 |
| Works cited from memory | 1 | 3 |
| Sources named without being found or flagged | 12 | 12 |
| Average assistant words per conversation | 5,587 | 5,108 |

## Do the finished assistants find what they should?

Each persona had a hidden list of works a good search ought to find. The ten finished assistants then searched without seeing the lists.

| | Full | Lean |
|---|---|---|
| Hidden works kept | 14 of 45 | 14 of 45 |
| Hidden works that turned up at all, kept or not | 25 of 45 | 24 of 45 |

The checks found no invented works in any of the ten bibliographies. Each assistant had a small search budget. Many works appeared in the results but were dropped because the assistant never opened them.

## How far to trust this

- Each persona ran once per version, so only large differences mean anything.
- One model family played every part: user, assistant and checker.
- The comparison used a large model only. Smaller, free and local models may do worse.

## What comes next

1. Keep promising results the assistant didn't open, listed as leads.
2. Add a separate search for a field's standard works.
3. Search each essential type of source once before repeating any.
4. Test with real people.
5. Test on smaller models that people can run for free or on their own computers.
