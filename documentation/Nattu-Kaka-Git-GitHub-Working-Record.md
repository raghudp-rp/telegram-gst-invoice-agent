# Nattu Kaka Workflow

## Git and GitHub Setup: Working Record

**Document status:** Living working document\
**Last updated:** 27 November 2026\
**Local project folder:**
`C:\Users\dell\Projects\telegram-gst-invoice-agent`\
**GitHub repository:**
https://github.com/raghudp-rp/telegram-gst-invoice-agent

> This document records completed setup work and will be updated as the
> project progresses. It distinguishes completed steps from future
> plans.

## 1. Purpose

This is the running reference for the Nattu Kaka workflow's
source-control setup. It records the local project structure, Git
commands, explanations, verification results, first commit, GitHub
connection and next planned steps.

## 2. Project structure

``` text
telegram-gst-invoice-agent/
├── .gitignore
├── CHANGELOG.md
├── README.md
├── documentation/
│   ├── architecture.md
│   ├── project-charter.md
│   ├── setup-guide.md
│   ├── testing-strategy.md
│   └── workflow-explanation.md
├── releases/
│   └── release-notes-v1.0.md
├── src/
├── test-data/
└── workflows/
    ├── v1.0/
    │   ├── Nattu Kaka v1.0.json
    │   └── Nattu Kakav1.0-GitHub Sanitised.json
    └── v2.0/
```

The original export `Nattu Kaka v1.0.json` is intended to remain local.
The sanitised file `Nattu Kakav1.0-GitHub Sanitised.json` was selected
for GitHub. The `src/`, `test-data/` and `workflows/v2.0/` folders were
empty at this stage. Git does not track empty folders by themselves.

## 3. Achievements to date

  -----------------------------------------------------------------------
  Item                                Verified result
  ----------------------------------- -----------------------------------
  Local project structure             Prepared and visually checked

  Git installation                    `git version 2.56.1.windows.1`

  Local Git repository                Initialised

  `.gitignore`                        Reviewed and amended to exclude
                                      original workflow export

  Keyword scan                        No matches for the selected
                                      credential-related terms

  Files staged                        10

  Initial commit                      Created

  GitHub remote                       Added and verified

  Authentication                      Completed in browser

  Initial push                        Successful

  GitHub repository                   Private; `Trunk` branch visible

  Workflow folder on GitHub           Sanitised JSON only, visually
                                      verified
  -----------------------------------------------------------------------

### Initial commit

-   Branch: `Trunk`
-   Short commit ID: `1e6667a`
-   Message: `Initial commit: Nattu Kaka v1.0 baseline`
-   Files changed: 10
-   Insertions reported by Git: 1,509
-   Commit type: root commit

The ten committed files were:

1.  `.gitignore`
2.  `CHANGELOG.md`
3.  `README.md`
4.  `documentation/architecture.md`
5.  `documentation/project-charter.md`
6.  `documentation/setup-guide.md`
7.  `documentation/testing-strategy.md`
8.  `documentation/workflow-explanation.md`
9.  `releases/release-notes-v1.0.md`
10. `workflows/v1.0/Nattu Kakav1.0-GitHub Sanitised.json`

## 4. PowerShell and Git commands used

Run these from the project root unless otherwise indicated.

### 4.1 Confirm the working directory

``` powershell
Get-Location
```

Displays the current PowerShell folder. Verified as
`C:\Users\dell\Projects\telegram-gst-invoice-agent`. This ensured Git
was initialised at the project root.

### 4.2 Verify Git installation

``` powershell
git --version
```

Displays the installed Git version. Result:
`git version 2.56.1.windows.1`.

### 4.3 Initialise Git

``` powershell
git init
```

Creates the hidden `.git` folder, which stores local repository history
and metadata. Result: an empty Git repository was initialised in the
project folder. Nothing was uploaded.

### 4.4 Inspect repository status

``` powershell
git status
```

Shows the current branch and files that are untracked, staged or
modified. Initially it showed branch `Trunk`, no commits and untracked
project files.

### 4.5 List individual untracked files

``` powershell
git status --short --untracked-files=all
```

Shows individual untracked files instead of grouping them by directory.
The sanitised workflow appeared; the original workflow export did not.

