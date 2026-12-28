# BeMod iOS — Development Log

Research and development log for a native Minecraft Bedrock MOD environment on iOS.

> Current milestone: **Bootstrap + built-in ModMenu displayed successfully on a physical iPhone.**
>
> Native MOD registration and actual MOD execution are still in progress and have not yet been verified.

## Project goals

- Embed a Bootstrap framework into a separate Minecraft iOS IPA.
- Ship Bedrock ModMenu as a built-in feature, available even when no native MODs are installed.
- Discover and register native MOD frameworks bundled with the app.
- Let users select MODs and persist activation settings for the next launch.
- Verify the full loading and execution path on a physical iPhone.

## Verified milestone (2026-12-28)

The following has been demonstrated on-device:

- Minecraft launches from the newly packaged IPA.
- A **Mods** button appears on the Minecraft main screen.
- Tapping it opens the **Bedrock ModMenu** screen.
- The menu displays Active now / Inactive / Failed counters.
- The empty state displays "No registered native MODs".
- The UI explains that activation changes apply on the next launch, not by hot-toggling running code.

Packaging checks also passed:

- The dual-framework packaging script produced a separate unsigned IPA.
- Bootstrap and ModMenu were found inside the IPA.
- ZIP integrity test passed.
- The original Minecraft IPA was reported unchanged.

## Not yet verified

- A native MOD is discovered and registered.
- Native MOD code is loaded into the Minecraft process.
- MOD callbacks execute successfully.
- Activation/deactivation persists and changes the next launch's loaded MOD set.
- Failure reporting and recovery work end-to-end.

Do not describe this project as having working native MOD execution until those checks pass.

## Architecture

- **BedrockBootstrap.framework** — bootstrap entry point and startup MOD scan.
- **BedrockModMenu.framework** — in-game Mods button and SwiftUI menu.
- **EmbeddedModCatalog** — discovers embedded framework bundles with valid mod.json manifests.
- **ModActivationStore** — persists activation selection.
- **ModMenuActivationController** — connects menu selection to persisted activation configuration.
- **IPA packaging script** — embeds Bootstrap and ModMenu into a separate unsigned IPA.

See the [BeMod IPA build and verification guide](docs/BUILD-BEMOD-IPA.md), [Architecture and current limitations](docs/ARCHITECTURE.md), the [first device milestone log](docs/2026-12-28-first-device-milestone.md), the [engineering roadmap](docs/ROADMAP.md), and the [draft native MOD ABI/package contract](docs/NATIVE-MOD-ABI-DRAFT.md).

## Safety and release discipline

- Keep the original Minecraft IPA unchanged.
- Generate a separate output IPA.
- Keep unsigned packaging distinct from signing and installation.
- Use an authorized sideloading/signing workflow.
- Preserve known-good builds until a replacement has been installed and tested.
- Record each claim as **verified**, **not verified**, or **planned**.

## Repository contents

    .
    ├── README.md
    └── docs/
        ├── ARCHITECTURE.md
        └── 2026-12-28-first-device-milestone.md

This repository is the project log. Implementation source and CI remain in the working repository [Bedrock-iOS-ModLauncher](https://github.com/370kanato/Bedrock-iOS-ModLauncher).
