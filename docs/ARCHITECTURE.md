# Architecture and current limitations

Last updated: 2026-12-28

## Product architecture direction (2026-12-28)

BeMod is intended as a general-purpose Bedrock iOS MOD development/runtime platform for third-party authors, not a launcher designed around one feature MOD. The capability scope includes debug/F3 overlays, HUD/UI, player, entity, world, block/item, rendering, culling, performance, audio, communication, resources, and developer tooling. These are target domains, not claims that Minecraft internals are already accessible.

The implementation repository maintains the detailed drafts:
- [F3-style Debug MOD specification](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/F3_DEBUG_MOD_SPEC.md)
- [Entity Culling / Performance MOD specification](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/PERFORMANCE_CULLING_MOD_SPEC.md)
- [Native MOD developer guide](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/DEVELOPER_GUIDE.md)
- [Platform foundation](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/PLATFORM_FOUNDATION.md)
- [API capability registry](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/API_CAPABILITY_REGISTRY.md)
- [Loader and activation contract](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/BOOTSTRAP_AND_MOD_LOADER_SPEC.md)

The ABI remains draft until the HelloMod lifecycle is verified on-device. The stable design must separate Core services, versioned capability APIs, Minecraft-build-specific adapters, and resource-only MODs from signed native Framework MODs.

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
- The implementation branch now has a draft Bootstrap failure snapshot API (MOD ID, failure stage, result code) and the Swift bridge renders those failures in ModMenu. The implementation was included in component CI run #35 (in progress at the time of this update); device validation is still pending. This is not yet a verified runtime diagnostic feature.
- The empty catalog state is expected until a compatible native MOD framework with a valid manifest is embedded and discovered.
- HelloMod registration and lifecycle callbacks have not yet been verified on-device.
- The current ModMenu model exposes active/inactive snapshots, but a structured failure registry is still needed to make Failed status truthful.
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

## Architecture decision: stabilize the loader before feature MODs (2026-12-28)

**Decision:** prioritize a dependable, testable native MOD loader contract before implementing gameplay features such as Fly. Keep the current BeMod IPA packaging path as a reproducible development baseline, but do not declare the IPA layout or native ABI frozen yet.

This is the chosen sequence because a feature MOD is only useful if it can be discovered, validated, loaded, enabled, disabled, and diagnosed reliably. Building Fly first would risk testing a feature against an unstable or nonfunctional loading path.

### What "loader first" means

1. **Host/IPA baseline:** preserve the original Minecraft IPA; make packaging deterministic; verify embedded frameworks, load-order resource, arm64 architecture, install names, and signing/seal behavior. Keep base and test MOD IPAs separate.
2. **Loader contract:** settle the manifest schema and ABI entry point/version negotiation; define dependency ordering, compatibility declarations, lifecycle semantics, error codes, and ownership/threading rules. Do not publish ABI v1 as stable until a real device MOD passes the complete lifecycle.
3. **Runtime proof:** use HelloMod as the conformance test. Prove, on device, discovery → manifest validation → symbol resolution → load → enable → disable → unload, with structured logs and truthful UI states. A built artifact or visible menu is not runtime proof.
4. **Reliability tests:** exercise malformed/oversized manifests, duplicate IDs, missing dependencies, unsupported ABI, invalid framework identity, startup rollback, repeated launch, and interrupted activation writes.
5. **Feature MODs:** only after the loader gates pass, add real gameplay adapters and features such as Fly. A control must not appear functional unless it changes actual game behavior and can report failure honestly.
6. **Import/management:** then implement the versioned .bemod package importer, staging/rollback, data/resource MOD support, and user-facing library. Native executable MODs remain subject to iOS signing and app-container constraints; do not promise arbitrary external framework loading from Files.

### Freeze criteria

The loader foundation may be called **v1-stable** only when all of these are evidenced:

- A clean test IPA packages reproducibly from the documented source and preserves the input IPA.
- SideStore-signed installation and launch succeed on the declared device/iOS/Minecraft version.
- HelloMod is discovered and its registration symbol resolves in the Minecraft process.
- Every lifecycle callback is observed in the expected order, with an explicit failure path tested.
- ModMenu reflects Bootstrap-confirmed runtime state rather than inferring "active" from catalog presence or saved selection.
- Dependency order, duplicate rejection, rollback, and restart persistence pass automated tests and a device smoke test.
- ABI and manifest versions are documented, and compatibility claims are limited to tested versions.

### Current status

- Bootstrap + ModMenu embedded and menu opened on the user's device: **verified**.
- Deterministic embedded startup load-order generation: **implemented; latest CI validation pending**.
- HelloMod framework build and manifest: **implemented**.
- HelloMod native load and lifecycle on device: **not verified**.
- Gameplay API / Fly: **not implemented**.
- IPA packaging format and ABI: **not frozen**.

This is a deliberate loader-first strategy, not a pause on the product goal: BeMod remains a simple-to-use iOS Bedrock MOD launcher/manager with an extensible MOD ecosystem.

