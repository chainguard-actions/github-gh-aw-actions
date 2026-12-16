<!-- markdownlint-disable -->

# Hardening Report: github--gh-aw-actions--setup-cli/v1.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **github--gh-aw-actions--setup-cli/v1.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

install.sh, which the composite action's bash step runs, copies the untrusted input straight into VERSION (VERSION="$INPUT_VERSION", from inputs.version) and later writes it with `echo "installed_version=${VERSION}" >> "${GITHUB_OUTPUT}"`. The only check on the value is a regex for major-version channels (^v[0-9]+$). Any other value, including one with newlines, gets through. Nothing applies `printf '%s' ... | tr -d '\n\r'` before the write, so a version string with newlines could inject extra output keys.

Locations:

- `install.sh:649`

### github-env-injection (severity: high)

install.ps1, which the composite action's pwsh step runs, sets $Version = $env:INPUT_VERSION (from inputs.version) and writes `"installed_version=$Version" | Add-Content -Path $env:GITHUB_OUTPUT` without removing CR/LF characters first. A version value with newlines could inject extra output keys.

Locations:

- `install.ps1:513`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

install.sh: CR/LF are now stripped from VERSION and INSTALLED_VERSION with printf '%s' | tr -d '\n\r' before each write to $GITHUB_OUTPUT. The values are put into a plain variable first, so no command substitution is nested inside another. install.ps1: CR/LF are now removed from $Version and $installedVersion with -replace "[`r`n]" before they are added to $env:GITHUB_OUTPUT. Nothing else changed.

