# Helms AI数字员工工作台

Helms is an enterprise AI digital employee workbench based on the open-source Clawith project.

The current phase is **Helms 0.1: Branding + Chinese Localization White-label Version**. This repository keeps Clawith upstream clean and applies Helms-owned branding, Chinese terminology, scripts, and small entry patches through a Submodule + Overlay + Patch workflow.

## Repository Layout

```text
vendor/clawith/                 # Clawith upstream submodule
helms-overlay/                  # Helms-owned branding and localization files
patches/                        # Minimal entry patches applied to the temp worktree
scripts/                        # Prepare, overlay, patch, build, smoke-test, update scripts
docs/                           # Product, architecture, rules, workflow, acceptance docs
.work/clawith-helms/            # Temporary generated worktree, ignored by Git
```

## First-Time Setup

```bash
git init
git submodule add https://github.com/dataelement/Clawith.git vendor/clawith
```

If the submodule already exists:

```bash
git submodule update --init --recursive
```

## Common Commands

```bash
bash scripts/prepare-helms-worktree.sh
bash scripts/apply-helms-overlay.sh
bash scripts/apply-helms-patches.sh
bash scripts/build-helms.sh
bash scripts/smoke-test-helms.sh
bash scripts/start-helms-visual-check.sh
```

`start-helms-visual-check.sh` starts a local mock API and Helms frontend for browser-based visual acceptance. Open the URL printed by the script, usually:

```text
http://127.0.0.1:3020/?token=visual-check
```

## Acceptance And Follow-Up

- `docs/05-white-label-workflow.md` describes the rebuild, build, smoke-test, and local visual-check workflow.
- `docs/06-helms-0.1-final-acceptance.md` records the Helms 0.1 acceptance result and known boundaries.
- `docs/07-helms-0.2-backlog.md` lists candidate 0.2 work without implementing it in the current phase.

## Helms 0.1 Boundaries

- Keep `vendor/clawith` clean.
- Put Helms-owned files in `helms-overlay/`.
- Express required Clawith entry changes as focused patch files under `patches/`.
- Use `.work/clawith-helms` for generated build state.
- Do not modify backend runtime, database models, A2A, Crew, Aware, Sandbox, permissions, or license/attribution files in Helms 0.1.
