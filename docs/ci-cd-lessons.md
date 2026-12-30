# Learning CI/CD with GitHub Actions (using IRIMS_App)

This file is the course. Each lesson adds one idea and one change to the repo.
Do them in order; tick the box when the Actions tab shows what the lesson says it should.

- [ ] Lesson 0 – Foundation: a clean git repo on GitHub
- [ ] Lesson 1 – First workflow: build on every push
- [ ] Lesson 2 – Tests in CI (and watching a run go red, then green)
- [ ] Lesson 3 – Pull requests and required checks
- [ ] Lesson 4 – Build artifacts you can download
- [ ] Lesson 5 – Matrix builds (Linux + Windows) and caching
- [ ] Lesson 6 – CD: publish a GitHub Release from a version tag
- [ ] Lesson 7 – Secrets, environments, deploying to a real server
- [ ] Lesson 8 – Housekeeping: Dependabot, concurrency, `needs`, `if`

---

## The big idea in five minutes

**CI (Continuous Integration)** means: every time code is pushed, a machine (not you)
restores, builds and tests it, and tells everyone whether it is healthy. You stop
relying on "it works on my laptop".

**CD** has two meanings:

| Term | What it means |
|---|---|
| Continuous Delivery | Every green build is also packaged into something deployable (a zip, a container, a Release). A human still presses "deploy". |
| Continuous Deployment | ...and the deploy happens automatically too. |

**GitHub Actions vocabulary** (you will see every one of these in `ci.yml`):

| Word | Meaning |
|---|---|
| Workflow | One YAML file in `.github/workflows/`. |
| Event / trigger | What starts it: `push`, `pull_request`, `workflow_dispatch` (manual), a `schedule`, a tag, etc. |
| Job | A group of steps that run on one machine. Jobs run in parallel unless you say `needs:`. |
| Runner | The virtual machine a job runs on. `ubuntu-latest`, `windows-latest`, `macos-latest`, or your own (self-hosted). |
| Step | One line of work inside a job: either `run:` a shell command or `uses:` an action. |
| Action | A reusable, published step. `actions/checkout` and `actions/setup-dotnet` are the two you always need for .NET. |
| Artifact | A file the run saves so you can download it afterwards (a built app, a test report). |
| Secret | A value stored encrypted in repo settings (API key, SSH key) and exposed to steps as `${{ secrets.NAME }}`. |
| Environment | A named deployment target (`staging`, `production`) with its own secrets and optional approval gate. |

Mental model: **event → workflow → job(s) → steps**, on a throwaway VM.

---

## Lesson 0 – Foundation

### What was wrong

`git rev-parse --show-toplevel` from this project returned `D:/`. There is a stray
`.git` folder at the root of the D: drive with **zero commits** and a remote pointing at
an unrelated BulkUploadCv repo. Any folder on D: without its own `.git` was silently
treated as part of that giant "repo". CI needs a real repo whose root is the solution folder.

### What was done

```
cd d:\GitRepos\Backend\IRIMS_App
git init -b main              # new repo, root = the solution folder, default branch "main"
dotnet new gitignore          # standard .NET ignore list (bin/, obj/, .vs/ ...)
```

Optional clean-up (nothing is lost, the root repo has no commits):

```
Remove-Item -Recurse -Force D:\.git
```

### Your part

1. Commit what is in the folder now:

   ```
   cd d:\GitRepos\Backend\IRIMS_App
   git add -A
   git status              # should list the csproj, Program.cs, slnx, .gitignore, README, docs, .github
   git commit -m "Lesson 0+1: project, gitignore, first CI workflow"
   ```

2. Create an **empty** repo on GitHub (no README, no .gitignore, we already have them):
   github.com → "+" → New repository → name `IRIMS_App` → Create.

3. Connect and push:

   ```
   git remote add origin https://github.com/Dhamotharan-S/IRIMS_App.git
   git push -u origin main
   ```

   Your GitHub credential is already cached in Windows Credential Manager, so no password prompt is expected.

---

## Lesson 1 – First workflow: build on every push

The file is `.github/workflows/ci.yml`. Read the comments in it; every line is explained there.

### What to watch

1. After the push, open the repo on GitHub → **Actions** tab. A run called "CI" appears within seconds.
2. Click it → click the **build** job → expand each step. Notice:
   - "Set up job" lists the runner image and the action versions it resolved.
   - "Checkout" shows the commit SHA it fetched.
   - "Set up .NET" installs SDK 10 even though your laptop uses SDK 11. The runner is a different machine.
   - "Build" prints the same text you see locally.
3. The README badge turns green.

### Experiments (do them, that is how it sticks)

- **Break it.** Put a typo in `Program.cs` (remove the semicolon), commit, push. Watch the run go red,
  click the failed step, read the compiler error in the log. Fix, push, green again.
