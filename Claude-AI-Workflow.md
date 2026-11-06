# Claude AI Workflow

Claude analyzes GitHub issues, proposes a solution, and opens a pull request after a person approves it. A person stays in control at two points: approving the solution and reviewing the PR.

1. [How the flow works](#how-the-flow-works)
2. [First-time setup](#first-time-setup)
3. [Using it after setup](#using-it-after-setup)
4. [Troubleshooting](#troubleshooting)

---

## How the flow works

| Step | Actor | What happens |
|---|---|---|
| 1 | User | Creates an issue |
| 2 | User | Adds the label `claude-analyze` |
| 3 | Claude | Reads the issue and source code, without changing any file |
| 4 | Claude | Comments the root cause and proposed solution, or asks questions |
| 5 | User | Reviews the comment, then adds the label `claude-approved` |
| 6 | Claude | Creates branch `fixbug/issue_<number>`, commits the fix, opens a PR |
| 7 | User | Reviews and merges the PR. The issue closes automatically |

Two workflow files implement this:

| File | Runs when | Can change code |
|---|---|---|
| `.github/workflows/claude-analyze.yml` | Label `claude-analyze` is added, or a reply contains `@claude` on an issue with that label | No |
| `.github/workflows/claude-fix.yml` | Label `claude-approved` is added | Yes |

---

## First-time setup

Do this once per repository. It needs admin access to the repository and a paid Claude plan. This guide uses Claude Pro with an OAuth token, so no API key is needed.

### 1. Install the Claude GitHub App

1. Open https://github.com/apps/claude
2. Click **Install** (or **Configure**)
3. Choose **Only select repositories**, select the repository, and confirm

### 2. Create a token

Run this in a terminal and sign in with your Claude account:

```bash
claude setup-token
```

The token starts with `sk-ant-oat01-` and is about 108 characters long.

Treat it like a password. Never paste it into a chat, an issue, a file, or a commit. If it is exposed, create a new one.

### 3. Clean the token

**This step matters.** The terminal can wrap a long token over two lines, so copying it may add a space or line break in the middle. GitHub then fails with `Not logged in`, even though the token looks correct.

1. Paste the token into Notepad and make sure it is on **one line**. Do not save the file.
2. Paste this command into PowerShell and press Enter. It waits at `Token:`.

   ```powershell
   $t = (Read-Host "Token") -replace '\s',''; "Length: $($t.Length)"; Set-Clipboard $t; Remove-Variable t
   ```

3. Copy the token from Notepad, paste it into PowerShell, and press Enter.
4. Check that `Length` is about `108`. The clean token is now in your clipboard, so do not copy anything else before the next step.

### 4. Save the token as a secret

1. Open **Repository → Settings → Secrets and variables → Actions**
2. Click **New repository secret** (or edit the existing one)
3. Name: `CLAUDE_CODE_OAUTH_TOKEN`
4. Secret: press Ctrl+V
5. Click **Add secret**
6. Close Notepad and choose **Don't Save**

### 5. Allow Actions to create pull requests

1. Open **Repository → Settings → Actions → General**
2. Under **Workflow permissions**, choose **Read and write permissions**
3. Tick **Allow GitHub Actions to create and approve pull requests**
4. Click **Save**

### 6. Create the labels

Open **Repository → Issues → Labels → New label** and create:

- `claude-analyze`
- `claude-approved`

### 7. Add the workflow files to `main`

Add `claude-analyze.yml` and `claude-fix.yml` to `.github/workflows/`, then merge them into `main` through a pull request.

They must be on `main`, because the `issues` and `issue_comment` events only use workflow files from the default branch. Nothing happens if they exist only on another branch.

### 8. Test it

Create a small issue and follow [Using it after setup](#using-it-after-setup). Setup is complete when Claude comments on the issue and opens a PR.

---

## Using it after setup

### 1. Create an issue

Open **Issues → New issue** and describe the branch, the current behavior, and the expected behavior. For example:

```
Branch: main
Current: display "hello world"
Expected: display "Hello, everyone!"
```

### 2. Ask Claude to analyze it

Add the label `claude-analyze`. In the **Actions** tab, **Claude Analyze Issue** starts running. **Claude Fix Issue** shows as skipped, which is expected.

### 3. Read Claude's comment

After a short time Claude posts the root cause and a proposed solution.

If Claude asks a question, reply in a comment that contains `@claude`. Claude then analyzes the issue again.

### 4. Approve the solution

Read the proposal carefully. If you agree, add the label `claude-approved`. Keep `claude-analyze` on the issue, there is no need to remove it.

Claude then creates the branch `fixbug/issue_<number>` and opens a PR into `main` containing `Fixes #<number>`.

### 5. Review and merge

1. Open the PR and review the changes
2. Wait for the `build-release` check to be green
3. Merge the PR. The issue closes automatically

### Good to know

- Only people with write access can trigger Claude
- Every run uses your Claude plan's usage limit. After approval, avoid writing `@claude` on the issue unless needed, because it starts a new analysis
- To analyze from the beginning again, remove `claude-analyze` and add it back
- Claude reads the code on `main`, so it cannot see a bug that exists only on another branch
- This repository is public. Anyone can write an issue or comment that tries to mislead Claude, so read the issue before adding a label and always review the PR

---

## Troubleshooting

### Workflow shows "skipped"

This is normal. Every label triggers both workflows, and each one only continues for its own label.

### Nothing happens after adding a label

- Check that the workflow files are on `main`
- Check that the label name is exactly `claude-analyze` or `claude-approved`

### Job fails with `Claude execution failed: result is_error:true`

This message does not show the real cause, and debug logging does not reveal it either. In `claude-analyze`, open the step **Show Claude error** in the job log to read the real message. `claude-fix.yml` does not have this step yet.

| Message | Meaning | Fix |
|---|---|---|
| `Not logged in` | The secret contains a space or line break | Repeat setup steps 3 and 4 |
| `401 Invalid bearer token` | The token is wrong, incomplete, or revoked | Create a new token, then repeat setup steps 3 and 4 |
| Usage limit message | The Claude plan limit is reached | Wait until the limit resets, then re-run |

### Re-run or add the label again?

| What changed | What to do |
|---|---|
| The secret | **Re-run jobs** works, because the secret is read on every run |
| A workflow file | Merge it into `main`, then remove and add the label again. **Re-run jobs** still uses the old commit |

### Test a token on your computer

1. Run this and paste the token at the `Token:` prompt:

   ```powershell
   $env:CLAUDE_CODE_OAUTH_TOKEN = (Read-Host "Token") -replace '\s',''
   ```

2. Confirm the length is about `108`. If it is empty or `0`, the test below would use your normal sign-in and prove nothing:

   ```powershell
   $env:CLAUDE_CODE_OAUTH_TOKEN.Length
   ```

3. Call Claude:

   ```powershell
   claude -p "say hi" --model claude-sonnet-5-5
   ```

4. Remove the variable:

   ```powershell
   Remove-Item Env:CLAUDE_CODE_OAUTH_TOKEN
   ```

This test removes whitespace before calling Claude, so a pass does **not** prove the secret on GitHub is clean. If the test passes but GitHub still fails, repeat setup steps 3 and 4.

If Claude replies but warns that the sign-in ends soon, the call did not use a long-lived token. Create one with `claude setup-token`.
