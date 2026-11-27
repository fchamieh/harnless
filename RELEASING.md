# Releasing harnless

A release is five things: a version bump, a pair of commits, a tag, three binaries in `dist/`,
and one notes file. `dist/` is gitignored, so only the commits and the tag land in the repo.

Short form:

1. Bump `VERSION` in `harnless_core/config.py`
2. Commit the work, then commit the bump alone as `release: X.Y.Z`; tag `vX.Y.Z`
3. `python tests.py` (with the right git on PATH)
4. `python build.py` (Windows), `python build.py --target linux`, and
   `.build-venv/bin/python build.py` (macOS arm64) → rename the three artifacts
5. Verify all three binaries; run the suite in the builder container
6. Write `dist/RELEASE-X.Y.Z.md`; delete the scratch files

## 1. Pick the version

- Any `feat:` since the last release → minor (`1.11.0` → `1.12.0`)
- Only `fix`/`refactor`/`chore` → patch (`1.11.0` → `1.11.1`)

## 2. Commits and tag

- Conventional-commit style, as in `git log --oneline`
  (e.g. `fix: a 'model not found' rejection lists the server's models and points at --model`).
- The `release:` commit must contain **only** the version bump. When the work also touched
  `config.py`, revert the `VERSION` line temporarily, commit the work, re-apply the bump,
  then commit `release: X.Y.Z`.
- Tag the release commit: `git tag vX.Y.Z`.

## 3. Test before building

`python tests.py` — about a minute; the expected result on the Windows host is
`OK (skipped=8)` (the pty/raw-mode/TTY and Linux-shell tests). On the macOS host it is
`OK (skipped=4)` — the Windows/PowerShell-only tests — but only with a `python` on PATH
(macOS ships `python3` only, and the shell tests invoke `python`); see the shim in §7.

**Gotcha — which git is on PATH.** `TestGitignoreAgainstGit` diffs harnless's engine against
the *installed* git. This machine has two gits: cmder's 2.45.1
(`X:\Software Installers\cmder_with_git\vendor\git-for-windows`) which precedes the real
install (`C:\Program Files\Git`, 2.55.x) on PATH. Old git matches an embedded `**`
(e.g. `O**/S.txt`) across directories; new git treats it like `*` — so the suite fails
against 2.45.1 with a star-case mismatch. Prepend the real one:

```powershell
$env:PATH = "C:\Program Files\Git\cmd;" + $env:PATH
```

## 4. Build

- **Windows**: `python build.py` → `dist/harnless.exe` (Nuitka onefile, MSVC `cl`).
- **Linux**: `python build.py --target linux` → `dist/harnless`, cross-built in the
  `harnless-builder` image (built once with `podman build -t harnless-builder .`).
- **macOS (arm64)**: on the Mac, `.build-venv/bin/python build.py` → `dist/harnless`
  (Nuitka onefile, `clang`). The system `/usr/bin/python3` is 3.9 and has no Nuitka, so use
  the venv interpreter. Nuitka never cross-compiles, so the build must run on an arm64 Mac
  and the result is arm64 only.

All three take a few minutes; run them in the background and poll the log. Nuitka's stdout is
block-buffered when redirected, so an empty build log mid-build is normal.

**Gotcha — macOS deployment floor.** Nuitka takes the minimum macOS version from the Python
it compiles against (`otool -l` on the interpreter), not from `MACOSX_DEPLOYMENT_TARGET` —
setting the variable changes nothing. The Homebrew `python@3.14` binary and all of its
bundled extension modules are `minos 26.0`, so the current binary requires macOS 26+ on
arm64. Building with a python.org or python-build-standalone Python would lower the floor if
that ever matters.

**Gotcha — podman machine.** The WSL machine is often stopped: `podman machine start`
before the Linux build.