- **Manual run.** Actions tab → CI → "Run workflow" button. That is `workflow_dispatch`.
- **Rename the job.** Change `build:` to `compile:` and push. The job name in the UI changes. Names are yours to choose.

### Gotchas you just avoided

- Linux runners are case-sensitive: `IRIMS_App.slnx` must match exactly.
- YAML is indentation-sensitive. Two spaces, never tabs.
- `--no-restore` on build is safe only because a Restore step ran just before it.

---

## Lesson 2 – Tests in CI

CI without tests only proves the code compiles. Add a test project and a `dotnet test` step.

### Add something worth testing

`IRIMS_App/Greeter.cs`

```csharp
namespace IRIMS_App;

public static class Greeter
{
    public static string Greet(string name) => $"Hello, {name}!";
}
```

`IRIMS_App/Program.cs`

```csharp
using IRIMS_App;

Console.WriteLine(Greeter.Greet("World"));
```

### Add the test project

```
cd d:\GitRepos\Backend\IRIMS_App
dotnet new xunit -n IRIMS_App.Tests -f net10.0 -o IRIMS_App.Tests
dotnet add IRIMS_App.Tests reference IRIMS_App/IRIMS_App.csproj
dotnet sln IRIMS_App.slnx add IRIMS_App.Tests/IRIMS_App.Tests.csproj
```

Replace the generated test file with `IRIMS_App.Tests/GreeterTests.cs`:

```csharp
using IRIMS_App;

public class GreeterTests
{
    [Fact]
    public void Greet_wraps_name_in_hello()
    {
        Assert.Equal("Hello, World!", Greeter.Greet("World"));
    }
}
```

Run locally first: `dotnet test IRIMS_App.slnx`. Green? Good.

### Add the step to ci.yml

After the Build step:

```yaml
      - name: Test
        run: dotnet test IRIMS_App.slnx --no-build --configuration Release --logger "trx;LogFileName=test-results.trx"
```

`--no-build` is safe because Build ran just before. `--configuration Release` must match Build, or
`--no-build` will look in the wrong folder and fail with "could not find file".

### Experiments

- Change the expected string to `"Hello World"` (no comma), push, watch the run go red at the **Test** step.
  Expand it and find the assertion message. Fix and push.
- Open a run → the "Summary" page. Steps that failed show inline annotations.

---

## Lesson 3 – Pull requests and required checks

So far CI runs *after* code lands on main. The real value is stopping bad code *before* it lands.

### Do it

```
git switch -c feature/greeting-punctuation
# change Greeter to end with "?" instead of "!"  (the test will fail – on purpose)
git commit -am "Try a different greeting"
git push -u origin feature/greeting-punctuation
```

On GitHub click "Compare & pull request". Notice the **checks** section at the bottom of the PR:
the CI workflow ran because of the `pull_request` trigger, and it is red.

### Make the check mandatory

Repo → Settings → Rules → Rulesets → New branch ruleset:
- Target: `main`
- Tick **Require status checks to pass** → add `build` (the job name from ci.yml)
- Tick **Require a pull request before merging**

Now the Merge button is disabled while CI is red. Fix the test (or the code), push to the branch,
watch the check re-run and the button enable. Merge. Delete the branch.

Concept: the *job name* is the status check name. Rename the job and the rule breaks. Keep job names stable.

---

## Lesson 4 – Build artifacts you can download

A green build is nice; a downloadable build is useful.

Add after Test:

```yaml
      - name: Publish
        run: dotnet publish IRIMS_App/IRIMS_App.csproj --no-build --configuration Release --output publish/

      - name: Upload build
        uses: actions/upload-artifact@v7
        with:
          name: IRIMS_App-${{ github.sha }}   # expression: the commit SHA this run built
          path: publish/
          retention-days: 7
```

After the run, the Summary page shows an **Artifacts** box with a zip. Download it, unzip, run
`IRIMS_App.dll` with `dotnet`. That file was built by a machine you have never seen.

New syntax: `${{ ... }}` is an *expression*. `github.sha`, `github.ref_name`, `github.actor`,
`runner.os` are all available. Full list: `github` context in the docs.

---

## Lesson 5 – Matrix builds and caching

### Matrix: one job definition, many runners

```yaml
jobs:
  build:
    strategy:
      fail-fast: false                      # let the other OS finish even if one fails
      matrix:
        os: [ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      ...same steps...
```

Two jobs appear: `build (ubuntu-latest)` and `build (windows-latest)`. If you had a required
check named `build` in Lesson 3, update the ruleset to the new names.

Try adding a `dotnet: [10.0.x, 11.0.x]` axis too and see four jobs.

### Caching NuGet packages

