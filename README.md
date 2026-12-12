# NewStart

A minimal, launch-ready blank iOS app configured with modern Apple/Xcode defaults and Swift 6 concurrency best practices. Designed to work cleanly both as a starting point and as a reusable template (including for AI coding agents).

## Highlights

- **SwiftUI App Lifecycle** (`NewStartApp.swift` + `ContentView.swift` + `Assets.xcassets` with Any / Dark / Tinted iOS 18+ `AppIcon` slots and `AccentColor`)
- **Xcode 16+ Buildable Folders** (`objectVersion = 77`, `PBXFileSystemSynchronizedRootGroup`) — zero `.pbxproj` noise when adding or moving files
- **Modern Swift 6 Concurrency** — `SWIFT_VERSION = 6.0`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`, `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` (app target), `SWIFT_UPCOMING_FEATURE_MEMBER_IMPORT_VISIBILITY = YES`
- **iOS 18.0+ Universal** (iPhone & iPad, single source of truth at Project level)
- **Modern Testing** — Swift Testing unit tests (`NewStartTests`) + XCTest UI tests (`NewStartUITests`) wired to the shared `NewStart` scheme
- **Zero third-party build dependencies** — pure Xcode project (`GENERATE_INFOPLIST_FILE = YES`, `ENABLE_USER_SCRIPT_SANDBOXING = YES`, String Catalog symbols enabled)

## Requirements

- **Xcode 26+** (verified on Xcode 27.2 / Swift 6.4.2; see [AGENTS.md](AGENTS.md) if targeting Xcode 16.x)
- An available iOS 18.0+ Simulator runtime

## Quick Start

Open in Xcode:

```bash
open NewStart.xcodeproj
```

Build and test from the command line (pick an available iPhone UDID from `xcrun simctl list devices available`):

```bash
xcodebuild -project NewStart.xcodeproj \
  -scheme NewStart \
  -destination 'id=<SIMULATOR_UDID>' \
  test
```

## Using as a Template

For the complete rename checklist, Xcode compatibility notes, and automated simulator build/launch workflow (for both humans and AI agents), see [AGENTS.md](AGENTS.md).
