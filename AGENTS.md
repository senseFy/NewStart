# AGENTS.md

Instructions for AI coding agents working in this repository or using it as a template to bootstrap a new iOS app.

## Repository Profile

- **Baseline**: Standard SwiftUI blank iOS app aligned with Xcode 26/27 defaults and Swift 6 best practices.
- **Project format**: Native `.xcodeproj` with Xcode 16+ Buildable Folders (`objectVersion = 77`, `PBXFileSystemSynchronizedRootGroup`) — adding or removing source/resource files inside target folders does not require editing `project.pbxproj`.
- **Targets**:
  - `NewStart` (`saien.newstart`) — iOS SwiftUI App (`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`)
  - `NewStartTests` (`saien.newstartTests`) — Unit tests using Swift Testing (`@Test`, `#expect`)
  - `NewStartUITests` (`saien.newstartUITests`) — UI tests using XCTest
- **Key settings**: `IPHONEOS_DEPLOYMENT_TARGET = 18.0` (inherited from Project level by all 3 targets), `TARGETED_DEVICE_FAMILY = "1,2"` (iPhone + iPad), `SWIFT_VERSION = 6.0`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`, `SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES`, `GENERATE_INFOPLIST_FILE = YES`, `ENABLE_USER_SCRIPT_SANDBOXING = YES`.

## Environment & Compatibility Check

Run `xcodebuild -version` before building:

- **Xcode 26 / 27+**: Supported out of the box.
- **Xcode 16.x**: Remove `SWIFT_APPROACHABLE_CONCURRENCY` and `SWIFT_DEFAULT_ACTOR_ISOLATION` from `project.pbxproj` (those keys require Swift 6.2 / Xcode 26+).
- **Xcode 15 or older**: Not supported (`objectVersion = 77` and `PBXFileSystemSynchronizedRootGroup` require Xcode 16+).

## Using This Repo as a Template

When asked to initialize a new app (`<AppName>`, `<bundleId>`) from this template:

1. **Choose valid identifiers**:
   - `<AppName>` must be a valid Swift module/type identifier (ASCII letters/digits, no spaces or hyphens, e.g., `FocusTimer`). If the visible app name needs spaces or non-ASCII characters, set `INFOPLIST_KEY_CFBundleDisplayName` on the app target while keeping `<AppName>` clean.
   - `<bundleId>` should be reverse-DNS (e.g., `com.example.focustimer`). Test targets automatically become `<bundleId>Tests` and `<bundleId>UITests`.
2. **Copy cleanly (do not inherit template history)**:
   - Copy all files except `.git` into the destination directory, then run `git init`.
3. **Rename directories and files** (4 directories, 4 files):
   - `NewStart/` -> `<AppName>/`
   - `NewStartTests/` -> `<AppName>Tests/`
   - `NewStartUITests/` -> `<AppName>UITests/`
   - `NewStart.xcodeproj/` -> `<AppName>.xcodeproj/`
   - `<AppName>/NewStartApp.swift` -> `<AppName>/<AppName>App.swift`
   - `<AppName>Tests/NewStartTests.swift` -> `<AppName>Tests/<AppName>Tests.swift`
   - `<AppName>UITests/NewStartUITests.swift` -> `<AppName>UITests/<AppName>UITests.swift`
   - `<AppName>.xcodeproj/xcshareddata/xcschemes/NewStart.xcscheme` -> `<AppName>.xcodeproj/xcshareddata/xcschemes/<AppName>.xcscheme`
4. **Replace text tokens (order matters)**:
   - First replace `saien.newstart` -> `<bundleId>` in `<AppName>.xcodeproj/project.pbxproj` (covers app, `Tests`, and `UITests` in Debug & Release).
   - Then replace `NewStart` -> `<AppName>` across:
     - `<AppName>.xcodeproj/project.pbxproj`
     - `<AppName>.xcodeproj/xcshareddata/xcschemes/<AppName>.xcscheme`
     - `<AppName>/<AppName>App.swift`
     - `<AppName>Tests/<AppName>Tests.swift`
     - `<AppName>UITests/<AppName>UITests.swift`
5. **Optional project adjustments** (in `project.pbxproj`):
   - **Deployment target**: Update `IPHONEOS_DEPLOYMENT_TARGET` in Project Debug & Release only (all 3 targets inherit it).
   - **Device family**: Change `TARGETED_DEVICE_FAMILY` from `"1,2"` to `"1"` if iPhone-only.
6. **Verify zero leftovers and valid pbxproj**:
   ```bash
   find . -not -path './.git/*' -iname '*newstart*'
   grep -rni 'newstart' --exclude-dir=.git --exclude='AGENTS.md' --exclude='README.md' .
   plutil -lint <AppName>.xcodeproj/project.pbxproj
   xcodebuild -project <AppName>.xcodeproj -list
   ```
7. **Clean up docs for the new app**:
   - Update `README.md` to describe `<AppName>`, and remove this template instantiation section from `AGENTS.md` (or replace it with app-specific agent guidelines).

## Build, Test, and Simulator Launch

Never hardcode simulator device names (e.g., `iPhone 17`). Always discover a compatible device dynamically:

```bash
# 1. Inspect available simulators and pick a Booted or latest available iPhone
#    whose iOS runtime >= IPHONEOS_DEPLOYMENT_TARGET (18.0)
xcrun simctl list devices available

SIM_ID="<chosen-simulator-udid>"
DERIVED="/tmp/<AppName>-DerivedData"

# 2. Build for the chosen simulator
xcodebuild -project <AppName>.xcodeproj \
  -scheme <AppName> \
  -destination "id=$SIM_ID" \
  -derivedDataPath "$DERIVED" \
  build

# 3. Run unit & UI tests (disable parallel cloning to avoid shutting down an already-booted simulator)
xcodebuild -project <AppName>.xcodeproj \
  -scheme <AppName> \
  -destination "id=$SIM_ID" \
  -derivedDataPath "$DERIVED" \
  -parallel-testing-enabled NO \
  test

# 4. Boot, install, and launch the app
xcrun simctl boot "$SIM_ID" 2>/dev/null || true
xcrun simctl bootstatus "$SIM_ID" -b
xcrun simctl install "$SIM_ID" "$DERIVED/Build/Products/Debug-iphonesimulator/<AppName>.app"
xcrun simctl launch --terminate-running-process "$SIM_ID" "<bundleId>"
```

### Opening the Simulator GUI Window

Xcode 27 replaced `Simulator.app` with `DeviceHub.app`. Detect which app exists on the host:

```bash
XCODE_DEV=$(xcode-select -p)
if [ -d "$XCODE_DEV/../Applications/DeviceHub.app" ]; then
  open -a "$XCODE_DEV/../Applications/DeviceHub.app"
elif [ -d "$XCODE_DEV/Applications/Simulator.app" ]; then
  open -a "$XCODE_DEV/Applications/Simulator.app" --args -CurrentDeviceUDID "$SIM_ID"
fi
```

Note: In Xcode 27 `DeviceHub.app`, if a stale window for a deleted simulator shows `Loading…`, make sure the booted device matching `$SIM_ID` is selected in the Devices sidebar. To verify rendering headlessly, capture a screenshot:

```bash
xcrun simctl io "$SIM_ID" screenshot /tmp/<AppName>-launch.png
```
