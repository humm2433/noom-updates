# NOOM update server kit · أدوات خادم التحديثات

The game reads ONE file: `https://raw.githubusercontent.com/humm2433/noom-updates/main/manifest.json`
(set in `web/config.js` → `CFG.UPDATE_MANIFEST_URL`, mirrored in `MainActivity.UPDATE_MANIFEST_URL`).
If the file is missing (404) or there is no internet, the game stays silent — no popup.

## Repo layout (humm2433/noom-updates)
```
manifest.json            ← repo root (this kit writes it)
content/pack_vN.json     ← optional hot content packs
Releases → tag vX.Y.Z → asset NOOM_vX.Y.Z.apk
```
APK URL format: `https://github.com/humm2433/noom-updates/releases/download/vX.Y.Z/NOOM_vX.Y.Z.apk`
(GitHub redirects it to objects/release-assets.githubusercontent.com — the app allows those hosts, HTTPS only).

## Files here
- `manifest.json` — ready to upload for the current release (v1.3.0, real size + SHA-256).
- `publish.py` — computes size + SHA-256, **verifies the APK is signed with the NOOM release certificate**
  (SHA-256 `1064763416794f2216d99c59de2463ced3eb13fe235e5bbbcd33e4c6a9354f4f`) and the versionCode, then writes `manifest.json`.
- `admin.html` — open in any browser: edit / generate / download `manifest.json` (hashes the APK locally).
- `content/example_pack.json` — example hot content pack (prices, rewards, missions, quality, rebirth tuning).

## Publish a new APK version · نشر إصدار جديد
1. Build the APK (`files/apk/build_apk.sh`, bump `--version-code`/`--version-name`, same keystore).
2. `python3 publish.py apk ../apk/NOOM_vX.Y.Z.apk --version X.Y.Z --code N --notes-ar notes_ar.txt --notes-en notes_en.txt [--mandatory] [--min-supported M]`
3. On GitHub: **Releases → Draft a new release → tag `vX.Y.Z`** → attach the APK named exactly `NOOM_vX.Y.Z.apk` → Publish.
4. Commit the new `manifest.json` to the repo root (main branch). Players see the popup on their next launch.
   - `mandatory: true` or `minSupportedVersionCode` above a player's version → no LATER button, play is blocked until updating.

## Publish a content pack (no reinstall) · تحديث المحتوى بدون تثبيت
1. Write `my_pack.json` (`{"version": N, "minAppVersionCode": 4, "data": {...}}` — see `content/example_pack.json`).
   Supported `data` keys: `beds`, `pets`, `eggs`, `skins`, `worlds` (upsert by id), `upgrades`, `achievements`, `daily`,
   `rebirth`, `quality`, `bedUpgrade`, `missions`, `sleep`, `competition` (numbers only). Code / UI files are never changed by a pack.
2. `python3 publish.py pack my_pack.json --pack-version N --min-app 4` → copies it to `content/pack_vN.json` and adds `contentPack` to the manifest.
3. Commit `content/pack_vN.json` + `manifest.json`. The game downloads it, checks SHA-256 and `minAppVersionCode`, and applies it on the **next start**.
   A pack that fails to load is rolled back to the previous one automatically.

## Safety on the phone
HTTPS + allowed hosts only · SHA-256 of the file must match the manifest · the downloaded APK must be `com.hummam.noom`,
newer than the installed versionCode, and signed with the same certificate · Android shows its own install confirmation ·
on any failure the file is deleted and the current version stays · the save is backed up before every update.
