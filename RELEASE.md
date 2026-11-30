# UsageDock VS Code Extension — Release Guide

## Quick Manual Release

```bash
# 1. Build
npm run build

# 2. Package
npx @vscode/vsce package --no-dependencies

# 3. Publish to VS Code Marketplace
npx @vscode/vsce publish --no-dependencies

# 4. Publish to Open VSX
npx ovsx publish usage-dock-<version>.vsix -p <OVSX_PAT>
```

---

## Automated Release (GitHub Actions)

The repo has a release workflow at `.github/workflows/release.yml` that runs automatically when you push a version tag.

### How it works

1. You push a tag like `v0.1.5`
2. GitHub Actions:
   - Installs dependencies (`npm ci`)
   - Builds the extension (`npm run build`)
   - Packages the `.vsix` (`vsce package`)
   - Publishes to **VS Code Marketplace** (if `VSCE_PAT` secret is set)
   - Publishes to **Open VSX** (if `OVSX_PAT` secret is set)
   - Creates a **GitHub Release** with the `.vsix` attached

### Step-by-step release

```bash
# 1. Bump version in package.json
#    Update "version": "0.1.5"

# 2. Commit
git add -A
git commit -m "release: v0.1.5"

# 3. Tag and push
git tag v0.1.5
git push origin main --tags
```

That's it. The workflow handles the rest.

---

## One-time setup: Secrets

You need to add two secrets to your GitHub repo (**Settings → Secrets → Actions**):

### `VSCE_PAT` — VS Code Marketplace

1. Go to [dev.azure.com](https://dev.azure.com)
2. Sign in with the same Microsoft account as your publisher (`anshuman55a`)
3. Click **User settings** (top-right) → **Personal access tokens**
4. Click **New Token**:
   - Name: `vsce-publish`
   - Organization: `All accessible organizations`
   - Expiration: 1 year (max)
   - Scopes: **Custom defined** → check **Marketplace → Manage**
5. Copy the token → add as GitHub secret `VSCE_PAT`

### `OVSX_PAT` — Open VSX

1. Go to [open-vsx.org](https://open-vsx.org)
2. Sign in with your GitHub account
3. Go to **Settings → Access Tokens**
4. Create a new token
5. Copy the token → add as GitHub secret `OVSX_PAT`

---

## Version checklist

Before tagging a release, make sure the version is updated in:

| File | Field |
|---|---|
| `package.json` | `"version"` |
| `CHANGELOG.md` | New entry at top |

---

## Files involved

| File | Purpose |
|---|---|
| `.github/workflows/release.yml` | CI/CD pipeline |
| `package.json` | Version + metadata |
| `CHANGELOG.md` | Release notes |
