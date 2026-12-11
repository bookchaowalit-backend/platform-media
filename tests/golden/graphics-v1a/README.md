# Graphics V1A visual goldens

This reviewed set contains square, portrait, and story PNG previews for all
three templates. Fixtures include Thai text and a local raster product image.

The v1.3 baseline was rendered with Microsoft Edge `158.0.4370.33` and Arial font
SHA-256 `5f9f2d8104ad5e69e1be8107224063dc8c36f9e24680b2f9be324244c0b424a1`.
The Windows capture contains all nine previews. The review confirmed that
pixel changes are confined to text boxes in `announcement` and `quote-card`,
and the three `product-card` PNGs match v1.2 byte for byte.
[Windows capture](https://github.com/bookchaowalit-backend/platform-media/actions/runs/46766054853)

The integration test checks dimensions on every Edge installation and compares
all nine exact PNG hashes when the Edge and Arial fingerprints match a pair
in the manifest.

The `compatible_toolchains` list records additional pairs that produced the
same PNGs byte for byte. Review all nine previews, compare their SHA-256 hashes
with the manifest, and link the evidence run in the toolchain entry. Keep the
original rendering toolchain in the top-level `renderer` and `font` fields.
Regenerating the set records a new rendering toolchain and clears the list.

After visually reviewing every preview, regenerate intentionally from the
product repository root with:

```powershell
py -3 -m pip install --require-hashes -r requirements-graphics.txt
$env:BOOK_MEDIA_GRAPHICS_UPDATE_GOLDENS = '1'
py -3 -m unittest discover -s tests -p test_graphics_renderer.py -v
Remove-Item Env:BOOK_MEDIA_GRAPHICS_UPDATE_GOLDENS
```

Increment the graphics recipe version when changing rendered output, then
review the updated images before committing them.