Every run starts from an empty machine, so every run downloads all packages. Cache them:

```yaml
      - name: Set up .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: 10.0.x
          cache: true
          cache-dependency-path: '**/packages.lock.json'
```

This needs lock files to know when the cache is stale. Generate them once:

```
dotnet restore IRIMS_App.slnx --use-lock-file
git add **/packages.lock.json
```

Compare the Restore step time before and after. On a tiny project the difference is small; on a
real one it is minutes.

---

## Lesson 6 – CD: publish a GitHub Release from a version tag

Continuous Delivery: a tag like `v1.2.0` should produce a downloadable release with no manual steps.

Create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags: ['v*']                    # only tags that look like v1.0.0

permissions:
  contents: write                   # the job needs to create a Release; default token is read-only

jobs:
  release:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        rid: [linux-x64, win-x64]   # one self-contained build per OS
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: 10.0.x

      - name: Publish self-contained
        run: >
          dotnet publish IRIMS_App/IRIMS_App.csproj
          --configuration Release
          --runtime ${{ matrix.rid }}
          --self-contained true
          -p:PublishSingleFile=true
          --output out/${{ matrix.rid }}

      - name: Zip
        run: cd out && zip -r ../IRIMS_App-${{ github.ref_name }}-${{ matrix.rid }}.zip ${{ matrix.rid }}

      - name: Attach to GitHub Release
        uses: softprops/action-gh-release@v3
        with:
          files: IRIMS_App-*.zip
          generate_release_notes: true
```

Then:

```
git tag v0.1.0
git push origin v0.1.0
```

Go to the repo's **Releases** page: a release named `v0.1.0` with two zips and auto-generated notes.

New concepts:
- `permissions:` – every run gets a temporary `GITHUB_TOKEN`. By default it can only read. You widen it per workflow, never more than needed.
- `github.ref_name` – the tag name.
- The `>` after `run:` folds a long command onto several lines.

---

## Lesson 7 – Secrets, environments, deploying to a real server

This is where IRIMS_App (a console app) stops being a good example and IRIMS_API (a web API that
runs behind nginx on your WSL Ubuntu) becomes one. The pattern is the same; only the last step changes.

**Secrets**: Settings → Secrets and variables → Actions → New repository secret. Used as
`${{ secrets.DEPLOY_SSH_KEY }}`. GitHub masks them in logs. Never `echo` one.

**Environments**: Settings → Environments → `production`. Add a *required reviewer* (yourself).
A job that says `environment: production` pauses until you click Approve. That is the human gate
that turns Continuous Deployment back into Continuous Delivery when you want it.

**Two ways to reach your server**

1. *Push from GitHub over SSH* – the runner has the SSH key as a secret and runs `scp`/`ssh`.
   Needs the server to be reachable from the internet. Your WSL box is not, so this does not fit yet.
2. *Self-hosted runner* – install the GitHub runner agent **on** the WSL Ubuntu box. It polls
   GitHub, so no inbound port is needed. The job says `runs-on: self-hosted` and the deploy step
   is just `dotnet publish` + `sudo systemctl restart irims-api`. This fits your Ubuntu roadmap.

Skeleton for option 2 (deploy job added to a workflow):

```yaml
  deploy:
    needs: build                  # only after the build job passed
    if: github.ref == 'refs/heads/main'
    runs-on: self-hosted
    environment: production
    steps:
      - uses: actions/checkout@v7
      - run: dotnet publish src/IRIMS_API.csproj -c Release -o /var/www/irims-api
      - run: sudo systemctl restart irims-api
```

We will set this up when you reach the deployment week of the Ubuntu plan.

---

## Lesson 8 – Housekeeping

**Dependabot keeps your action versions fresh.** `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: nuget
    directory: /
    schedule:
      interval: weekly
```

Dependabot opens PRs like "Bump actions/checkout from 7 to 8". Because of Lesson 3, CI has to pass before you can merge them.

**Concurrency** cancels an in-progress run when you push again to the same branch (saves minutes):

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

**`needs:`** makes jobs sequential. **`if:`** skips a job or step. Both appeared in Lesson 7.

**Reusable workflows** (`on: workflow_call`) let IRIMS_API and IRIMS_App share one build definition. Worth it once you have two repos doing the same thing.

---

## Quick reference: the three commands you will use most

```
git push                       # triggers CI
git tag vX.Y.Z && git push origin vX.Y.Z   # triggers Release
gh run watch                   # (after installing GitHub CLI) follow a run from the terminal
```

Install the GitHub CLI once with `winget install GitHub.cli` (or the MSI from cli.github.com),
then `gh auth login`. After that `gh run list`, `gh run view --log`, and `gh pr checks` save a lot
of clicking.
