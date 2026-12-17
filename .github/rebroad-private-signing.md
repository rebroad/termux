# Private companion APK signing in GitHub Actions

The public repository contains no signing key or password. The private companion
build runs only for a successful main-app release from `master` or a manual
workflow dispatch on `master`, and reads two encrypted GitHub Actions **environment
secrets** from the `private-signing` environment:

- `REBROAD_TERMUX_RELEASE_KEYSTORE_BASE64`: one-line base64 encoding of
  `$HOME/.config/rebroad-termux/termux-release.jks`.
- `REBROAD_TERMUX_RELEASE_KEYSTORE_PASSWORD`: the keystore/key password.

Set these under **Settings → Environments → private-signing → Environment
secrets**. For additional protection, configure required reviewers for that
environment. Do not put either value in repository files, workflow logs,
artifacts, or ordinary variables. The workflow decodes the keystore only into
its temporary runner directory, restricts it to the runner account, and removes
it after the build step. The APKs and their checksums are intentionally
published as release assets; the signing key and password are not.

The private APKs use the `-private-key` filename suffix and are separately
verified against the established private certificate fingerprint. Test-key
APKs remain available independently under their existing filenames.
