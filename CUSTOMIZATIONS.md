# CommandOS Customizations on Hermes

This fork = upstream Hermes + additive CommandOS code only.
**Rule: never edit upstream core files.** All custom code lives in:
- `plugins/memory/commandos/`   — custom multimodal memory provider (Phase 2)
- `tools/commandos_*.py`         — native integration tools (Phase 1)
- `skills/commandos/`            — briefing + accountability skills (Phase 3-4)
- `optional-mcps/`               — Google/Notion MCP manifests (Phase 1)
- `config.yaml` / `.env`         — runtime config + secrets (in /opt/data, not committed)

## Upstream baseline
- Forked from NousResearch/hermes-agent
- Pinned commit: 8a9ded5b2 (branch `main`)

## Files we have added/changed
| File | Phase | Why |
|------|-------|-----|
| CUSTOMIZATIONS.md | 0 | this log |

## Upstream sync procedure
    git fetch upstream
    git merge upstream/main      # conflicts should only touch files listed above
    # re-run the smoke test (Phase 0 Task 4) after every sync
