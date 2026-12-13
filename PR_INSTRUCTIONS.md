# PR Submission Instructions — Cortensor Hackathon #5

**Deadline:** December 18, 2026  
**Target Repository:** `https://github.com/Cortensor/community-projects`  
**Hackathon Portal:** `https://dorahacks.io/hackathon/2418/detail`

> **Safety Note:** Nothing has been pushed to GitHub or submitted externally. Follow the steps below to fork, add your demo video link, push, open the PR, and submit on DoraHacks.

---

## Step 1: Record Your 1–5 Minute Demo Video
1. Follow [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) (~2m 45s) while recording your terminal and editor.
2. Upload the MP4 to YouTube (unlisted) or a GitHub Release on your personal repo, and add the public URL to `README.md` and the PR description.

## Step 2: Fork & Clone `Cortensor/community-projects`
```powershell
# Fork https://github.com/Cortensor/community-projects on GitHub first, then:
git clone https://github.com/<YOUR_GITHUB_USER>/community-projects.git
cd community-projects
git checkout -b dev-<YOUR_GITHUB_USER>
git checkout -b dev-<YOUR_GITHUB_USER>-cortensor-poi-sentinel
```

## Step 3: Copy `cortensor-poi-sentinel` into `apps/cortensor-poi-sentinel/`
Copy the contents of `work\dorahacks-cortensor\` (excluding `.venv/`, `.pytest_cache/`, `__pycache__/`, `*.egg-info/`) into `apps/cortensor-poi-sentinel/`:
- `apps/cortensor-poi-sentinel/README.md`
- `apps/cortensor-poi-sentinel/PROJECTS.yml` (update `owner: "@<YOUR_HANDLE>"`)
- `apps/cortensor-poi-sentinel/STATUS.md`
- `apps/cortensor-poi-sentinel/RELEASE.md`
- `apps/cortensor-poi-sentinel/LICENSE`
- `apps/cortensor-poi-sentinel/PRODUCT_FEEDBACK.md`
- `apps/cortensor-poi-sentinel/BUILDING_BLOCKS_TESTED.md`
- `apps/cortensor-poi-sentinel/WHAT_WE_LEARNED.md`
- `apps/cortensor-poi-sentinel/DEMO_SCRIPT.md`
- `apps/cortensor-poi-sentinel/docs/SDK_WORKFLOW.md`
- `apps/cortensor-poi-sentinel/pyproject.toml`
- `apps/cortensor-poi-sentinel/.gitignore`
- `apps/cortensor-poi-sentinel/examples/`
- `apps/cortensor-poi-sentinel/src/`
- `apps/cortensor-poi-sentinel/tests/`

## Step 4: Verify Clean State & Tests Inside the Target Repo
```powershell
cd apps\cortensor-poi-sentinel
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pytest -v
cd ..\..
git diff --check
```

## Step 5: Commit, Merge to Developer Branch, Push, and Open PR
Follow `Cortensor/community-projects`'s branching workflow (`main <- dev-{userid} <- dev-{userid}-{featurename}`):
```powershell
git add apps/cortensor-poi-sentinel
git commit -m "[Hackathon #5] feat(apps): add cortensor-poi-sentinel (v0.1.0, MIT, openminion==0.1.26)"
git checkout dev-<YOUR_GITHUB_USER>
git merge dev-<YOUR_GITHUB_USER>-cortensor-poi-sentinel
git push -u origin dev-<YOUR_GITHUB_USER>
```
Open a Pull Request from `<YOUR_GITHUB_USER>:dev-<YOUR_GITHUB_USER>` to `Cortensor:main` with title:
`[Hackathon #5] feat(apps): add cortensor-poi-sentinel (v0.1.0, MIT, openminion==0.1.26)`

Include in the PR body:
- Summary of `apps/cortensor-poi-sentinel/`
- Link to your demo video (1–5 min)
- Links to `PRODUCT_FEEDBACK.md`, `BUILDING_BLOCKS_TESTED.md`, `WHAT_WE_LEARNED.md`, `docs/SDK_WORKFLOW.md`
- Test verification output (`python -m pytest -v`)

## Step 6: Submit on DoraHacks
Submit your BUIDL on `https://dorahacks.io/hackathon/2418/detail` before **December 18, 2026** with your PR link and demo video link.
