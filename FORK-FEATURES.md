# Our build of AX Edge Editor

Branch `djnesmith` tracks upstream `andras-k/ax-edge-editor` by merge (never rebase).
No code changes so far; what differs is how we build and sign it.

## Build differences

- **No `-p:Version`.** The assembly stays at 1.0.0, so the update check
  (`src/AxEdgeEditor.Core/Updates/ReleaseCheck.cs`, skipped for 1.0.0 in
  `src/AxEdgeEditor.App/Services/AppVersion.cs`) never runs and the app makes no network
  calls on its own. It would point at upstream's releases, not ours. The in-app label reads
  "dev"; Info.plist carries the real version from `make-app.sh`.
- **Links that open upstream's GitHub, on click only** (left as upstream has them): the Help
  menu (`src/AxEdgeEditor.App/Services/Links.cs`) and, since upstream 1.0.0, **Report a
  problem** in the status bar and Help menu (`src/AxEdgeEditor.App/Services/BugReport.cs`),
  which opens a new issue on upstream's repo in the browser with the version ("dev"), macOS
  version and unit firmware filled in. Nothing is sent unless you submit that page.
- **Signed with the Apple Development identity and the hardened runtime**, not ad hoc.
  The only entitlement is `com.apple.security.cs.allow-jit`: without it CoreCLR fails to
  start ("Failed to create CoreCLR, HRESULT: 0x80070008").
- **Telemetry off at build time:** `DOTNET_CLI_TELEMETRY_OPTOUT=1` and
  `AVALONIA_TELEMETRY_OPTOUT=1` (Avalonia.BuildServices honors it only when no Avalonia
  license on the machine requires telemetry).

- `CLAUDE.md` opens with a "This fork" section that replaces upstream's git workflow
  rules (pull requests, owner review, release-please, Wiki) for this fork. Keep it at the
  top through upstream merges.

## Rebuild

```sh
export DOTNET_CLI_TELEMETRY_OPTOUT=1 AVALONIA_TELEMETRY_OPTOUT=1 DOTNET_NOLOGO=1
export DOTNET_ROOT=/opt/homebrew/opt/dotnet/libexec
export DOTNET_ROLL_FORWARD=Major   # tests are net10.0; Homebrew's dotnet has only the 11 runtime
dotnet list src/AxEdgeEditor.App/AxEdgeEditor.App.csproj package --vulnerable --include-transitive
dotnet test AxEdgeEditor.slnx -c Release   # Core.Tests and App.Tests
dotnet publish src/AxEdgeEditor.App -c Release -r osx-arm64 --self-contained -p:DebugType=none -o build.noindex/publish
tools/macos/make-app.sh build.noindex/publish <version> "build.noindex/AX Edge Editor.app"
# re-sign: every file in Contents/MacOS (dylibs and managed .dll) with --options runtime,
# then Contents/MacOS/AxEdgeEditor.App and the bundle with --entitlements (allow-jit)
codesign --verify --deep --strict "build.noindex/AX Edge Editor.app"
ditto "build.noindex/AX Edge Editor.app" "/Applications/AX Edge Editor.app"
```

`build.noindex/` is kept out of file sync and search, and listed in `.git/info/exclude`.

## Checks after a merge

- `git diff <old>..upstream/master` for new network calls, `Process.Start`, native
  interop, `PackageReference` changes and build-script changes before building.
- The icon comes from upstream (`tools/icon/app-icon-1024.png`, turned into
  `Contents/Resources/AppIcon.icns` by `make-app.sh` since upstream 0.10.1).
