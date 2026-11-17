# Blender on the command line and in CI

Status legend: **verified** = run against Blender 5.2.3 LTS on macOS (Apple silicon) during skill authoring;
**unverified** = from documentation or convention, check against the pinned version before relying on it.

## Binary locations

| OS | Typical binary | Status |
| --- | --- | --- |
| macOS | `/Applications/Blender.app/Contents/MacOS/Blender` | verified |
| Linux | `<extract dir>/blender-<version>-linux-x64/blender` from the official `.tar.xz` | unverified |
| Windows | `C:\Program Files\Blender Foundation\Blender <major.minor>\blender.exe` or the portable zip | unverified |

- Prefer the official archive extracted to a project-local or cache folder over distro, Snap or Steam packages: those
  update on their own and break the pin.
- On Windows call `blender.exe`, not a launcher that detaches from the console; you need its stdout and exit code
  (unverified, check with a failing script).
- Let the wrapper accept an override (for example `BLENDER_BIN`) so each machine can point at its own install.

## Flags

| Flag | Why |
| --- | --- |
| `--background` (`-b`) | No UI. Required for scripted runs and CI. |
| `--factory-startup` | Ignore the user's startup file and preferences, so add-ons and settings cannot change output. |
| `--python-exit-code 1` | Exit 1 when the script raises. Without it a traceback still exits 0 (verified). |
| `--python <file>` | Run the script. Put it after the flags above. |
| `--` | Everything after it is left for the script in `sys.argv`. |
| `--version` | First line is `Blender 5.2.3 LTS` (verified); parse the number from it. |
| `--python-use-system-env` | Let Python read env vars such as `PYTHONPATH`, `PYTHONHASHSEED` (verified). Avoid unless needed. |
| `--threads N` | Limit worker threads. Did not fix the non-deterministic primitive described in `determinism.md`. |

Order matters: Blender processes arguments left to right, so `--background` and `--factory-startup` come before
`--python`.

## A POSIX wrapper (pattern)

```sh
#!/bin/sh
# tools/blender: run the pinned Blender headless with factory settings.
ROOT=$(cd "$(dirname "$0")/.." && pwd)
. "$ROOT/tools/versions.env"                 # defines BLENDER_VERSION, BLENDER_DEFAULT_BIN
BIN=${BLENDER_BIN:-$BLENDER_DEFAULT_BIN}
[ -x "$BIN" ] || { echo "blender: not found at $BIN (set BLENDER_BIN)" >&2; exit 127; }
if [ "${1:-}" = "--raw" ]; then shift; exec "$BIN" "$@"; fi
have=$("$BIN" --version 2>/dev/null | sed -n '1s/^Blender \([0-9.]*\).*/\1/p')
if [ "$have" != "$BLENDER_VERSION" ] && [ -z "${BLENDER_ALLOW_VERSION_MISMATCH:-}" ]; then
  echo "blender: expected $BLENDER_VERSION, found $have" >&2; exit 3
fi
exec "$BIN" --background --factory-startup --python-exit-code 1 "$@"
```

This shape was used for the verification runs behind this skill. A mismatch override exists for experiments only;
outputs made under it are not reproducible artefacts and must not be committed as such.

PowerShell equivalent for Windows (unverified):

```powershell
$bin = $env:BLENDER_BIN; if (-not $bin) { $bin = "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" }
$have = ((& $bin --version | Select-Object -First 1) -replace '^Blender ([0-9.]+).*','$1')
if ($have -ne $env:BLENDER_VERSION -and -not $env:BLENDER_ALLOW_VERSION_MISMATCH) { exit 3 }
& $bin --background --factory-startup --python-exit-code 1 @args; exit $LASTEXITCODE
```

## Arguments after `--`

```python
argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
args = argparse.ArgumentParser(prog="gen").parse_args(argv)
```

`argparse` errors call `sys.exit(2)`, which Blender passes through as exit code 2 (verified with `sys.exit(2)`).
Pass paths as absolute paths; the working directory is wherever the caller ran the wrapper.

## Logs

- Blender prints its own lines (`Blender 5.2.3 LTS (hash ... built ...)`, `Blender quit`) and the exporter's warnings
  to stdout. Give your own lines a fixed prefix (`[gen]`) and grep for them.
- Keep the whole log for failed runs. Do not treat "no traceback in the log" as success; use the exit code.
- The glTF exporter has an `export_loglevel` option (default -1); leave it unless debugging.

## Exit-code contract (suggested)

| Code | Meaning |
| --- | --- |
| 0 | Built, validated, exported |
| 1 | Uncaught exception (bug) |
| 2 | Bad arguments (argparse) |
| 3 | Version mismatch (wrapper) |
| 4+ | Validation failure, chosen by the project and documented with the generator |
| 127 | Binary not found (wrapper) |

## CI job (pattern, unverified)

1. Restore a cache keyed by the pinned version; on a miss, download the official archive and check its SHA-256
   against a value stored in the repository. Never download "latest".
2. Run the wrapper with `BLENDER_BIN` pointing at the cached binary. Background mode needs no display for modelling and
   export; rendering needs a GPU or a software path and is out of scope here.
3. Regenerate every manifest entry, then regenerate again in a second job step (new process) and compare hashes.
4. Compare against committed hashes or the committed validation report; fail on any difference that the change did not
   intend.
5. Upload the validation report and logs as artefacts.

Sketch (GitHub Actions syntax, unverified):

```yaml
- uses: actions/cache@v4
  with: { path: ~/.cache/blender, key: blender-${{ env.BLENDER_VERSION }}-linux-x64 }
- run: tools/fetch-blender.sh          # downloads + sha256 check when the cache is empty
- run: BLENDER_BIN=~/.cache/blender/blender tools/build-assets.sh --out build/run1
- run: BLENDER_BIN=~/.cache/blender/blender tools/build-assets.sh --out build/run2
- run: diff <(cd build/run1 && sha256sum *.glb) <(cd build/run2 && sha256sum *.glb)
```

Determinism across operating systems or CPU architectures is not established; compare hashes within one platform
and keep the CI platform fixed, or compare validation reports (counts, bounds) instead of bytes across platforms.