### 4.6 Display ignore rules

``` powershell
Get-Content .gitignore
```

Prints `.gitignore` so its rules can be reviewed. Existing rules covered
environment files, secrets, credentials, keys, tokens, editor/OS files,
logs, temporary files, Python caches, virtual environments and local
backups/exports.

### 4.7 Exclude the original workflow export

``` powershell
Add-Content .gitignore "`n# Original workflow export - keep local only`nworkflows/v1.0/Nattu Kaka v1.0.json"
```

Appends a comment and an exact path rule to `.gitignore`, keeping the
original workflow export out of Git.

### 4.8 Verify the original workflow is ignored

``` powershell
git check-ignore -v "workflows/v1.0/Nattu Kaka v1.0.json"
```

Checks which ignore rule excludes the path. Result identified
`.gitignore` line 36 and the original workflow path.

### 4.9 Verify the sanitised workflow is not ignored

``` powershell
git check-ignore -v "workflows/v1.0/Nattu Kakav1.0-GitHub Sanitised.json"
```

Checks whether an ignore rule matches the sanitised file. No output was
returned, meaning no ignore rule matched it. This only establishes
eligibility for Git; it is not proof that the file is safe to publish.

### 4.10 Run a limited keyword scan

``` powershell
Select-String -Path "workflows/v1.0/Nattu Kakav1.0-GitHub Sanitised.json" -Pattern '(?i)(password|access.?token|refresh.?token|api.?key|client.?secret|authorization|bearer)' | ForEach-Object { "Potential match at line $($_.LineNumber)" }
```

Searches for a limited list of common credential-related keywords and
prints matching line numbers without printing the matched contents.
Result was blank, meaning none of those terms were found.

**Limitation:** This is a preliminary keyword scan, not a complete
security audit. It cannot guarantee that credentials, private
identifiers, sensitive URLs or other sensitive configuration are absent.
Review the sanitised file carefully before publishing further workflow
exports.

### 4.11 Stage eligible files

``` powershell
git add .
```

Stages eligible files under the current folder for the next commit.
`.gitignore` exclusions are respected. Git displayed LF-to-CRLF
warnings, but the command proceeded and the subsequent status showed ten
staged files.

### 4.12 Inspect staged files

``` powershell
git status
```

Shows files selected for the next commit under
`Changes to be committed`. Ten files were listed. The green entries in
the terminal indicated staged files.

### 4.13 Configure Windows line-ending handling

``` powershell
git config --global core.autocrlf true
```

Sets Git's line-ending handling for the current Windows user. Git
normalises line endings in the repository and uses Windows-style line
endings in the working directory when appropriate. This is a global user
setting, not a setting limited to this repository.

Verify it with:

``` powershell
git config --global --get core.autocrlf
```

The configured value was `true`.

### 4.14 Create the initial commit

``` powershell
git commit -m "Initial commit: Nattu Kaka v1.0 baseline"
```

Records the staged files as a checkpoint in local Git history. Result:

``` text
[Trunk (root-commit) 1e6667a] Initial commit: Nattu Kaka v1.0 baseline
10 files changed, 1509 insertions(+)
```

This saved the snapshot locally; it did not yet upload it.

### 4.15 Verify a clean working tree

``` powershell
git status
```

Result:

``` text
On branch Trunk
nothing to commit, working tree clean
```

This confirmed that no tracked changes or untracked files remained at
that point.

### 4.16 Check remote configuration

``` powershell
git remote -v
```

Lists remote names and their fetch/push URLs. Initially it returned no
output, so no remote was configured.

### 4.17 Add GitHub as `origin`

``` powershell
git remote add origin https://github.com/raghudp-rp/telegram-gst-invoice-agent.git
```

Registers the GitHub repository under the conventional remote name
`origin`. This creates the remote reference but does not upload files.

### 4.18 Verify the remote

``` powershell
git remote -v
```

Verified output:

``` text
origin  https://github.com/raghudp-rp/telegram-gst-invoice-agent.git (fetch)
origin  https://github.com/raghudp-rp/telegram-gst-invoice-agent.git (push)
```

### 4.19 Push the initial branch to GitHub

``` powershell
git push -u origin Trunk
```

Uploads the local `Trunk` branch and its commits to GitHub. `-u` sets
the upstream tracking relationship so later pushes from this branch can
normally use `git push`.

Browser authentication was completed. GitHub confirmed:

``` text
[new branch] Trunk -> Trunk
branch 'Trunk' set up to track 'origin/Trunk'.
```

The push succeeded.

## 5. Key Git concepts

  Term                Meaning
  ------------------- ------------------------------------------------
  Working directory   Local project files being edited
  Repository          Project plus Git's version-history database
  `.git`              Hidden folder containing Git repository data
  Untracked           File Git sees but is not yet tracking
  Staged              File selected for the next commit
  Commit              Recorded snapshot in local Git history
  Branch              Independent line of development
  Remote              Repository hosted elsewhere, here on GitHub
  `origin`            Conventional name for the GitHub remote
  Push                Uploads local commits to the remote
  Upstream            Remote branch associated with the local branch

## 6. Current verified state

-   Local Git repository exists.
-   Current local branch is `Trunk`.
-   Initial commit is `1e6667a`.
-   `origin` points to the private GitHub repository.
-   Local `Trunk` tracks `origin/Trunk`.
-   Initial push succeeded.
-   GitHub displays the private repository and the `Trunk` branch.
-   The GitHub `workflows/v1.0/` folder was opened and showed the
    sanitised workflow JSON only.
-   The original workflow export was not visible in that folder.
-   The last reported local Git status was
    `nothing to commit, working tree clean`.

## 7. Planned next steps (not yet completed)

1.  Create a `develop` branch from the current `Trunk` baseline.
2.  Push `develop` to GitHub and configure upstream tracking.
3.  Preserve `Trunk` as the stable v1.0 reference.
4.  Build v2.0 as a separate n8n Cloud workflow without modifying v1.0.
5.  Define feature branches and a merge/review approach.
6.  Add GitHub Actions CI checks, starting with safe workflow-file
    validation.
7.  Design controlled deployment of approved workflow changes to n8n
    Cloud through the n8n API.
8.  Document CI/CD secret handling without storing secrets in the
    repository.
9.  Add test evidence and release notes as v2.0 progresses.

These are plans only. Mark each complete only after carrying it out and
verifying the result.

## 8. Update log

  -----------------------------------------------------------------------
  Date                                Update
  ----------------------------------- -----------------------------------
  27 Nov 2026                         Recorded project structure, Git
                                      initialisation, ignore rule,
                                      preliminary keyword scan, staging,
                                      first commit, remote setup,
                                      successful push and visual
                                      verification of the v1.0 workflow
                                      folder.

  -----------------------------------------------------------------------

## 9. How to maintain this document

For each new milestone, record the date, objective, exact commands,
plain-language explanation, verification result, warnings or
limitations, decisions and next pending step.

Do not mark a step complete merely because a command was entered. Mark
it complete only after its result has been checked.


---

# Addendum 1: Development branch and Trunk protection

**Update date:** 27 November 2026  
**Purpose:** Record the creation and publication of the `develop` branch, the attempted protection of `Trunk`, the GitHub plan limitation encountered, and the agreed development/release approach.

## A1. Development branch created and published

The `develop` branch was created from the existing `Trunk` baseline. At creation time, both branches pointed to the same initial commit, `1e6667a`. No workflow files were changed as part of this operation.

### A1.1 Create and switch to the development branch

```powershell
git switch -c develop
```

**Explanation:** Creates a new local branch named `develop` from the currently checked-out commit and switches the working directory to that branch.

### A1.2 Verify local branches

```powershell
git branch
```

**Explanation:** Lists the local branches. The asterisk identifies the branch currently checked out. The user confirmed that `develop` was created and verified locally.

### A1.3 Publish the development branch to GitHub

```powershell
git push -u origin develop
```

**Explanation:** Pushes the local `develop` branch to the GitHub remote named `origin`. The `-u` option sets `origin/develop` as the upstream tracking branch for the local `develop` branch.

**Observed result:**

```text
[new branch]      develop -> develop
branch 'develop' set up to track 'origin/develop'.
```

The push succeeded. GitHub also displayed a link to create a pull request for `develop`.

### A1.4 Verify branch and upstream tracking

```powershell
git branch -vv
```

**Observed result:**

```text
  Trunk   1e6667a [origin/Trunk] Initial commit: Nattu Kaka v1.0 baseline
