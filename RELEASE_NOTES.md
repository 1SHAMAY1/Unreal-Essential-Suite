# Unreal Essential Suite `v1.0.0` (Unreal Engine 5.8+)

A unified suite of **8 modular, MIT-licensed, zero-asset-bloat C++ gameplay and editor plugins** for **Unreal Engine 5.8+**. Every plugin ships with clean `Source/`, pre-compiled Win64 Editor binaries (`.dll` + `UnrealEditor.modules`, zero `.pdb`), pure black-and-white vector icons, standardized documentation (`README.md`, `docs/USER_GUIDE.md`, `docs/ARCHITECTURE.md`), open-source community files, and a `v1.0.0` release `.zip`.

## Verified Test Summary (UE 5.8.4 Headless) — `124/124` Passing (`0` Failures)

| Plugin | Category | Tests | Release Archive | Highlights |
| :--- | :--- | :---: | :--- | :--- |
| [**Plugin-GameplayInteractionFramework**](https://github.com/1SHAMAY1/Plugin-GameplayInteractionFramework/releases/tag/v1.0.0) | Interactions | **40/40** | `GameplayInteractionFramework-UE5.8-v1.0.0.zip` | Atomic contention locks, TTL lease expiration, hold anti-cheat, `RepNotify` (zero multicast RPCs) |
| [**Plugin-GameplayQuestFramework**](https://github.com/1SHAMAY1/Plugin-GameplayQuestFramework/releases/tag/v1.0.0) | Quests | **33/33** | `GameplayQuestFramework-UE5.8-v1.0.0.zip` | Zero-tick GameplayTag event routing, `FFastArraySerializer`, dual binary/JSON persistence |
| [**Plugin-GameplayInventoryFramework**](https://github.com/1SHAMAY1/Plugin-GameplayInventoryFramework/releases/tag/v1.0.0) | Inventory | **13/13** | `GameplayInventoryFramework-UE5.8-v1.0.0.zip` | Polymorphic `UInventoryItemFragment`, `FItemDynamicParam`, `FFastArraySerializer`, MassEntity loot structs |
| [**Plugin-ValidateAllAssets**](https://github.com/1SHAMAY1/Plugin-ValidateAllAssets/releases/tag/v1.0.0) | Editor Audit | **11/11** | `ValidateAllAssets-UE5.8-v1.0.0.zip` | Corrupt/dependency/redirector audit, multi-convention naming rules, incremental `ValidationCache.json` |
| [**Plugin-EnhancedCameraSystem**](https://github.com/1SHAMAY1/Plugin-EnhancedCameraSystem/releases/tag/v1.0.0) | Camera | **8/8** | `EnhancedCameraSystem-UE5.8-v1.0.0.zip` | Prioritized push/pop camera stack, anti-clipping occlusion cache, ease-in-out blends, Chaos `UWorld` tested |
| [**Plugin-CommonFrontendUI**](https://github.com/1SHAMAY1/Plugin-CommonFrontendUI/releases/tag/v1.0.0) | UI / Menus | **8/8** | `CommonFrontendUI-UE5.8-v1.0.0.zip` | CommonUI widget stacks, hybrid per-tab Settings Registry (`3.37 ms`/10k round-trips), Slate loading screen |
| [**Plugin-CharacterLocomotionSystem**](https://github.com/1SHAMAY1/Plugin-CharacterLocomotionSystem/releases/tag/v1.0.0) | Locomotion | **6/6** | `CharacterLocomotionSystem-UE5.8-v1.0.0.zip` | Replicated CMC parkour (vault/mantle/climb/wall-run/slide/prone/dash), Motion Warping (`183 bits` idle) |
| [**Plugin-TypeMigrator**](https://github.com/1SHAMAY1/Plugin-TypeMigrator/releases/tag/v1.0.0) | BP ↔ C++ | **5/5** | `TypeMigrator-UE5.8-v1.0.0.zip` | BP Struct/Enum → C++ migrator, Schema v2 JSON dumper, Tier 1 JSON→BP rebuilder & BP→C++ scaffold exporter |

## Suite-Wide Standards (v1.0.0)
- **Unified UE 5.8+ Root Layout:** Every plugin sits directly at repo root with `"EngineVersion": "5.8.0"`.
- **Clean Binaries:** Pre-compiled Win64 `.dll` + `UnrealEditor.modules` only — zero `.pdb`, `Intermediate/`, or `Saved/` bloat.
- **Repository Hygiene CI + Release CD:** Every repo runs `.github/workflows/ci.yml` on `push`/`pull_request`, and every plugin repo runs `.github/workflows/release.yml` on `v*` tags.
- **Consistent Open-Source Docs:** `README.md`, `LICENSE` (MIT), `CHANGELOG.md`, `RELEASE_NOTES.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `.github/FUNDING.yml`, and PR/Issue templates across all 9 repositories.
- **Zero-Asset-Bloat Philosophy:** No hardcoded characters, meshes, or UI themes — pure C++ frameworks you own completely.

## Quick Links
- **Web Portal:** https://1shamay1.github.io/Unreal-Essential-Suite/
- **Discussions & Q&A:** https://github.com/1SHAMAY1/Unreal-Essential-Suite/discussions
- **License:** [MIT](LICENSE) — free for personal and commercial Unreal Engine projects.
