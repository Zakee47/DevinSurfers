<h1 align="center">DevinSurfers</h1>

<p align="center">
  <b>Running from AI Slop — a 3D endless runner starring Devin the otter.</b><br/>
  <sub>Native iOS game: SceneKit for the world, SwiftUI for the menu, HUD and results, swipes to dodge the AI Slop Bot.</sub>
</p>

<p align="center">
  <img alt="Swift 5" src="https://img.shields.io/badge/Swift-5-F05138?style=flat-square&logo=swift&logoColor=white"/>
  <img alt="iOS 17+" src="https://img.shields.io/badge/iOS-17%2B-111?style=flat-square&logo=apple&logoColor=white"/>
  <img alt="SceneKit" src="https://img.shields.io/badge/3D-SceneKit-0b3d91?style=flat-square"/>
  <img alt="SwiftUI" src="https://img.shields.io/badge/UI-SwiftUI-2563eb?style=flat-square&logo=swift&logoColor=white"/>
  <img alt="XcodeGen" src="https://img.shields.io/badge/project-XcodeGen-FFA140?style=flat-square"/>
  <img alt="XCTest: 10 tests" src="https://img.shields.io/badge/XCTest-10%20tests-66F2CC?style=flat-square"/>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="Animated illustration: Devin the otter runs down three subway lanes, jumps a striped barrier and collects ACU tokens while the AI Slop Bot chases" width="100%"/><br/>
  <sub>Animated SVG illustration of the core loop, drawn from the game's palette and obstacle set · not gameplay footage.</sub>
</p>

