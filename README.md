# pi-pro-colors — PixInsight update repository

This repository is the update repository for
[pi-pro-colors](https://github.com/marcellobarile/pi-pro-colors). It only holds
release artifacts; the source lives in the main repository.

## Installing in PixInsight

1. `Resources > Updates > Manage Repositories`
2. Add:

   ```
   https://raw.githubusercontent.com/marcellobarile/pi-pro-colors-updates/main/
   ```

3. `Resources > Updates > Check for Updates`, then restart PixInsight.

The script appears under `Script > Utilities > pi-pro-colors`.

## Repository constraints

PixInsight appends `updates.xri` to the repository URL, so the URL must end
with a slash and serve that file directly. The Core application **rejects any
redirect**, which rules out most URL shorteners, `github.io` custom domains
with HTTP→HTTPS bounces, and anything behind a redirecting CDN.
`raw.githubusercontent.com` serves the file directly and is used by other
community repositories.

Because the branch name is part of the URL, renaming `main` breaks the
repository for every user who already added it.

## Releasing

Artifacts here are generated — never edit `updates.xri` or the archives by
hand. The SHA1 recorded in the index must match the archive exactly, and
PixInsight rejects the package otherwise.

From a checkout of the main repository:

```sh
tools/make-release.sh ../pi-pro-colors-updates
```

Then commit and push both the archive and the regenerated `updates.xri`.

Test against a sandbox repository (a separate branch or repository added to
your own PixInsight) before pushing to `main`: once published here, every user
who has added this URL receives the update.
