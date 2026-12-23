# Local opencode build

This branch (`local-setup`) holds the setup for running a local build of opencode with my own changes, until (or if)
they get merged upstream. It is not meant for a PR.

## Set up a machine

See [the main README](../README.md#install-this-fork-local-build) for prerequisites and choosing a checkout directory.

```bash
# curl
curl -fsSL https://raw.githubusercontent.com/axeluhl/opencode/local-setup/local/install.sh | bash

# wget (curl is still required by the installer)
wget -qO- https://raw.githubusercontent.com/axeluhl/opencode/local-setup/local/install.sh | bash
```

`opencode-rebuild` and `opencode-update` refresh the scripts in `~/.local/bin` and the local discovery plugin from
`local-setup` automatically.
Run `local/install.sh` again after changing the systemd units or other installation settings.

## Discover models from an Anthropic-compatible proxy

The local setup installs `local/plugins/anthropic-discovery/index.ts` into
`~/.config/opencode/local-plugins/anthropic-discovery/index.ts` (respecting `XDG_CONFIG_HOME`). Enable it explicitly
in your global `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "claude-proxy/claude-opus-4-8",
  "plugins": [
    {
      "package": "./local-plugins/anthropic-discovery",
      "options": {
        "refreshIntervalMs": 60000,
        "providers": {
          "claude-proxy": {
            "name": "Local Proxy",
            "baseURL": "http://localhost:6655/anthropic",
            "authToken": "{file:secrets/anthropic-token}",
          },
        },
      },
    },
  ],
}
```

Merge the plugin entry with your existing plugins. Remove the old `providers.claude-proxy` definition: the plugin
now supplies its connection and complete model inventory. Other provider configuration remains independent. The
IDs advertised by the proxy become the OpenCode model IDs, so update defaults and reselect a model in existing
sessions that used a different alias. The provider ID (`claude-proxy` here) is configurable; add more endpoints to
the plugin's `providers` map when needed.

The plugin requests `<baseURL>/v1/models` at startup and every minute by default, follows Anthropic's `after_id`
pagination, and updates the picker when the inventory changes. Use a base URL without `/v1`; the plugin adds `/v1`
for both discovery and Messages requests (`<baseURL>/v1/messages`). A failed or incomplete
request keeps the last successful inventory and logs a warning; a successful empty inventory clears the list.
Unloading or reconfiguring the plugin stops its refresh tasks and in-flight requests. At a cold start, an unreachable
proxy has no models until discovery succeeds.

`authToken` uses Bearer authentication. Alternatively, set `apiKey` to send `x-api-key`; additional `headers` are
supported. Keep credentials in environment or file substitutions, never in the fork. The endpoint must implement
Anthropic's model-list response (`data`, `display_name`, `has_more`, and `last_id`); this plugin is for the Anthropic
Messages protocol, not an OpenAI `/models` endpoint.

Known models inherit capabilities, limits, and reasoning variants from OpenCode's Anthropic catalog. Unknown models
are still offered, with text/image/PDF input, tools enabled, and a conservative 200,000-token context and 32,000-token
output limit. The proxy's `[1m]` model IDs keep that suffix when sent upstream and receive a 1,000,000-token context.
Discovery does not infer the proxy's billing rates. Explicit per-model overrides may still be supplied in
`providers.<id>.models` for metadata the endpoint does not advertise.

For development, run `bun run test` and `bun typecheck` from `local`, then `bun run check` from the repository root.

## Layout

- `origin` is anomalyco/opencode, `fork` is axeluhl/opencode.
- Feature branches, listed in `local/features`, start from the `dev` commit of a release, so they can become PRs
  against `dev` and merge into a release without unreleased `dev` changes. `middle-click-paste` retains the original
  commits of PR #32370 in its history; PRIMARY copying now comes from upstream. The branch adds middle-click PRIMARY
  paste, and `prompt-pointer-selection` builds on it to keep mouse selections from moving the prompt cursor.
- `local-build` is the release tag of the installed official version with all feature branches merged in. It is
  recreated on each release. The fork publishes a snapshot of `local-build` as its default branch.
- The official opencode stays in `~/.opencode/bin` and owns the shared background service. Both versions share
  `~/.local/share/opencode/opencode.db`.

## Scripts in ~/.local/bin

- `opencode` starts the local build's TUI (with `--standalone`); subcommands go to the official version.
- `opencode-rebuild` takes over feature commits pushed from other machines, recreates `local-build` from the installed
  release with all feature branches merged when anything changed, and builds `packages/cli/dist-local`. Conflict
  resolutions are recorded (git rerere), so a conflict resolved once is resolved automatically in later rebuilds.
- `opencode-update` runs daily from a systemd user timer: official `opencode upgrade`, background service restart
  after an update, and `opencode-rebuild` when `local-build` is not on the installed release.

Both commands install all three scripts from the local `local-setup` branch before continuing, and re-execute
themselves if their script changed. `opencode-rebuild` fetches `local-setup` first; `opencode-update` refreshes the
scripts even when the official release is unchanged. Scripts retain the checkout path selected during installation.

If an older installed `opencode-rebuild` fails with `unknown option 'show-current'`, its branch check requires Git
2.22 and fails before the script can refresh itself. The current script uses `git symbolic-ref --quiet --short HEAD`
instead. From a clean `local-build` checkout at `/usr/local/src/opencode`, bootstrap the fix with:

```bash
git fetch --no-tags fork refs/heads/local-setup:refs/remotes/fork/local-setup
git show fork/local-setup:local/bin/opencode-rebuild | sh
```

This runs the updated rebuild script directly; it refreshes the installed scripts and rebuilds normally.

### Older build hosts

Git versions before 2.10 mishandle `text=auto eol=lf`: they treat binary files as text, so images and fonts can appear
modified immediately after `git reset --hard`. To work around this on a Linux checkout, remove the `eol` attribute
locally while preserving each path's `text` setting and binary exceptions:

```bash
printf '\n* !eol\n' >> .git/info/attributes
git status --short
```

The override is local to this checkout and survives rebuilding `local-build`. Check any remaining modifications
before rebuilding; the override does not discard edits.

If `node --version` fails (including when an installed Node binary requires newer system libraries), `opencode-rebuild`
temporarily provides Bun as `node` for install hooks and build subprocesses. The alias is scoped to the rebuild and
removed on exit. Bun itself must run successfully on the host.

### Build version

The local binary embeds the release version with build metadata, for example `2.2.5+local.a73c5c6b56`, and keeps the
`local-build` channel. Providers receive this version in the User-Agent. The `+local` metadata identifies our build
without lowering its SemVer precedence below the release. Leaving the build version unset produces
`0.0.0-local-build-...`, which fails providers' minimum-version checks even when the source is current.

Run `opencode-rebuild` to apply build changes to the executable. The version is compiled in, so setting
`OPENCODE_VERSION` only when launching an existing binary does not change it. To bootstrap an older installed script
that does not refresh itself yet, run `sh local/bin/opencode-rebuild` from a clean `local-build` checkout once.

### Native terminal mouse selection

To let the terminal handle drag selection and middle-click paste for one launch, including over SSH, use the
upstream `OPENCODE_CLI_CONFIG_CONTENT` override:

```bash
OPENCODE_CLI_CONFIG_CONTENT='{"mouse":false}' opencode   # use '{"mouse":true}' to force capture on
```

It is merged over `~/.config/opencode/cli.json` on every config load and reload and is never written to the file.
Keep the inner double quotes when wrapping it in an alias; invalid JSON is ignored without a warning. For example,
add this to `~/.bashrc`:

```bash
alias opencode-nomouse="OPENCODE_CLI_CONFIG_CONTENT='{\"mouse\":false}' opencode"
```

This replaces the former `--mouse` / `--no-mouse` feature branch (see issue #60942).

## Changing a feature

Commit on the feature branch (amending or rebasing is fine), push it to `fork`, then run `opencode-rebuild` (also on
the other machines).

### Updating the upstream base

The selection features currently include the `v2.6.7` source commit
(`2bf34b3e01552db6e50f062dc81a93ec2baca3f5`), so use v2.6.7 or a later release containing that commit.
Upstream now includes PR #32370's PRIMARY copy support and ignores failures of secondary clipboard destinations.
The feature branches keep those fixes, clipboard-read errors, tracked pasted-text expansion, and prompt settings
together with middle-click paste and cursor-preserving pointer selection. Duplicate clipboard-write tests from the
upstream squash have been consolidated. The feature list also retains Ctrl+Backspace handling.

Use the `dev` source commit of the release, not the release tag itself. For example, for v2.2.4:

```bash
git fetch origin refs/tags/v2.2.4:refs/tags/v2.2.4
git switch prompt-pointer-selection
git merge 'v2.2.4^'
```

The release tag adds package version bumps, lockfile changes, and changelog entries. Upstream brings those changes
back into `dev` through a separate squash commit, so successive release tags are not necessarily ancestors of one
another. Merging a tag into a feature branch can therefore create dozens of release-metadata conflicts on the next
upgrade. Only `local-build` should start from the tag. When choosing a newer `dev` source commit, the feature branch
then requires a release containing that source commit.

When an upgrade conflicts, commit the source-base merge and its resolutions on the affected feature branch, then
merge updated dependencies into dependent features (`middle-click-paste` into `prompt-pointer-selection`). Push
each changed feature explicitly, for example `git push fork refs/heads/middle-click-paste:refs/heads/middle-click-paste`.
Return to a clean `local-build` checkout and run `opencode-rebuild`. Fast-forward feature updates transfer the
resolutions to other machines automatically; a resolution committed only on `local-build` relies on local rerere
when that integration branch is recreated.

### Taking over a rewritten feature branch

`opencode-rebuild` fetches the fork but only advances local feature branches when they can fast-forward. After an
intentional rewrite has been pushed, synchronize each other machine explicitly. From a clean `local-build` checkout:

```bash
git fetch --no-tags fork +refs/heads/prompt-pointer-selection:refs/remotes/fork/prompt-pointer-selection
git branch pointer-before-sync prompt-pointer-selection
git branch -f prompt-pointer-selection fork/prompt-pointer-selection
opencode-rebuild
```

The backup branch preserves any previous local commits for review. If a rebuild is currently stopped in a merge,
save any manual conflict-resolution edits before using `git merge --abort` to return to a clean checkout. Git's
rerere cache is local to each repository; pushing a branch does not transfer that cache to other machines.