<p align="center">
  <a href="#the-game-loop-at-a-glance">Pipeline</a> ·
  <a href="#gameplay">Gameplay</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#tests">Tests</a> ·
  <a href="https://github.com/Zakee47/DevinSurfers/pull/1">Game source (PR #1)</a>
</p>

> [!NOTE]
> The game source is on the [`devin/1789659653-running-from-ai-slop`](https://github.com/Zakee47/DevinSurfers/tree/devin/1789659653-running-from-ai-slop) branch ([PR #1](https://github.com/Zakee47/DevinSurfers/pull/1)) and is not on `main` yet. File links below are pinned to commit [`776a392`](https://github.com/Zakee47/DevinSurfers/commit/776a392e9756f3a5e6ebaa4706489bd1c47246af).

---

## The problem

DevinSurfers is a Subway Surfers-style endless runner for iPhone. Devin the otter (orange fur, white muzzle, silver laptop) runs down three subway lanes while the world scrolls toward the camera. The player jumps barriers, rolls under "AI SLOP" signs, switches lanes around fences and trains, and collects ACU Tokens. A side graze sets the **AI Slop Bot** on Devin's tail for 6 seconds; a second hit while chased ends the run. Speed ramps from 6 to a cap of 30, and high score, banked tokens and rotating missions persist between launches.

## The game loop at a glance

```mermaid
flowchart LR
    classDef input fill:#09131F,stroke:#FFA140,color:#ffffff,stroke-width:1.5px
    classDef stage fill:#ffffff,stroke:#132438,color:#132438,stroke-width:1px
    classDef state fill:#132438,stroke:#132438,color:#66F2CC,stroke-width:1px
    classDef output fill:#FFA140,stroke:#09131F,color:#09131F,stroke-width:1.5px

    IN[("Swipes · double-tap<br/>keyboard in Simulator")]:::input
    GV["GameView<br/>SCNView + gestures"]:::stage

    subgraph LOOP["SceneKit frame loop (main queue)"]
      direction TB
      GS["GameScene<br/>speed ramp · camera · callbacks"]:::stage
      TM["TrackManager<br/>chunks · obstacles · tokens · AABB collisions"]:::stage
      PL["Player<br/>lanes · jump · roll · death"]:::stage
      CH["Chaser<br/>AI Slop Bot + drone"]:::stage
      GS --> TM
      GS --> PL
      GS --> CH
      TM -->|"token · power-up · stumble · crash"| GS
    end
    style LOOP fill:#eef5fc,stroke:#132438,color:#132438

    ST[("GameState<br/>score · tokens · missions<br/>UserDefaults")]:::state
    UI{{"SwiftUI<br/>Menu · HUD · Pause · Game over"}}:::output

    IN --> GV --> GS
    GS -->|"tick · events"| ST
    ST -->|"@Published"| UI
    UI -->|"start · pause · hoverboard"| ST
```

| Component | What it does |
| --- | --- |
| **App shell** | [`DevinSurfersApp`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/App/DevinSurfersApp.swift) launches [`RootView`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/App/RootView.swift), which keeps the 3D scene behind the menu, pause and game-over overlays. |
| **View + input** | [`GameView`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/GameView.swift) hosts the `SCNView`, maps swipes and double-tap to actions, and adds arrow / space / P key commands for the Simulator. |
| **Frame loop** | [`GameScene`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/GameScene.swift) is the `SCNSceneRendererDelegate`; it moves each frame onto the main queue, ramps speed, drives the camera and wires track callbacks to game rules. |
| **World** | [`TrackManager`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/TrackManager.swift) keeps Devin at z = 0 and streams recycled chunks (rails, side scenery, tunnels, obstacles, tokens, power-ups) toward the camera, then runs the AABB checks from [`Collision`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Collision.swift). |
| **Obstacles + pickups** | [`Obstacle`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Obstacle.swift) builds barriers, signs, fences, trains, flatbed ramps and the "AI SLOP" billboard; [`Collectible`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Collectible.swift) builds ACU Tokens and power-ups. |
| **Characters** | [`Player`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Player.swift) is the procedurally built otter with its laptop; [`Chaser`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Chaser.swift) is the red-eyed AI Slop Bot. |
| **State + missions** | [`GameState`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/GameState.swift) is the `ObservableObject` behind the UI and saves progress to `UserDefaults`; [`Missions`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Missions.swift) defines and rotates the mission pool. |
| **UI + audio** | [`MenuView`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/UI/MenuView.swift), [`HUDView`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/UI/HUDView.swift) and [`GameOverView`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/UI/GameOverView.swift) share [`ArcadeTheme`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/UI/ArcadeTheme.swift); [`Audio`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Sources/Game/Audio.swift) synthesises SFX with `AVAudioEngine` and adds haptics. |

---

## Gameplay

| Input | Touch | Simulator keyboard |
| --- | --- | --- |
| Change lane | Swipe left / right | ← / → |
| Jump | Swipe up | ↑ |
| Roll | Swipe down | ↓ |
| Hoverboard | Double-tap or HUD pill | Space |
| Pause | HUD button | P |

| Obstacle | How to get past |
| --- | --- |
| Striped low barrier · pole fence | Jump |
| Overhead "AI SLOP" sign | Roll under |
| Wooden fence / hazard board · "AI SLOP" billboard | Change lane |
| Stationary train | Change lane or jump onto the roof |
| Flatbed car | Run up the ramp |
| "AI SLOP EXPRESS" moving train | Change lane (cannot be climbed) |

**Power-ups:** Magnet (10 s), Jetpack (8 s), Super Sneakers (10 s), 2x Score (15 s) and Hoverboard pickups. A hoverboard lasts 30 s and absorbs one crash.

**Missions:** three are active at a time, starting with *Collect 50 ACU Tokens*, *Jump over 15 barriers* and *Run 1000m*. A completed mission banks 100 tokens and is swapped for a new one.

---

## Quick start

Requires macOS with Xcode and an iOS 17+ Simulator. The generated `DevinSurfers.xcodeproj` is committed, so [XcodeGen](https://github.com/yonaskolb/XcodeGen) is only needed after editing [`project.yml`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/project.yml).

```sh
git clone https://github.com/Zakee47/DevinSurfers.git
cd DevinSurfers
git checkout devin/1789659653-running-from-ai-slop   # until PR #1 is merged
open DevinSurfers.xcodeproj                          # then Run on an iPhone Simulator
```

Or build and launch from the command line:

```sh
xcodegen generate   # optional, regenerates the project from project.yml
xcodebuild -project DevinSurfers.xcodeproj -scheme DevinSurfers \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -derivedDataPath /tmp/dd CODE_SIGNING_ALLOWED=NO build

xcrun simctl boot "iPhone 17" || true
xcrun simctl install booted /tmp/dd/Build/Products/Debug-iphonesimulator/DevinSurfers.app
xcrun simctl launch booted com.zakee47.devinsurfers
```

In the Simulator, press Return on the menu to start a run.

## Tests

The `DevinSurfersTests` target has 10 XCTest cases across [`GameLoopThreadingTests`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Tests/GameLoopThreadingTests.swift), [`GameplayRegressionTests`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Tests/GameplayRegressionTests.swift) and [`PlayerPresentationTests`](https://github.com/Zakee47/DevinSurfers/blob/776a392e9756f3a5e6ebaa4706489bd1c47246af/Tests/PlayerPresentationTests.swift). They cover main-thread frame publishing across pause/resume, one-time reward banking, mission progress, token heights, roof and ramp movement, and Devin's run orientation.

```sh
xcodebuild -project DevinSurfers.xcodeproj -scheme DevinSurfers \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -parallel-testing-enabled NO CODE_SIGNING_ALLOWED=NO test
```
