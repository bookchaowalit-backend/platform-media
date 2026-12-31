# Graphics V1A — Template Batch

Graphics V1A is a local pilot for producing editable, structured graphics from
validated input. Layout and QA use deterministic rules; it does not call an
LLM or image-generation model.

## Supported products

| Template | Required record fields | Optional fields |
|---|---|---|
| `quote-card` | `quote` | `author` |
| `product-card` | `title`, `image_asset` | `description`, `price` |
| `announcement` | `headline` | `body`, `cta` |

Every template supports `square` (1080×1080), `portrait` (1080×1350), and
`story` (1080×1920). A job may request one to three variants. Thai paragraphs
wrap at word boundaries from the bundled PyThaiNLP dictionary. Other paragraphs
wrap at grapheme clusters. Bounded auto-fit tries smaller fonts to keep words
and identifiers together. Tokens wider than the box even at the minimum font
can break at grapheme boundaries. A text box that still overflows rejects the
job before committing output.

## Job input

The job is a UTF-8 JSON file. Supply either an inline `records` array or
`records_source` with a relative JSON/CSV path. Asset paths are relative to the
job file's `assets_root`; the job cannot read outside that directory. Product
images must be local PNG or JPEG files named `.png`, `.jpg` or `.jpeg`, and the
extension must match the file's actual content. V1A rejects SVG assets so that an
input cannot introduce scripts, links or external resources. It also rejects
asset references with a URI scheme, such as `https:` or `file:`. The offline
evidence is the asset tests in `tests/test_graphics.py`.

```json
{
  "schema_version": "graphics.job.v1",
  "job_id": "thai-quote-set",
  "template": "quote-card",
  "brand": {
    "colors": {
      "primary": "#17324D",
      "accent": "#F2A65A",
      "background": "#F8F5EF",
      "foreground": "#14212B",
      "surface": "#FFFFFF"
    },
    "font_family": "Arial"
  },
  "variants": ["square", "portrait", "story"],
  "records_source": {"format": "csv", "path": "quotes.csv"}
}
```

The supported local font families are `Arial`, `Tahoma`, `Leelawadee UI`, and
`DejaVu Sans`; a family is accepted only when its local font file is present.
Set `BOOK_MEDIA_FONT_DIRS` to absolute directories (platform path separator)
to search additional font folders before the operating-system defaults.
Template layout and text-box dimensions are fixed in the recipe. V1A rejects
unknown dimensions rather than accepting arbitrary canvas sizes.

## Outputs and replay

Each accepted record and variant gets `design.svg` and `preview.png`. A
`manifest.json` records input and artifact SHA-256 hashes, template and renderer
versions, output dimensions, fresh resource measurements, `model_calls: 0`,
and `monetary_cost: null` while there is no rate card. The output directory is
committed atomically only after every artifact passes QA. Re-running an
identical job verifies the hashes and returns `replay`. Fresh jobs use
`graphics-template-batch.v1.3`. Existing v1.2 jobs replay against their original
recipe and verified artifacts when the inputs, font and renderer match. Choose a
new job ID to render the same content with the current layout or a different
renderer.

A tokenizer update that changes line breaks also requires a recipe version
bump and a reviewed refresh of the golden previews.

Batch caps are 100 records, 180 output variants, 4,000 characters per text
field, 10 MiB per source file, 10 MiB per raster asset, 100 assets and 50 MiB
of total source assets. No input URL is fetched. Raster assets are embedded
into the SVG as data URIs, so the SVG has no external asset references.

## Retention and cleanup

This policy covers local pilot output: `.runtime/graphics-output` and any other
`--output` directory under `.runtime/`. Cleanup is manual. The CLI has no
cleanup command and nothing expires on its own.

| Item | Keep | Then |
|---|---|---|
| Job directory `<job_id>/`: `manifest.json` with every `design.svg` and `preview.png` | 30 days from the manifest's modification time | Delete the whole directory |
| `.<job_id>.<hex>.staging/` left by a killed run | Not retained | Delete when no graphics run is active |
| `.locks/` | Not retained | Delete only when no graphics run is active |

- The manifest is the replay record, so it has the same retention as its
  artifacts. Never delete one without the other: a job directory with a missing
  manifest or artifact is rejected on the next run instead of being rendered
  again.
- A replay only reads the directory, so it does not restart the 30 days.
- Copy anything needed for longer, such as delivered work or review evidence,
  out of `.runtime` as a whole job directory before the 30 days end.
- Delete a job directory earlier if its content should no longer be kept. The
  SVG and PNG files contain the record text and any product image.
- After deletion, the same job renders again with the current recipe and
  renderer. A v1.2 job therefore cannot be replayed once its directory is gone.

Use each output directory only for graphics output, and never place one inside
another or inside a job directory: deleting the outer job would also delete the
inner ones.

