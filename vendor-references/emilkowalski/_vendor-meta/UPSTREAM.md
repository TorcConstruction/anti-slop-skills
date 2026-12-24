# Upstream

Vendored from [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT). Skill contents are copied as published and are not edited in this repo.

| | |
|---|---|
| Commit | `e8a175de22ae1e49370fc144c1f3bb9aeedf988d` |
| Date | 2026-10-02 |
| Subject | Add break ui skill |
| Copied | `skills/` (every file in each skill folder), `LICENSE`, `README.md` |

The fourteen skills are `animate`, `animate-expo`, `animation-vocabulary`, `apple-design`, `ask-sonner`, `break-ui`, `emil-design-eng`, `find-animation-opportunities`, `improve-animations`, `mobile-native`, `pick-ui-library`, `prototype`, `review-animations`, and `write-swift`.

## Refresh

From the repo root, replace this directory's upstream files with a chosen commit. Do not edit anything under `skills/`.

```bash
SHA=e8a175de22ae1e49370fc144c1f3bb9aeedf988d
git clone https://github.com/emilkowalski/skills.git /tmp/emilkowalski-skills
git -C /tmp/emilkowalski-skills checkout "$SHA"
DEST=path/to/your/vendor/emilkowalski   # wherever you keep the vendored copy
rm -rf "$DEST/skills"
cp -a /tmp/emilkowalski-skills/skills "$DEST/skills"
cp -a /tmp/emilkowalski-skills/LICENSE /tmp/emilkowalski-skills/README.md "$DEST/"
git -C /tmp/emilkowalski-skills rev-parse HEAD
```

Then set the commit SHA, date, and subject in this file to that checkout (`git -C /tmp/emilkowalski-skills log -1 --format='%H%n%ad%n%s' --date=short`).

## Added 2026-11-19

Four skills that were not in the 2026-10-02 snapshot. Copied unchanged from the same MIT repo. The `LICENSE` already in this directory covers them (copyright line unchanged). The other skills in this directory were not refreshed.

| | |
|---|---|
| URL | https://github.com/emilkowalski/skills |
| Commit | `64eb3deb9a5fbfa041faf783e0bc3fd635872e9c` |
| Date | 2026-11-15 |
| Subject | Add /ask-emil skill to find the right skill for your situation (#52) |
| Copied | `skills/animation-performance`, `skills/choreograph`, `skills/gestures`, `skills/remove-animations` |

Not copied from that commit: `ask-emil` and `learn-taste` (process skills), and every skill already present from the 2026-10-02 snapshot.
