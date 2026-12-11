<h1 align="center">DevinSurfers</h1>

<p align="center"><b>Running from AI Slop</b><br><sub>A 3D endless runner starring Devin the otter, built with SwiftUI and SceneKit.</sub></p>

![Gameplay overview graphic: change lanes, dodge obstacles, and chase a high score](docs/readme/overview.jpg)

## ▍Play the run

Swipe left or right to change lanes, up to jump, and down to roll. Pick up power-ups and use a hoverboard to shield yourself from one crash. Missions give you something to chase besides your high score.

```mermaid
flowchart LR
    A["Swipe or tap"] --> B["SceneKit game loop"]
    B --> C["Dodge obstacles and collect pickups"]
    C --> D["Score and mission progress"]
```

## ▍Run it on iOS

The [gameplay branch](https://github.com/Zakee47/DevinSurfers/tree/devin/1789659653-running-from-ai-slop) contains the Xcode project. On macOS, clone it and open the project:

```sh
git clone --branch devin/1789659653-running-from-ai-slop https://github.com/Zakee47/DevinSurfers.git
open DevinSurfers/DevinSurfers.xcodeproj
```

Select the `DevinSurfers` scheme and an iOS 17+ simulator or device, then run. The gameplay branch also contains regression tests under `Tests/`. No gameplay recording is included: the iOS app could not run in the Linux capture environment.
