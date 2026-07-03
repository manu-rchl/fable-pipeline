# Publish this repo to GitHub

## One-time: create the repo and push

Option A, with the GitHub CLI (easiest):

```
cd fable-pipeline
git init
git add .
git commit -m "Initial commit: fable-pipeline multi-agent build pipeline"
gh repo create fable-pipeline --public --source=. --remote=origin --push
```

Option B, manually:

1. Create an empty public repo named `fable-pipeline` on github.com (no README, it exists here).
2. Then:

```
cd fable-pipeline
git init
git add .
git commit -m "Initial commit: fable-pipeline multi-agent build pipeline"
git branch -M main
git remote add origin https://github.com/<your-username>/fable-pipeline.git
git push -u origin main
```

## Before you push, replace the placeholder handle

The manifests and README use `manu-rchl` as the GitHub handle. If yours differs, update:
- `.claude-plugin/plugin.json`  -> homepage, repository
- `.claude-plugin/marketplace.json` -> owner.url
- `README.md` -> install commands and raw URLs

Quick find/replace:

```
grep -rl "manu-rchl" . | xargs sed -i '' 's/manu-rchl/<your-username>/g'   # macOS
```

## After it's live, others install with

```
/plugin marketplace add <your-username>/fable-pipeline
/plugin install fable-pipeline@fable-pipeline
```

## When you improve it later

```
# edit files, bump version in .claude-plugin/plugin.json, then:
git add . && git commit -m "..." && git push
```

Users get the update with `/plugin marketplace update fable-pipeline`.
