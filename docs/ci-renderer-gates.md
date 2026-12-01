# CI and optional renderer acceptance

Correlation: `SHARED-INFRA-2026-10-15`. Hosted API/contract checks and real browser
acceptance require different environments. A green Shared runtime job does not
provide renderer acceptance.

## Observed failure and cause

[Shared runtime run 38701556273](https://github.com/bookchaowalit-backend/platform-media/actions/runs/38701556273)
on `ubuntu-latest` discovered the installed Edge executable and attempted
`test_headless_edge_waits_for_a_complete_local_preview`. Edge then aborted during
sandbox initialization: exit `-6`, no screenshot, and stderr referencing the
`edge-sandbox` root ownership/mode `4755` requirement. The supplied log does not
establish the executable's actual ownership/mode or the runner's complete sandbox
configuration. This failed before a render result existed, not at a layout or
image comparison assertion. The run reported 84 passed, 5 skipped and 1 failed,
with two subtests passed.

The existing Check workflow already used `BOOK_MEDIA_SKIP_RENDERER_TESTS=1` for
this unreviewed hosted renderer environment. Shared runtime omitted that explicit
choice and therefore attempted the smoke case, whose prerequisites do not
include Arial. Finding a browser is not proof of a working sandbox, usable fonts
or reviewed raster fingerprints. No sandbox disabling flags, permission changes,
host security changes or shipping renderer changes are part of this correction.

## Automatic hosted checks

Check and Shared runtime explicitly use the existing renderer-test flag on their
hosted Linux jobs. Only the six cases in `tests/test_graphics_renderer.py` honor
it. All original schema, graphics contract, deterministic layout/artifact,
asset-validation and locking tests remain enabled; PostgreSQL API, concurrency
and workspace-isolation tests also remain enabled. Shared runtime additionally
runs the original `bash scripts/check.sh` and uses `pytest -rs` to print each skip.
Its job summary calls renderer acceptance unavailable, rather than passed.

Equivalent local commands, with a disposable fixture-admin `PLATFORM_TEST_DSN`
already supplied explicitly, are:

```bash
BOOK_MEDIA_SKIP_RENDERER_TESTS=1 bash scripts/check.sh
BOOK_MEDIA_SKIP_RENDERER_TESTS=1 python -m pytest -q -rs
```

This is an explicitly scoped API/contract result. It does not fix the hosted
Edge installation and must not be used to claim full graphics rendering parity.
Ordinary local tests without the flag still attempt available Edge integration;
an actual browser failure remains a failure.

## Separate Windows renderer gate

The manual **Optional graphics renderer** workflow runs on `windows-latest`,
matching the source's native Windows Edge/PowerShell supervision and process-tree
test. It is dispatched separately through the repository's Actions UI on the
reviewed branch. [Run 46755064921](https://github.com/bookchaowalit-backend/platform-media/actions/runs/46755064921)
ran five cases successfully and reported raster acceptance unavailable after
the runner's Edge and Arial fingerprints differed from the reviewed set.

`python scripts/check_graphics_renderer.py` discovers only the six intended
renderer cases. It fails on a test failure, no discovered cases, or **any skipped
case**. It also refuses the skip-renderer and update-goldens flags. Thus missing
Edge/Arial, fingerprint drift or unavailable Windows process tools cannot turn
into a green renderer gate. No unrelated Linux-only cases are required.

The six cases cover a complete local screenshot, deep-path rendering/commit,
embedded raster assets, long product descriptions, nine reviewed golden images,
and Windows supervisor/child-process cleanup on timeout. Prerequisites are:

- Native Windows with Edge, PowerShell and taskkill available to the runner user.
- Installed Arial, including the reviewed font fingerprint for exact comparison.
- One reviewed pair of Edge version and Arial hash from
  `tests/golden/graphics-v1a/manifest.json`. The original pair used Edge
  `153.0.4234.48`. The hosted pair with Edge `158.0.4370.33` produced all nine
  exact PNG hashes in [run 46762745986](https://github.com/bookchaowalit-backend/platform-media/actions/runs/46762745986).

A Windows image with an unreviewed browser/font pair yields unavailable
acceptance, even if functional renders pass. Capture evidence with the installed
browser and its normal sandbox settings. Follow
`tests/golden/graphics-v1a/README.md` to review an additional toolchain when all
nine hashes match, or to approve a separate baseline change when the expected
rendered output changes.

### Capturing evidence for visual review

Select **capture_evidence** when dispatching the Windows workflow to save the
nine synthetic PNGs and a SHA-256 manifest in the `graphics-renderer-evidence`
artifact. The artifact also records Edge, Arial, and the recipe version. The
capture uses a fresh directory under the runner's temporary directory and is
available for seven days. A fingerprint mismatch still fails the gate after the
capture. Compare the candidate set with the reviewed set from the same commit
before approving a baseline change.

To run the same strict gate from a prepared native Windows checkout:

```powershell
python -m pip install --require-hashes -r requirements-graphics.txt
Remove-Item Env:BOOK_MEDIA_SKIP_RENDERER_TESTS -ErrorAction SilentlyContinue
Remove-Item Env:BOOK_MEDIA_GRAPHICS_UPDATE_GOLDENS -ErrorAction SilentlyContinue
python scripts/check_graphics_renderer.py
```

The renderer uses the checked-in graphics modules and the hash-pinned Thai
dictionary package. The tokenizer reads its bundled dictionary locally.
`BOOK_MEDIA_EDGE_PATH` and `BOOK_MEDIA_FONT_DIRS` may point to approved
installed prerequisites.
The workflow preserves a visible outcome summary even on failure. A renderer
release gate requires a linked run where all six cases actually executed and
passed. A workflow that was not dispatched supplies no such evidence.
