# Unreal Essential Suite

> Modular, production-ready C++ & Blueprint plugins for **Unreal Engine 5.8+**. Engineered for multiplayer replication, data-driven architecture, and rapid game development — all 8 plugins verified with **124 passing headless automation tests**.

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)
[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8%2B-black.svg?logo=unrealengine)](https://www.unrealengine.com)
[![Verified Tests](https://img.shields.io/badge/Tests-124%20Passing-brightgreen.svg)]()

---

## Suite Repositories

Each plugin is independently maintained, versioned (`v1.0.0`), and packaged with clean `Source/` and pre-compiled Win64 Editor binaries (`.dll` + `.modules`, zero `.pdb`).

| Plugin | Category | Target UE | Architecture | Repository |
| :--- | :--- | :---: | :---: | :--- |
| **Plugin-CharacterLocomotionSystem** | Locomotion & Parkour | 5.8+ | Replicated C++ / CMC (`6/6` tests) | [1SHAMAY1/Plugin-CharacterLocomotionSystem](https://github.com/1SHAMAY1/Plugin-CharacterLocomotionSystem) |
| **Plugin-EnhancedCameraSystem** | Dynamic Camera Stack | 5.8+ | Data-Driven Modifier Stack (`8/8` tests) | [1SHAMAY1/Plugin-EnhancedCameraSystem](https://github.com/1SHAMAY1/Plugin-EnhancedCameraSystem) |
| **Plugin-GameplayQuestFramework** | Quest State Machine | 5.8+ | Zero-Tick GameplayTags (`33/33` tests) | [1SHAMAY1/Plugin-GameplayQuestFramework](https://github.com/1SHAMAY1/Plugin-GameplayQuestFramework) |
| **Plugin-GameplayInteractionFramework** | Contextual Interactions | 5.8+ | Authoritative RepNotify (`40/40` tests) | [1SHAMAY1/Plugin-GameplayInteractionFramework](https://github.com/1SHAMAY1/Plugin-GameplayInteractionFramework) |
| **Plugin-GameplayInventoryFramework** | Replicated Inventory | 5.8+ | FFastArray / MassEntity (`13/13` tests) | [1SHAMAY1/Plugin-GameplayInventoryFramework](https://github.com/1SHAMAY1/Plugin-GameplayInventoryFramework) |
| **Plugin-CommonFrontendUI** | CommonUI Menus & Navigation | 5.8+ | CommonUI / EnhancedInput (`8/8` tests) | [1SHAMAY1/Plugin-CommonFrontendUI](https://github.com/1SHAMAY1/Plugin-CommonFrontendUI) |
| **Plugin-ValidateAllAssets** | Asset Quality & Linting | 5.8+ | Incremental Editor Auditor (`11/11` tests) | [1SHAMAY1/Plugin-ValidateAllAssets](https://github.com/1SHAMAY1/Plugin-ValidateAllAssets) |
| **Plugin-TypeMigrator** | BP ↔ C++ & JSON v2 Dumper | 5.8+ | Editor-Only Migrator (`5/5` tests) | [1SHAMAY1/Plugin-TypeMigrator](https://github.com/1SHAMAY1/Plugin-TypeMigrator) |

---

## Quick Installation (UE 5.8+)

All 8 plugins use a clean root-level layout. Download the latest `v1.0.0` `.zip` release from any plugin repo or clone directly into your project's `Plugins/` folder:

```bash
cd YourProject/Plugins
git clone https://github.com/1SHAMAY1/<Plugin-Name>.git
```

Pre-compiled Win64 Editor binaries (`.dll` and `.modules`) are included in each repository so Blueprint developers can launch immediately without building C++.

## Live Showcase

Explore interactive demonstrations and documentation on the [Unreal Essential Suite Web Portal](https://1shamay1.github.io/Unreal-Essential-Suite/).

## Documentation & Community

| Guide | Description |
| :--- | :--- |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | `v1.0.0` suite-wide release notes & download links |
| [CHANGELOG.md](CHANGELOG.md) | Suite release history and verified test totals |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute, code style, and PR checklist |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community standards and behavior guidelines |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting |
| [Discussions](https://github.com/1SHAMAY1/Unreal-Essential-Suite/discussions) | Q&A, showcase, and feature ideas |

## License

Distributed under the [MIT License](LICENSE). Free for commercial and personal Unreal Engine projects.