**Gotcha — stale build dir.** A `dist/harnless.build` left by a previous *container* build
breaks the next one: Nuitka cannot unlink its `.obj` files on the Windows mount
(`PermissionError [Errno 13]`). Delete `dist/harnless.build` (and any
`nuitka-crash-report.xml`) from the Windows side before re-running.

## 5. Rename the artifacts

```powershell
Copy-Item dist/harnless.exe dist/harnless-X.Y.Z-windows-amd64.exe
Copy-Item dist/harnless     dist/harnless-X.Y.Z-linux-amd64
```

On the Mac (the Linux binary is copied on the Windows host):

```bash
cp dist/harnless dist/harnless-X.Y.Z-macos-arm64
```

Leave the unversioned names (local dev builds) and the old versioned files in place.

## 6. Verify all three binaries

For each:

- `--version` prints `harnless X.Y.Z`.
- A run against a dead endpoint — `--prompt hi --api-url http://127.0.0.1:9/v1/chat/completions`
  — shows the banner and session journal, streaming falls back to non-streaming, ends with a
  clean connection error, exit code 1, no traceback.
- When the release changed an error path, exercise it too — e.g. against a tiny stub
  `http.server` that answers `/v1/models` and rejects `/v1/chat/completions`.

The Linux binary cannot run on the host; run it inside the builder image, which has glibc:

```powershell
podman run --rm -v "<repo>:/src" -w /src harnless-builder bash /src/verify.sh
```

the repo mount makes `dist/` and any helper script visible inside.

On macOS the binary runs directly on the build machine; additionally check it is the
expected shape:

```bash
file dist/harnless            # Mach-O 64-bit executable arm64
otool -l dist/harnless | grep minos   # 26.0 today — the deployment floor
otool -L dist/harnless        # only /usr/lib/libSystem.B.dylib, no Homebrew paths
```

**Gotcha — CRLF scripts.** A bash script written on Windows is CRLF, and the container then
fails in mangled ways (a trailing `\r` rides along with arguments — argparse reports
"unrecognized arguments: `--version`" when it was really `--version\r`; `sleep` and `set`
complain about invalid options). Convert the script to LF before running it.

## 7. Test runs for the notes table

Container:

```powershell
podman run --rm -v "<repo>:/src" -w /src harnless-builder python tests.py
```

expected: `OK (skipped=4)` — the Windows/PowerShell-only tests.

macOS host:

```bash
mkdir -p /tmp/harnless-shim
ln -sf "$PWD/.build-venv/bin/python" /tmp/harnless-shim/python
PATH="/tmp/harnless-shim:$PATH" .build-venv/bin/python tests.py
```

expected: `OK (skipped=4)`.

**Gotcha — no `python` on macOS.** Without the shim the shell tests fail in bulk
(17 failures, 1 error) with `/bin/sh: python: command not found`: the suite runs `python` in
its shell tests, and macOS only provides `python3`.

## 8. Write `dist/RELEASE-X.Y.Z.md`

Follow the shape of the previous `RELEASE-*.md` files:

- a one-paragraph intro: what changed since the last version;
- one section per change: the complaint it answers, how it works, a sample of the output;
- an **Artifacts** table: `file | size | sha256 | built with` — sizes from the filesystem,
  hashes from `Get-FileHash -Algorithm SHA256` on Windows and `shasum -a 256` on macOS, the
  compiler line from the build log (e.g. `Nuitka-Scons: Backend C compiler: cl (cl 14.5)`,
  `clang (clang 21.0.0)` for the macOS build);
- a verification paragraph stating exactly what was run on each binary;
- a **Tests** section: the total with the previous version's count in parentheses, then an
  environment table (builder container with its Python/git versions, Windows host with its
  Python/git versions, the macOS host with its Python/Nuitka/clang/git versions, and the
  skip counts with what they skip).

## 9. Clean up and final state

Delete the scratch: build logs, verify scripts, stub servers, `nuitka-crash-report.xml`.
`git status` must be clean, and the log must read:

```
release: X.Y.Z        ← vX.Y.Z
fix: … / feat: …
…
```
