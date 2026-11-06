# Using the GitHub Workflow

1. [How to add a workflow](#1-how-to-add-a-workflow)
2. [How to block merging when the workflow fails](#2-how-to-block-merging-when-the-workflow-fails)
3. [How to create an issue and the handling process](#3-how-to-create-an-issue-and-the-handling-process)
4. [How to create a release](#4-how-to-create-a-release)

---

## 1. How to add a workflow

### Where to do it

In the repository itself (local code, then push to GitHub). Workflow files must be placed in this exact folder at the **repo root**:

```
.github/workflows/
```

### File name

```
.github/workflows/build-release.yml
```

The name can be anything, but the extension must be `.yml` or `.yaml`. Each file is one workflow.

### File content

```yaml
# Workflow name, shown in the Actions tab on GitHub
name: Build Release

# Trigger: run on every push to any branch
on:
  push:

jobs:
  # Job name (a workflow can have multiple jobs)
  build-release:
    # Windows virtual machine provided by GitHub (CMake and Visual Studio preinstalled)
    runs-on: windows-latest

    # All "run:" steps execute inside the hello_world directory by default
    # (CMakeLists.txt lives there, not at the repo root)
    # Note: this does not apply to "uses:" steps
    defaults:
      run:
        working-directory: hello_world

    # Steps run sequentially; if one fails, the job stops and is marked red
    steps:
      # Download the repository code onto the VM
      - uses: actions/checkout@v4

      # Generate the build files into the build directory
      - name: Configure
        run: cmake -S . -B build

      # Compile in Release mode
      - name: Build (Release)
        run: cmake --build build --config Release

      # Run the program to make sure the built binary works
      - name: Run
        run: .\build\Release\hello.exe

      # Save hello.exe as a temporary artifact (90 days), not a GitHub Release
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: hello-release
          path: hello_world/build/Release/hello.exe
```

### Purpose

On every push, GitHub automatically builds the **Release** configuration on a clean Windows machine, runs the program, and uploads `hello.exe`. If any step fails, the run is marked red. This catches build errors early, before the code is merged.

### How to check

Where: the **Actions** tab of the repository.

1. Commit and push the file: `git add .github && git commit -m "Add workflow" && git push`
2. Open the repo on GitHub and click the **Actions** tab
3. Click the run named **Build Release**, then the job `build-release` to see the log of each step
4. A green check means success, a red cross means failure
5. To download the built file, scroll to **Artifacts** at the bottom of the run page and click `hello-release`

The run also appears next to each commit (green check or red cross) in the commit list and in pull requests.

---

## 2. How to block merging when the workflow fails

By default GitHub only *reports* red or green, it does not stop anyone from merging. To block merging you must add a **branch protection rule** (or ruleset) on `main`.

### Where to do it

On GitHub, in the repository settings (requires admin permission):

**Repository → Settings → Branches → Add branch ruleset** (or **Add classic branch protection rule**)

### Steps

1. Give the rule a name and set the target branch to `main`
2. Enable **Require a pull request before merging**
3. Enable **Require status checks to pass before merging**
4. In the search box, add the check named `build-release` (the **job** name, not the workflow name)
5. Save the rule

### Result

On a pull request into `main`, the **Merge** button is disabled while the `build-release` check is red or still running, and enabled once it is green.

### Notes

- The check only appears in the search box after the workflow has run at least once
- Private repositories on the Free plan do not support branch protection; public repos do
- Admins can still bypass the rule unless **Do not allow bypassing the above settings** is enabled

---

## 3. How to create an issue and the handling process

### Creating an issue

Where: on GitHub, **Repository → Issues → New issue**
(https://github.com/hoanglong1412/AI_Workflow/issues/new)

1. Enter a **title** that describes the problem specifically, e.g. `Fix failing Build Release workflow (compile error in main.cpp)`. No code or prefix is needed, GitHub assigns a unique number (e.g. `#3`) automatically.
2. Write the **body**: description, cause (if known), proposed fix, and acceptance criteria. Screenshots can be pasted directly.
3. Set **Assignees** (who handles it) and **Labels** (e.g. `bug`, `enhancement`) in the right-hand column.
4. Click **Submit new issue**.

Suggested body template:

```
## Description
What is wrong or what is requested.

## Cause
(if known)

## Fix
What should be changed.

## Acceptance criteria
- Workflow passes (green)
- Expected behavior is verified
```

### Handling process

1. **Create the issue** with a clear description and acceptance criteria
2. **Assign** it to the person who will work on it
3. **Create a branch from `main`** named with the issue number, e.g. `fixbug/issue_3`. One branch per issue
4. **Fix and test locally**, e.g. run `.\build_run.bat Release` in `hello_world`
5. **Commit and push** the branch. The workflow runs automatically, check the result in the **Actions** tab
6. **Open a Pull Request into `main`** and write `Fixes #<issue number>` in the commit message or PR description to link it to the issue
7. **Wait for the `build-release` check to be green** (and a review if used). If branch protection is enabled, Merge stays disabled until it is green
8. **Merge the PR**. The issue is closed automatically because of `Fixes #<number>`
9. **Clean up**: delete the merged branch and pull the latest `main` locally

Notes:
- `Fixes #<number>` only auto-closes the issue when the PR is merged into the default branch (`main`)
- If the PR shows "Can't automatically merge", resolve the conflicts first

---

## 4. How to create a release

A **Release** is an official, versioned publication of the software, shown in the **Releases** section on the repo home page. It is tied to a git tag (e.g. `v1.0.0`) and can include downloadable files such as `hello.exe`. Unlike a workflow artifact (temporary, 90 days, login required), a release is kept permanently and is public if the repo is public.

### Before you start

- All fixes are merged into `main`
- The `Build Release` workflow on `main` is green
- You have the file to attach: `hello.exe` from the workflow artifact `hello-release` (Actions tab → run → Artifacts) or from `hello_world\build\Release\hello.exe` built locally

### Where to do it

On GitHub: **Repository → Releases → Create a new release**
(https://github.com/hoanglong1412/AI_Workflow/releases/new)

### Steps (GitHub web UI)

1. Open the **new release** page
2. In **Choose a tag**, type `v1.0.0` and select **Create new tag: v1.0.0 on publish**
3. Set **Target** to `main`
4. Enter a **Release title** (e.g. `v1.0.0`) and a description. **Generate release notes** can list the changes automatically
5. Drag and drop `hello.exe` into **Attach binaries by dropping them here**
6. Click **Publish release**

### Alternative: create the tag from the command line

```bash
git checkout main
git pull
git tag v1.0.0
git push origin v1.0.0
```

Then open the Releases page, choose the existing tag `v1.0.0` and continue from step 4 above.

### How to check

- The release appears in the **Releases** section on the right side of the repo home page and at https://github.com/hoanglong1412/AI_Workflow/releases
- The attached `hello.exe` is listed under **Assets**

### Notes

- Use the format `vMAJOR.MINOR.PATCH` for tags (e.g. `v1.0.0`, `v1.0.1`, `v1.1.0`)
- Do not delete or move a tag after it has been published
- The attached file is added manually, so make sure it is the **Release** build
