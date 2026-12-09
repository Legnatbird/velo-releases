# Velo update feed

Signed update manifests and release assets for the Velo launcher. The source
code lives in a private repository; this feed is public because an
unauthenticated client cannot fetch a private release asset. Safety comes
from the manifest signature: the engine verifies `latest.json` against the
Ed25519 key baked into it before it downloads anything, and hashes every
downloaded file against the manifest.

## Publishing a release

1. Cut the build (`tools/build.ps1`, `tools/package.ps1`) so `bin\velo-ui.exe`
   and `bin\velo-engine.exe` carry the new `VERSION`.
2. Sign the manifest with the release tool in the source repo:

   ```text
   velo-release -exe bin\velo-ui.exe -engine bin\velo-engine.exe \
       -version <ver> \
       -base-url https://github.com/Legnatbird/velo-releases/releases/download/v<ver> \
       -out <feed-dir> -notes "<what changed>" \
       -delta-from <previous velo-ui.exe> -delta-from-version <prev>
   ```

   `-exe` is the WINDOW binary and the delta base is the previous WINDOW
   binary: the updater patches the running window executable and swaps the
   result over it. The engine travels as a companion in `manifest.files`.
3. Create the GitHub release `v<ver>` and upload every file the tool wrote
   (`Velo-<ver>.exe`, `Velo-<ver>.delta`, `velo-engine-<ver>.exe`).
4. Commit the new `latest.json` here and push.

## Rules that matter

- **One version, one publish.** Never re-publish an existing version with
  different bytes. `raw.githubusercontent.com` caches `latest.json` for
  minutes, so during that window clients may see the previous manifest next
  to the new assets. For a forward publish that is harmless (the stale
  manifest offers an older version; the client waits), but a same-version
  re-publish pairs a stale delta hash with new asset bytes and every delta
  download fails its hash check until the cache refreshes.
- Asset names are version-scoped (`Velo-<ver>.exe`) so a stale manifest can
  never point at bytes that changed under it.
- The private key never enters either repository. It lives only on the
  release machine at `%USERPROFILE%\.game-launcher\release.key`.
