# Using the GitHub Workflow

This page explains how the CI workflow in `.github/workflows/build-release.yml` works and how to use it.

## What it does

On every push to any branch, GitHub automatically:

1. Checks out the code
2. Configures the project with CMake (in `hello_world/`)
3. Builds the **Release** configuration
4. Runs `hello.exe` to verify it works
5. Uploads `hello.exe` as an artifact named `hello-release`

If every step succeeds, the run is marked green. If any step fails, the run stops and is marked red.

## How to trigger it

Just push:

```bash
git add .
git commit -m "Your message"
git push
```

## How to view the result

1. Open the repository on GitHub
2. Go to the **Actions** tab
3. Click the workflow run named **Build Release**
4. Click the job `build-release` to see the log of each step

A green check mark means success, a red cross means failure.

## How to download the built file

1. Open a finished run in the **Actions** tab
2. Scroll to the **Artifacts** section at the bottom
3. Click `hello-release` to download a zip containing `hello.exe`

Artifacts are temporary (90 days by default) and are not the same as a GitHub Release.

## How to re-run a workflow

Open the run in the **Actions** tab and click **Re-run all jobs** (or **Re-run failed jobs**).

## Run the same build locally

From the `hello_world` folder:

```bash
.\build_run.bat Release
```

Use `Debug` or omit the argument to build both configurations.

## Troubleshooting

| Problem | What to check |
|---|---|
| Workflow does not start | Make sure the file is at `.github/workflows/` and is pushed; check that Actions is enabled in repo Settings |
| Configure step fails | Check that `hello_world/CMakeLists.txt` exists and is valid |
| Run step fails | The program returned a non-zero exit code; check the log output |
| Upload step fails | The `path` must be the full path from the repo root: `hello_world/build/Release/hello.exe` |