* develop 1e6667a [origin/develop] Initial commit: Nattu Kaka v1.0 baseline
```

**Explanation:** Lists local branches, their latest commit, and their upstream tracking branches. The output confirms:

- Local `Trunk` tracks `origin/Trunk`.
- Local `develop` tracks `origin/develop`.
- Both branches initially point to commit `1e6667a`.
- The asterisk indicates that `develop` was the active local branch at the time of verification.

## A2. GitHub `Trunk` ruleset

A GitHub branch ruleset named **Protect Trunk** was created. The target was configured to protect the `Trunk` branch explicitly rather than relying on the repository's default branch.

The intended protections were:

- Restrict deletions.
- Require a pull request before merging.
- Block force pushes.
- Do not require status checks yet, because the GitHub Actions CI workflow and its status check had not been created.
- Do not require approvals at this stage, as the project currently has a single maintainer.

### A2.1 GitHub plan limitation discovered

After the ruleset was created, GitHub displayed this warning:

> Your rulesets won't be enforced on this private repository until you move to GitHub Team organization account.

The ruleset page showed its enforcement status as **Active**, but the warning makes clear that the rules will not actually be enforced for this private repository under the current account/plan arrangement.

**Important distinction:** Creating and activating the ruleset in the interface does not mean that GitHub is enforcing it. The repository currently does not have effective technical branch protection from this ruleset.

### A2.2 Agreed workaround

The decision is not to upgrade to GitHub Team solely for this project at this stage. The ruleset will be retained for possible future use if the account or repository plan changes.

Until effective branch protection is available, the project will use these procedural safeguards:

1. Treat `Trunk` as the stable v1.0 and release branch.
2. Do routine development on `develop` or short-lived feature branches.
3. Avoid direct commits to `Trunk`.
4. Use pull requests as the intended route for merging changes.
5. Do not force-push to `Trunk`.
6. Test changes before proposing a merge to `Trunk`.
7. Add automated CI checks when the GitHub Actions workflow is implemented.

These are team/process rules, not technically enforced restrictions under the current GitHub plan.

## A3. Agreed development and release workflow

The following workflow is the agreed approach for future development. It is a process decision; the feature branches and release steps below have not yet been executed.

### Branch purposes

| Branch | Purpose |
|---|---|
| `Trunk` | Stable baseline and approved releases |
| `develop` | Integration branch for the next version |
| `feature/<name>` | Isolated development of an individual enhancement |

Examples of possible feature branch names:

```text
feature/voice-processing
feature/invoice-validation
feature/error-handling
```

### Planned change flow

1. Create a feature branch from `develop`.
2. Implement the enhancement in the separate n8n v2.0 workflow.
3. Test the change.
4. Export the workflow and update the appropriate project files.
5. Commit and push the feature branch.
6. Open a pull request from the feature branch into `develop`.
7. Validate and test the integrated workflow.
8. When the release is ready, open a pull request from `develop` into `Trunk`.
9. Review and merge the release.
10. Tag the approved release, for example `v2.0.0`.

The v1.0 workflow remains the reference baseline and is not to be modified as part of v2.0 development.

## A4. Current state after this milestone

- `Trunk` exists locally and on GitHub and tracks `origin/Trunk`.
- `develop` exists locally and on GitHub and tracks `origin/develop`.
- Both branches currently point to the initial commit `1e6667a`.
- No v2.0 workflow changes have been made as part of branch creation.
- The `Protect Trunk` ruleset was created, but GitHub warned that it will not be enforced for this private repository under the current plan.
- The agreed workaround is to use disciplined branch and pull-request practices.
- The feature-branch and release process is documented as the intended approach, not as completed implementation.

## A5. Update log entry

| Date | Update |
|---|---|
| 27 Nov 2026 | Created and published `develop`; verified local and remote branch tracking with `git branch -vv`; created the `Protect Trunk` ruleset and recorded GitHub's private-repository enforcement limitation; documented the agreed development and release workflow. |
