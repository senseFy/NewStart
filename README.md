# NewStart

A minimal, launch-ready blank iOS app template built with modern Apple/Xcode defaults and Swift 6 concurrency best practices — designed so you (or any AI coding agent) can spin up a clean, runnable iOS project in one step.

## Bootstrap a New App with an AI Agent

Copy one of the prompts below to your AI coding agent and replace the `<placeholders>`. The agent will follow [AGENTS.md](AGENTS.md) to copy without template history, rename all targets/identifiers, verify zero leftovers, build, test, and launch on an available iOS Simulator.

### Prompt (English)

```text
Use https://github.com/senseFy/NewStart as a template (strictly following its AGENTS.md) to initialize a new blank iOS app at <~/projects/MyApp>:
- App name: <MyApp> (if the visible display name differs, set it to <Display Name>)
- Bundle Identifier: <com.example.myapp>
- Minimum iOS version: <iOS 18.0>

After setup, run build and all unit/UI tests, install and launch the app on an available iPhone Simulator (bring the Simulator window to the front and capture a screenshot to confirm rendering), and create the initial git commit.
```

### Prompt (中文)

```text
请使用 https://github.com/senseFy/NewStart 作为模板（严格按照仓库里的 AGENTS.md 执行），在 <~/projects/MyApp> 下初始化一个新的空白 iOS App：
- App 名称：<MyApp>（如显示名不同，单独设为 <显示名>）
- Bundle Identifier：<com.example.myapp>
- 最低系统版本：<iOS 18.0>

完成后请在本机跑通 build 和全部测试，在可用 iPhone 模拟器上 launch 并打开模拟器窗口（附首屏截图确认渲染正常），同时为新项目做好初始 git commit。
```

**Optional one-liners you can append:**
- iPhone-only: `Set TARGETED_DEVICE_FAMILY to 1 (iPhone only).` / `仅支持 iPhone（TARGETED_DEVICE_FAMILY 改为 1）。`
- Create a remote repo: `Once verified, create a private GitHub repository via gh and push main.` / `验证通过后，用 gh 创建 private 仓库并推送。`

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

## Local Quick Start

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

For the full rename checklist, Xcode compatibility notes, and simulator launch workflow (including Xcode 27 `DeviceHub.app` vs `Simulator.app`), see [AGENTS.md](AGENTS.md).
