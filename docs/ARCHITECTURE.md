# Architecture and current limitations

Last updated: 2026-12-28

## Components

### BedrockBootstrap.framework
Built as an arm64 framework by CI. Its constructor/startup path has previously emitted startup markers on device. The current milestone demonstrates the app still launches with the framework embedded.

### BedrockModMenu.framework
Built as an arm64 framework and linked against:

    @rpath/BedrockBootstrap.framework/BedrockBootstrap

The menu is integrated into the app's UIKit window path and presents a SwiftUI interface.

### EmbeddedModCatalog
Scans embedded framework bundles for a mod.json manifest. A candidate native MOD must have a valid manifest whose ID matches its framework bundle identifier. The built-in ModMenu itself is not treated as a selectable MOD.

### Activation configuration
The implementation documents a configuration location under:

    Library/Application Support/BedrockIOSMods/activation.json

The menu saves selections for the next launch. This is not a live code hot-toggle.

## Current limitations

- The menu's visibility proves the UI integration path works; it does not prove that arbitrary native MOD code can execute.
- The empty catalog state is expected until a compatible native MOD framework with a valid manifest is embedded and discovered.
- Framework discovery, dynamic loading, MOD initialization, callbacks, and unload/failure handling must be tested independently.
- UIKit overlay behavior can be affected by Minecraft's rendering/window arrangement; current screenshot evidence confirms the menu opens on the tested device/build, not every device or game state.
- No claim is made that all Minecraft versions or iOS versions are supported.

## Next engineering milestones

1. Define and document the native MOD ABI / entry-point contract.
2. Build a minimal test MOD framework that conforms to that contract and contains a valid mod.json.
3. Embed it in a separate test IPA.
4. Add explicit loader diagnostics: discovered, validated, load attempted, initialized, failed (with reason).
5. Verify the test MOD actually executes in the Minecraft process.
6. Verify activation selection affects the next launch.
7. Test crash isolation, invalid manifests, duplicate IDs, dependency ordering, and compatibility failures.

## Evidence discipline

For every milestone, record:
- source commit SHA;
- CI run URL and result;
- framework bundle IDs and architectures;
- IPA packaging result;
- device model and OS version as reported by the tester;
- exact UI/log evidence;
- what remains unverified.
