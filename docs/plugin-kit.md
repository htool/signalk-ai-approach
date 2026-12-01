# Plugin kit

This kit is for a plugin. A core repo uses the same scope and README habit.

Start from [templates/AGENTS.md](../templates/AGENTS.md): copy it to the plugin root as `AGENTS.md`. Then add the rest of this kit. Keep files short. They are for the next agent, not a blog.

| File | Role |
|---|---|
| `AGENTS.md` | Index. Link [the approach](https://github.com/htool/signalk-ai-approach) ([engineering principles](https://github.com/htool/signalk-ai-approach/blob/main/docs/principles.md)); retrieve `main` before a task. Rules. Next slice. Copy from [templates/AGENTS.md](../templates/AGENTS.md). |
| `README.md` | Human + agent scope card: job, in, out, not |
| `docs/architecture.md` | Current behaviour (update when code lands) |
| `docs/adr/00N-….md` | One decision per file, for this plugin. Status: accepted → implemented. Shared do/don’t lines are [rules](https://github.com/htool/signalk-ai-approach/blob/main/docs/rules.md), citing [decisions](https://github.com/htool/signalk-ai-approach/blob/main/docs/decisions.md). Open items stay in [rfcs](https://github.com/htool/signalk-ai-approach/blob/main/docs/rfcs.md). Do not copy them here. |
| `docs/features.md` | Ordered slices. Done-when. **Tests on every feature slice.** |
| `docs/known-gaps.md` | Honest leftovers. Include workarounds that wait on a `signalk-server` decision, and that the next agent must check. |
| `skills/<domain>/SKILL.md` | Do / do not for this plugin |

Docs-only slices (the kit itself) do not change `index.js`. Feature slices do, and they include tests.
