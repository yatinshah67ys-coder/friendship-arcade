# Friendship Arcade Museum — V16 Memory Wall & Hall of Chaos image fix

## What changed
- Memory Wall now shows a preview for each of its six photo slots, with a dedicated **Replace this photo** input. This avoids the old behavior where a different filename could be ignored after six photos were already present.
- Existing Hall of Chaos scene photos now show a preview in Curator Studio, and the same scene input can replace an existing image.
- Image selection continues to store the processed image data in the page before saving, rather than relying on reopening Android's temporary `content://` file reference.
- Save/Export waits for active photo-read tasks and keeps the existing rooms, questions, puzzle, vault, draft backup, and export flow.

## How to use
1. Extract the ZIP into a **new folder** and open its `curator.html`.
2. To change a Memory Wall image, use that slot's **Replace** input. To add photos, use the main multi-photo picker (up to six total).
3. For Hall of Chaos, choose the image under the exact Friend/Scene entry; after save, the image preview should appear in Curator Studio.
4. Tap **Save All Changes**, then **Export personalized website**. Share only the exported `index.html`; keep `curator.html` private.
5. Keep a Draft Backup JSON before clearing browser data or switching devices.

## Validation performed
- ZIP integrity check passed.
- All inline JavaScript blocks in `curator.html` and `index.html` pass `node --check` syntax validation.
- The player code remains the included existing template; no other game rooms were intentionally changed.

## Important limitation
The Android `content://` file-picker behavior cannot be physically reproduced in this environment, so this package has code-level/static checks, not an end-to-end test on the user's OnePlus phone. Keep a backup until a successful phone save and export are confirmed.

V17 fix: Secret Vault shows the friend-specific handwritten note image in its own panel instead of the six-photo Memory Wall grid. The typed personal letter remains separate.
