# Releasing

How proxy-port ships: what happens automatically, what needs one-time setup, and
how to recover when a release run fails.

## TL;DR — cutting a release

Everything is driven by a pushed semver tag on `main`:

```bash
git checkout main && git pull
git tag -a v0.2.0 -m "Release v0.2.0"
git push origin v0.2.0
```

That triggers [`.github/workflows/release.yml`](../.github/workflows/release.yml),
which runs the tests and then GoReleaser. Within a couple of minutes the
[releases page](https://github.com/nuumz/proxy-port/releases) has:

- static binaries for linux / darwin / windows on amd64 + arm64 (`.tar.gz`, `.zip` on Windows)
- Linux packages: `.deb`, `.rpm`, `.apk` for amd64 + arm64
- `checksums.txt`
- release notes grouped into Features / Bug fixes / Performance

No secrets are required for any of the above — the workflow uses the built-in
`GITHUB_TOKEN`.

Version metadata is injected at build time, so a released binary reports its
own provenance:

```console
$ proxy-port version
proxy-port 0.2.0 (commit 1a2b3c4, built 2026-07-30T11:22:53Z)
```

## Publishing channels

| Channel | Status | Depends on |
|---|---|---|
| Binaries + checksums | **on** | nothing |
| `.deb` / `.rpm` / `.apk` on the release | **on** | nothing |
| Homebrew cask (`brew install`) | **on** | `nuumz/homebrew-tap` + `HOMEBREW_TAP_GITHUB_TOKEN` |
| APT repository (`apt install`) | **on** | GPG key + `APT_ENABLED` + Pages |

The Homebrew and APT channels degrade instead of failing: if their credentials
are ever removed or a token expires, those steps skip and the release still
publishes its binaries and packages. The sections below document how they were
set up, which is also what you need for rotating a token or key.

---

## Homebrew (setup / token rotation)

Publishing a cask means writing to a *different* repository, which the workflow's
built-in `GITHUB_TOKEN` cannot do — hence a personal access token.

### 1. Create the tap repository

Create **`nuumz/homebrew-tap`** on GitHub: public, empty is fine. The
`homebrew-` prefix is what makes `brew install nuumz/tap/proxy-port` resolve.

### 2. Create a token

Fine-grained token (preferred — scoped to the one repo):

1. <https://github.com/settings/tokens?type=beta> → **Generate new token**
2. **Repository access** → *Only select repositories* → `nuumz/homebrew-tap`
3. **Permissions → Repository permissions → Contents** → **Read and write**
4. Generate, then copy the value immediately (shown once, starts with `github_pat_`)

Classic token alternative: scope `repo`.

### 3. Store it as a secret

In **`nuumz/proxy-port` → Settings → Secrets and variables → Actions → New repository secret**:

| Name | Value |
|---|---|
| `HOMEBREW_TAP_GITHUB_TOKEN` | the token from step 2 |

The next release pushes `Casks/proxy-port.rb` into the tap, and users install with:

```bash
brew install nuumz/tap/proxy-port
```

> Fine-grained tokens expire. When one does, the cask step starts skipping (or
> 401s on older configs) — generate a new token and update the secret. Nothing
> else in the release is affected.

---

## APT repository (setup / key rotation)

[`.github/workflows/apt.yml`](../.github/workflows/apt.yml) turns the `.deb`
assets of a release into a GPG-signed flat APT repo served from GitHub Pages, so
users get `apt install` **and** `apt upgrade`.

### 1. Create a signing key

APT requires the repository metadata to be signed. On your machine:

```bash
gpg --batch --gen-key <<'EOF'
%no-protection
Key-Type: RSA
Key-Length: 4096
Name-Real: proxy-port apt
Name-Email: khumbal@gmail.com
Expire-Date: 0
%commit
EOF

gpg --armor --export-secret-keys khumbal@gmail.com > apt-private.key
```

`%no-protection` creates a passphrase-less key, which is simplest for CI. To use
a passphrase instead, drop that line and also set the `GPG_PASSPHRASE` secret.

### 2. Store the secrets and enable the job

**Settings → Secrets and variables → Actions**:

| Kind | Name | Value |
|---|---|---|
| Secret | `GPG_PRIVATE_KEY` | full contents of `apt-private.key` |
| Secret | `GPG_PASSPHRASE` | only if the key has one |
| Variable | `APT_ENABLED` | `true` |

Then delete the exported key from your machine (`rm apt-private.key`). The job
is a no-op unless `APT_ENABLED` is `true` *and* `GPG_PRIVATE_KEY` is present.

### 3. Enable GitHub Pages

**Settings → Pages → Source → GitHub Actions** (not "Deploy from a branch").

### 4. Publish

The job runs automatically once the release workflow finishes successfully (it
chains off that run, not off the `release: published` event — GitHub does not
start workflows from events raised by the built-in `GITHUB_TOKEN`, which is what
GoReleaser publishes the release with). To (re)publish an
existing release — e.g. the first time you enable this — use
**Actions → apt-repo → Run workflow** and pass a tag that has `.deb` assets.

Users then install with:

```bash
curl -fsSL https://nuumz.github.io/proxy-port/public.key | sudo gpg --dearmor -o /usr/share/keyrings/proxy-port.gpg
echo "deb [signed-by=/usr/share/keyrings/proxy-port.gpg] https://nuumz.github.io/proxy-port stable main" | sudo tee /etc/apt/sources.list.d/proxy-port.list
sudo apt-get update
sudo apt-get install proxy-port
```


---

## Testing changes without publishing

GoReleaser can run the whole pipeline locally against a fake version:

```bash
goreleaser check                                   # validate .goreleaser.yaml
goreleaser release --snapshot --clean --skip=publish
ls dist/                                           # archives, .deb/.rpm/.apk, cask
```

Snapshot builds never touch GitHub. Inspect a package with:

```bash
dpkg-deb -I dist/proxy-port_*_linux_amd64.deb      # metadata
dpkg-deb -c dist/proxy-port_*_linux_amd64.deb      # file layout
```

## Troubleshooting

### `401 Bad credentials` on the Homebrew cask step

The tap repo or `HOMEBREW_TAP_GITHUB_TOKEN` is missing or expired. Current
config skips the cask when the token is empty, so this only appears if the token
is *set but invalid* — regenerate it (see above). Older runs failed the whole
release on this; that is fixed.

### `function "envOrDefault" not defined` on the cask step

Repository tokens are resolved by a restricted template evaluator that does not
expose GoReleaser's extra template functions — only `.Env`. Use
`token: "{{ .Env.SOME_TOKEN }}"` there. GoReleaser's richer helpers
(`envOrDefault`, `isEnvSet`, …) are fine in ordinary fields such as
`skip_upload`, which is why this only surfaces once the cask actually publishes.

### `422 Validation Failed ... ReleaseAsset ... already_exists`

You re-ran a release for a tag whose assets were already uploaded. The config
sets `release.replace_existing_artifacts: true`, so on a 422 GoReleaser deletes
the existing asset and retries instead of aborting. Note `release.mode` governs
the release *notes*, not the assets — setting it does not help here. A re-run
uses the config **at the tag**, so an old tag predating this setting will still
fail; tag a new version instead.

### The release ran but a channel is missing

Check which step was skipped in the run log:

- *homebrew cask ... pipe skipped* → `HOMEBREW_TAP_GITHUB_TOKEN` is empty or
  missing. The workflow log lists it under `env:` — a configured secret shows as
  `***`, an unset one shows as blank.
- *no apt-repo run at all* → it chains off the release workflow via
  `workflow_run`, so it only starts after a **successful** release run, and only
  when `APT_ENABLED` is `true`.

Both are non-fatal by design; the binaries and Linux packages publish regardless.

### Tag pushed to the wrong place

The workflow only fires for tags matching `v*`. If you tagged a commit that is
not on `main`, delete the tag and the (possibly created) release, then re-tag the
right commit:

```bash
git tag -d v0.2.0 && git push origin :refs/tags/v0.2.0
```

## Versioning

Semver, with `prerelease: auto`: tags like `v0.2.0-rc.1` are automatically marked
as pre-releases on GitHub. While the project is pre-1.0, the config and CLI
surface may still change between minor versions.
