# SANA — Agent Instructions & Maintainer Guide

This guide defines the mandatory rules for any AI agent or developer working on **SANA** (`Q8iMK/SANA`), a branded distribution of the Hermes Agent core (`NousResearch/hermes-agent`).

## 1. Product Identity (Non-Negotiable)

- **Product Name:** `SANA`
- **Developer / Publisher:** `Q8iDevAI`
- **Tagline:** `Your Intelligent AI Assistant`
- **Primary Colors:** `#0B0B0F` (background) and `#D4AF37` (gold accent)
- **Repositories:**
  - `origin`: `https://github.com/Q8iMK/SANA.git` (SANA distribution & releases)
  - `upstream`: `https://github.com/NousResearch/hermes-agent.git` (core engine source)

### What MUST Stay Branded as SANA
- All user-facing UI strings across Desktop (`apps/desktop/src/`), Web Dashboard (`web/index.html`, `web/src/`), Dashboard Auth login pages (`hermes_cli/dashboard_auth/login_page.py`), CLI/TUI locales (`locales/*.yaml`), default AI persona (`hermes_cli/default_soul.py`, `hermes_cli/doctor_state.py`), setup scripts (`setup-sana.ps1`, `setup-sana.sh`), and `README*.md`.
- Update feeds and GitHub releases MUST point to `Q8iMK/SANA`, never `NousResearch/hermes-agent`.

### What MUST Be Preserved for Compatibility
- Internal Python/pnpm package names (`hermes_cli`, `hermes_constants`, `hermes_state`, `hermes-agent`, `hermes`).
- External service names (`Nous Portal`, `Nous Cloud`, hosted Hermes model family names).
- Upstream MIT license and Nous Research attribution in `LICENSE` and `README*.md`.

## 2. Upstream Sync Workflow (`upstream` → `main`)

1. Fetch only `main` and tags from upstream:
   ```powershell
   git fetch upstream main --tags
   ```
2. Merge the latest **stable** release tag (e.g. `v0.23.5`) into `main`:
   ```powershell
   git merge --no-commit --no-ff v0.23.5
   ```
3. Resolve conflicts preserving SANA user-facing branding, SANA update-feed isolation, and our boot-timeout progress reset in `apps/desktop/src/app/gateway/hooks/use-gateway-boot.ts`.
4. Run the mandatory verification suite before committing:
   ```powershell
   .\.venv\Scripts\python.exe branding/scripts/apply_branding.py --check
   .\.venv\Scripts\python.exe -m pytest branding/tests/test_sana_branding.py -v
   pnpm.cmd --filter hermes run typecheck
   ```
5. Scan newly added/modified UI/locale/CLI lines for unbranded `Hermes Agent` / `Hermes Desktop` strings and rebrand them before committing.
6. Update `upstream-baseline` to the merged upstream tag commit, push `main` and the `v0.23.x` tag to `origin`, and publish the matching GitHub Release on `Q8iMK/SANA` (`gh release create ... -R Q8iMK/SANA`).
7. Fast-forward the local installed backend checkout at `%LOCALAPPDATA%\hermes\hermes-agent` (`git pull --ff-only origin main`).

## 3. Windows Desktop Packaging (Lightweight MSIX ~190 MB)

> **CRITICAL:** Never set `HERMES_DESKTOP_VARIANT=bundled` for standard builds — that embeds the ~2.7 GB `agent-payload` (CUDA/HIP/Chromium/FFmpeg/uv-cache) and exceeds GitHub's 2 GB asset limit.

1. Ensure `HERMES_DESKTOP_VARIANT` is **unset**:
   ```powershell
   Remove-Item Env:HERMES_DESKTOP_VARIANT -ErrorAction SilentlyContinue
   $env:HERMES_PAYLOAD_TAG = 'v0.23.5'
   $env:HERMES_PAYLOAD_VERSION = '0.23.5'
   ```
2. Build and package:
   ```powershell
   pnpm.cmd --filter hermes run build
   pnpm.cmd --filter hermes run builder --win msix --publish never --config.extraMetadata.version=0.23.5 --config.directories.output=release/0.23.5
   ```
   *(Note: `electron-builder` may exit with code 1 after writing the `.msix` if `GH_TOKEN` is unset — verify the `.msix` file exists and is ~185–200 MB.)*
3. Sign and verify with the local dev certificate (`apps/desktop/release/sana-dev.cer`, thumbprint `C22E63A1DC953232910D16233ECF12710301EE14`):
   ```powershell
   & "C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\signtool.exe" sign /fd SHA256 /sha1 C22E63A1DC953232910D16233ECF12710301EE14 apps\desktop\release\0.23.5\SANA-0.23.5-win-x64.msix
   & "C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\signtool.exe" verify /pa apps\desktop\release\0.23.5\SANA-0.23.5-win-x64.msix
   ```
4. To install locally without `0x80073cfb`, remove the previous `Q8iDevAI.SANA` AppxPackage first (`Get-AppxPackage Q8iDevAI.SANA | Remove-AppxPackage`) and run `Add-AppxPackage`. User state in `~/.hermes` and `%LOCALAPPDATA%\hermes` is preserved.

## 4. Windows Toolchain Notes

- Use `.\.venv\Scripts\python.exe` for Python & `pytest`.
- Use `pnpm.cmd` instead of `pnpm` in PowerShell (avoids `pnpm.ps1` execution policy blocks).
- Prefix `git commit` with `$env:LEFTHOOK = '0'` when `just` is not on default PATH.
- Always pass `-R Q8iMK/SANA` to `gh` commands so `gh` never defaults to `NousResearch/hermes-agent`.
