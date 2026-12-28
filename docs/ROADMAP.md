# BeMod iOS — Engineering Roadmap

Last updated: 2026-12-28

## Product direction

BeMod iOS is intended to become an approachable Minecraft Bedrock MOD launcher and manager for iOS—not merely a one-device experiment.

The long-term experience should let a player prepare a supported Minecraft installation, import a compatible MOD package, review compatibility and dependencies, manage enabled MODs, and launch Minecraft with the selected set.

BeMod is also a general-purpose MOD development platform: authors should be able to build debug overlays, HUD/UI, gameplay extensions, world/entity/block/item integrations, rendering and performance tools, resource packs, and other extensions through a versioned SDK rather than depending on one-off launcher changes. Detailed scope is tracked in the [platform foundation](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/PLATFORM_FOUNDATION.md) and [capability registry](https://github.com/370kanato/Bedrock-iOS-ModLauncher/blob/rebuild/clean-official-ipa-pipeline-20261228/docs/API_CAPABILITY_REGISTRY.md).

MOD authors should eventually have an SDK, starter template, packaging tool, validation checks, mock host, capability/permission declarations, and clear distribution guidance.

## Phase 0 — Stable foundation

- [x] Build Bootstrap framework in CI.
- [x] Build built-in ModMenu framework in CI.
- [x] Embed both into a separate unsigned IPA.
- [x] Verify IPA ZIP integrity and framework presence.
- [x] Verify Minecraft launches with the Mods button.
- [x] Verify the in-game ModMenu opens.
- [ ] Add structured per-MOD failure diagnostics (ID, stage, error code) and connect the ModMenu Failed state to real host data.
- [ ] Verify activation selection is persisted and consumed on next launch using a real HelloMod.

## Phase 1 — First native MOD execution

- [x] Define a C ABI with registration descriptor and lifecycle callbacks.
- [x] Add a diagnostic HelloMod implementation.
- [x] Ensure the HelloMod artifact includes a valid mod.json.
- [ ] Validate the MOD ZIP with the same rules used by IPA packaging.
- [ ] Embed HelloMod in a separate test IPA.
- [ ] Confirm Bootstrap discovers the selected framework.
- [ ] Confirm BIModGetRegistration resolves.
- [ ] Confirm load and enable callbacks execute on-device.
- [ ] Confirm HelloMod appears in ModMenu as active.
- [ ] Confirm callback diagnostics can be read from the app sandbox.

### Code-review finding (2026-12-28)

The CI workflow builds HelloMod.framework, but its packaging step originally created only Info.plist and the executable. The IPA packager and EmbeddedModCatalog require mod.json, with mod.json.id matching CFBundleIdentifier.

A workflow change was committed to add a schema-version-1 manifest and check its ID/version against Info.plist:

- Commit: ec560ad1a422cd8d655082b5bd41b8acb12907f6
- Change: add mod.json to the HelloMod build output.
- Status: committed; CI result and device execution still pending.

## Phase 2 — Reliable MOD lifecycle

- [ ] Define lifecycle/threading/ownership/error contracts and capability discovery before freezing ABI v1.
- [ ] Keep game APIs versioned independently from the Core ABI and bind them to verified Minecraft-build adapters.

- [ ] CI-validate the new Bootstrap failure snapshot API and ModMenu bridge (MOD ID / failure stage / result code); then verify those diagnostics on-device.
- [ ] Verify successful discovery, validation, load, enable, disable, and unload outcomes with HelloMod.
- [ ] Test invalid manifests, missing executables, duplicate IDs, unsupported ABI, and missing dependencies.
- [ ] Test dependency-first ordering and conflict handling.
- [ ] Test rollback when one MOD in a startup batch fails.
- [ ] Ensure UI state claims a MOD is active only when Bootstrap confirms it.
- [ ] Test app restart, device restart, and interrupted configuration writes.

## Phase 3 — MOD package and import experience

Proposed package format: .bemod (ZIP-based, versioned, and validated).

Initial contents: mod.json, one iOS arm64 native MOD framework, optional resources, and optional documentation/license metadata.

The importer must reject path traversal, symlinks, duplicate entries, oversized files, malformed manifests, ABI mismatches, and bundle-ID mismatches. It should stage installs and roll back on failure.

The package format is planned, not yet a released or stable specification.

## Phase 4 — Player-friendly launcher

- [ ] MOD library with search and categories.
- [ ] Import from Files and the share sheet.
- [ ] Clear compatibility and dependency warnings.
- [ ] One-tap enable/disable, applied on next launch where required.
- [ ] Backup, restore, and safe removal.
- [ ] Launch flow with actionable error messages.
- [ ] Japanese-first onboarding.

## Phase 5 — Developer ecosystem

- [ ] Public ABI documentation and versioning policy.
- [ ] Xcode starter project and sample MOD.
- [ ] Build and package command-line tool.
- [ ] Automated package validator.
- [ ] Example MOD repository and contribution guide.
- [ ] Reproducible release artifacts and checksums.
- [ ] Distribution catalog after trust, review, and update policies exist.

## Non-negotiable engineering rules

- Distinguish verified, pending, and planned behavior.
- UI visibility is not proof of native MOD execution.
- Preserve the original Minecraft IPA and known-good builds.
- Keep signing credentials and private keys out of source control and CI logs.
- Native MODs are arbitrary executable code; packages need provenance, warnings, and user consent.
- Test against a declared Minecraft/iOS matrix; do not promise universal compatibility.

### Startup load-order packaging correction (2026-12-28)

A source review found that the IPA packager accepted optional `--mod-framework-zip` inputs and embedded their Frameworks, but did not write the immutable `BedrockIOSMods/load-order.txt` resource that the Bootstrap startup scanner expects. That meant a packaged HelloMod could appear in the ModMenu catalog without being selected for startup loading.

The packager now writes a newline-delimited load-order resource using the validated MOD framework argument order and verifies the exact resource bytes in the output IPA. It refuses to overwrite an existing resource. The original IPA remains untouched.

- Packager fix commit: `1f2068bba410d015b2cd8dbca1e127d95195f880`
- CI syntax validation added to the HelloMod workflow.
- CI run #25: pending at the time of this update.
- Device-level HelloMod load/callback proof: not yet performed.

This fixes the packaging handoff only. It does not prove that the native MOD was loaded or that Minecraft gameplay APIs are available.

### BeMod IPA packaging baseline and deterministic load order (2026-12-28)

A build guide is now available at [BUILD-BEMOD-IPA.md](BUILD-BEMOD-IPA.md). It documents the CI artifacts, a-Shell packaging commands, signing boundary, install checks, app-container paths, and verified vs unverified behavior.

A follow-up code review found the packager held MOD IDs in a set before writing the load-order file. Sets do not preserve the intended user-supplied order, and the validation compared a list to a set. This has been corrected: the packager now maintains an ordered ID list plus a separate set for duplicate detection, then verifies the output lines against the ordered list.

- Deterministic-order fix commit: `9a6ab8f4e34989b1f0b1fa7d25fdaeef1bbd31a7`
- Build guide commit: `1eb6bccda0eb82cd87c64454a894e98910f8f18b`
- CI run #26: **success** (2026-12-28). Swift package tests, packager syntax validation, Bootstrap build/package, ModMenu build, and arm64 HelloMod build/manifest validation all passed. This is CI/build evidence only; it is not device-level HelloMod execution proof.
- HelloMod on-device native execution: not verified.

The IPA structure is a working prototype baseline, not a frozen release contract. Signing, code-signature sealing, runtime callbacks, gameplay API integration, and version compatibility remain open validation items.


### Loader-first sequencing decision (2026-12-28)

The project will stabilize and verify the native MOD loader before building gameplay features such as Fly. The decision and v1 freeze criteria are recorded in [ARCHITECTURE.md](ARCHITECTURE.md). The current IPA is a reproducible development baseline, not a frozen release contract. HelloMod is the loader conformance test; feature MOD work follows only after on-device lifecycle proof.
