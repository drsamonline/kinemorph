# The published copies link to the repository root, not to themselves

Found by `node gate-kit.js links` on 2026-12-21: 14 references across 5 pages do not resolve.

| Page | Broken references | First few |
|---|---|---|
| `docs/index.html` | 1 | `play/icon.svg` |
| `docs/play/index.html` | 10 | `favicon.svg`, `docs/guide.md`, `studio/index.html`, `assets/canvas.png` |
| `apps/studio/harness.html` | 1 | `./favicon.svg` |
| `apps/studio/index.html` | 1 | `./favicon.svg` |
| `apps/studio/selftest.html` | 1 | `./favicon.svg` |

**What this is.** The `docs/play/` copy of the app sits two directories below the root and its
relative references still say `assets/…`, which resolves to `docs/play/assets/…`, where nothing is. The
files it names exist at the repository root. It is the same defect `holistic` carries and the same one
`LARGE_GLOBE` carried for 20,680 links.

**Why it is recorded rather than rewritten here.** Re-basing the references is mechanical, but whether
`docs/play/` is produced by a build or hand-copied decides where the fix belongs — a hand edit to a
generated file is undone by the next build. That question is the owner's.

Until it is answered, `links` stays red. **A blocked red beats a false green.**