With no graphics run active, list the job directories to act on from the
repository root. Run this once for each output directory in use, for example
again with `.runtime/graphics-v1a-acceptance`. It deletes nothing:

```bash
python - .runtime/graphics-output <<'PY'
import json, sys, time
from pathlib import Path

for job in sorted(Path(sys.argv[1]).iterdir()):
    if job.name.startswith(".") or not job.is_dir():
        continue
    path = job / "manifest.json"
    try:
        manifest = json.loads(path.read_text(encoding="utf-8"))
        age = time.time() - path.stat().st_mtime
    except (OSError, ValueError):
        manifest, age = None, 0
    verified = (
        isinstance(manifest, dict)
        and manifest.get("schema_version") == "graphics.artifact-manifest.v1"
        and manifest.get("job_id") == job.name
        and not job.is_symlink()
        and not path.is_symlink()
        and list(job.rglob("manifest.json")) == [path]
    )
    if not verified:
        print("check", job)
    elif age >= 30 * 24 * 60 * 60:
        print("expired", job)
PY
```

- `expired`: review the directory, then remove it with `rm -r -- <directory>`.
- `check`: the manifest is missing, unreadable or not for this job, or another
  `manifest.json` is nested inside. Inspect these by hand at every cleanup,
  whatever their age. Move out any source files or nested jobs that are still
  needed, then delete leftover graphics output older than 30 days, judged by its
  file modification times.

The job files, record sources and assets are inputs and are not part of this
cleanup.

This satisfies the `retention policy` migration gate for local Graphics V1A
output only. The gate stays open for files uploaded through the media API.

## Local verification

```bash
python -m pip install --require-hashes -r requirements-graphics.txt
python -m unittest discover -s tests -v
python -m book_media_platform.graphics --help
python -m book_media_platform.graphics benchmark --output .runtime/graphics-v1a-acceptance
```

The synthetic acceptance batch has 10 records across the three templates and
three sizes, for 30 output pairs. It includes replay verification and reports
controller CPU time and wall time separately; browser child CPU is not included.
Currency cost stays unknown without a rate card. The generated `.runtime`
directory is local evidence and must not be committed.

The reviewed visual golden set at `tests/golden/graphics-v1a/` covers all nine
template/variant combinations with Thai copy and a local raster product image.
Its SHA-256 baseline is tied to the recorded Edge version and Arial font hash;
the integration test always checks output dimensions and only compares exact
raster hashes when those renderer fingerprints match. Inspect all nine images
before deliberately refreshing the baseline with
`BOOK_MEDIA_GRAPHICS_UPDATE_GOLDENS=1` for
`test_nine_visual_previews_match_reviewed_golden_images`.

### Linux renderer

The supported Linux renderer is Microsoft Edge for Linux. Set
`BOOK_MEDIA_EDGE_PATH` to its executable, or leave it unset to find `msedge`,
`microsoft-edge` or `microsoft-edge-stable` on `PATH`. Edge needs a working
sandbox, because the renderer passes no sandbox-disabling flags. The job's font
must also be installed.

Other Chromium builds are not supported. `BOOK_MEDIA_EDGE_PATH` only checks that
the file exists, so it does not reject one, but the output manifest would still
name the renderer `Microsoft Edge Headless`.

No Linux render has been accepted yet. The recorded attempt on `ubuntu-latest`
aborted during Edge sandbox initialization, so hosted Linux jobs skip the
renderer cases and renderer acceptance runs on Windows. See
[CI and optional renderer acceptance](ci-renderer-gates.md).

The golden-image fingerprint policy for Linux is:

- The golden set was reviewed on Windows, and no Linux toolchain is listed in
  its manifest. An unlisted Edge/Arial pair gets the dimension checks, then the
  golden test skips with both fingerprints in the reason. That skip is not
  raster acceptance.
- Linux records the text printed by `--version` as the Edge version, while
  Windows normally records the bare number from the registry. The two must match
  exactly, so the same Edge release can need its own entry for Linux.
- Add a Linux pair to `compatible_toolchains` only after a reviewed run
  reproduces all nine PNG hashes, following
  [the golden set's review steps](../tests/golden/graphics-v1a/README.md).
- If the Linux hashes differ, do not add the pair. The manifest holds one image
  set, so running `BOOK_MEDIA_GRAPHICS_UPDATE_GOLDENS=1` on Linux would replace
  the set reviewed on Windows.

### Layout coverage

Product-card description and price boxes are separated by a fixed gap in every
variant. A real Edge integration case covers long Thai product copy across all
three sizes.

## Status boundary

This is a local synthetic pilot. It does not expose a hosted API, accept
customer uploads, write to object storage, or satisfy the platform's tenant,
provider, migration, rollback or production activation gates. The parent
platform contract therefore remains `scaffolded`.
