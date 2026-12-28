# BeMod IPA — Build and verification guide

Last updated: 2026-12-28

This guide describes the current reproducible path for creating a **separate, unsigned BeMod test IPA** from an original Minecraft Bedrock IPA. It is not a one-click installer and it does not claim that native gameplay MOD execution is already proven.

## 1. What the current IPA contains

The current packaging baseline is:

- Original Minecraft app bundle and game resources, copied from the supplied IPA.
- `BedrockBootstrap.framework`: startup entry point and embedded native MOD loader prototype.
- `BedrockModMenu.framework`: built-in Mods button and menu UI.
- Optional native MOD frameworks, such as `HelloMod.framework`.
- `BedrockIOSMods/load-order.txt`: ordered list of native MOD bundle IDs to attempt at startup.

The main executable is patched to load `@rpath/BedrockBootstrap.framework/BedrockBootstrap`. The ModMenu framework links to Bootstrap. Native MOD frameworks are embedded under the app's `Frameworks/` directory.

The original IPA is an input only. The packager refuses to use an existing output path and does not modify the source IPA.

## 2. Current status — what is and is not fixed

### Verified on a physical iPhone

- A separate IPA containing Bootstrap and ModMenu was created.
- ZIP integrity and the presence of both frameworks were checked.
- Minecraft launched and displayed the Mods button.
- The built-in ModMenu opened.

### Implemented in source / packaging, pending end-to-end proof

- The packager accepts optional native MOD framework ZIPs.
- It validates each MOD's arm64 Mach-O framework structure and `mod.json`.
- It writes a newline-delimited `BedrockIOSMods/load-order.txt` in the same order as the supplied MOD ZIP arguments.
- It reopens the output IPA and checks the embedded frameworks, Bootstrap load command, ModMenu dependency, and exact load-order bytes.
- Bootstrap reads the selected load order and searches only the app's embedded `Frameworks/` directory.

### Not yet proven

- A packaged HelloMod has been discovered, dynamically loaded, and had its callbacks executed on the user's device.
- Signing/re-signing preserves all embedded framework signatures and entitlements correctly for the target sideloading setup.
- The native MOD ABI is stable or a supported Minecraft API.
- Any MOD can access or modify player state, movement, flight, or other gameplay systems.
- Compatibility with Minecraft versions other than the tested 1.26.71 IPA, or with other iOS versions/devices.

**Important:** the current `BIModAPI.h` explicitly remains a draft. A visible ModMenu is not proof that a native MOD is running.

## 3. Build the framework artifacts in GitHub Actions

Repository: [Bedrock-iOS-ModLauncher](https://github.com/370kanato/Bedrock-iOS-ModLauncher)

Branch: `rebuild/clean-official-ipa-pipeline-20261228`

1. Open the repository's **Actions** tab.
2. Select **Build and validate iOS MOD components**.
3. Open the latest successful run for the branch.
4. Download these artifacts:
   - `BedrockBootstrap-framework`
   - `BedrockModMenu-framework`
   - `HelloMod-framework` (only when testing HelloMod)
5. Extract the ZIP artifacts so the framework ZIP files themselves are available to the packager.

The workflow runs Swift tests, checks the packager's Python syntax, builds the iOS arm64 frameworks, checks their exported symbols/dependencies, and uploads the artifacts. A successful CI build proves compilation and static packaging checks only; it does not prove in-game native MOD execution.

Artifacts currently have a short retention period. Download and preserve the exact successful run's artifacts together.

## 4. Create a separate unsigned IPA on iPhone with a-Shell

Put the following files in a-Shell's `Documents` directory:

- Your original Minecraft IPA (keep it unchanged).
- `BedrockBootstrap-framework.zip`
- `BedrockModMenu-framework.zip`
- Optionally `HelloMod-framework.zip`
- `prepare_minecraft_ipa_dual.py` from the implementation repository.

The example below uses the original test IPA filename from the first device milestone. Change only the input filename if yours differs. Choose a new output filename that does not already exist.

First, validate the script:

```sh
cd ~/Documents
python3 -m py_compile prepare_minecraft_ipa_dual.py
```

### A. Base IPA: Bootstrap + built-in ModMenu only

```sh
python3 -c 'import runpy,sys; from pathlib import Path; h=Path.home()/"Documents"; sys.argv=["prepare_minecraft_ipa_dual.py","--ipa",str(h/"Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa"),"--bootstrap-framework-zip",str(h/"BedrockBootstrap-framework.zip"),"--modmenu-framework-zip",str(h/"BedrockModMenu-framework.zip"),"--output",str(h/"BeMod-base-unsigned.ipa")]; runpy.run_path(str(h/"prepare_minecraft_ipa_dual.py"),run_name="__main__")'
```

### B. Test IPA: include HelloMod as the first native MOD

```sh
python3 -c 'import runpy,sys; from pathlib import Path; h=Path.home()/"Documents"; sys.argv=["prepare_minecraft_ipa_dual.py","--ipa",str(h/"Minecraft_ Play with Friends!_1.26.71_14.0_ipalibrary.me.ipa"),"--bootstrap-framework-zip",str(h/"BedrockBootstrap-framework.zip"),"--modmenu-framework-zip",str(h/"BedrockModMenu-framework.zip"),"--mod-framework-zip",str(h/"HelloMod-framework.zip"),"--output",str(h/"BeMod-HelloMod-test-unsigned.ipa")]; runpy.run_path(str(h/"prepare_minecraft_ipa_dual.py"),run_name="__main__")'
```

For multiple MODs, repeat `--mod-framework-zip` once per MOD. Their argument order is written to the startup load-order resource. The packager now preserves this order deterministically.

Expected successful output includes:

- `RESULT=PASS`
- `BOOTSTRAP_LOAD_COMMAND=inserted` (or `already-present`)
- `EMBEDDED=BedrockBootstrap.framework,BedrockModMenu.framework`
- `EMBEDDED_NATIVE_MODS=...`
- `LOAD_ORDER_IDS=...`
- `SIGNING=REQUIRED`
- `ORIGINAL=UNCHANGED`

If the command reports `STOP:`, do not install the output. Keep the original IPA and known-good test IPA untouched while investigating the reported validation failure.

## 5. Sign, install, and verify

The output is **unsigned**. It is not install-ready.

1. Use the user's authorized SideStore signing/install flow.
2. Do not share signing certificates, private keys, or passwords with the build repository or CI.
3. Keep the previously working IPA until the new IPA has been signed, installed, launched, and tested.
4. Launch Minecraft and verify the Mods button and menu.
5. For a HelloMod test, verify all of the following separately:
   - HelloMod is listed in the menu.
   - Bootstrap reports it as loaded/active.
   - The HelloMod load and enable callbacks actually execute.
   - A visible in-game diagnostic or a readable sandbox log confirms the callback.
6. Only after those checks pass should the build be marked as a native MOD execution milestone.

A successful IPA ZIP test, a visible menu entry, or a successful CI build is not enough to claim the MOD executed.

## 6. Layout and runtime paths

Current source behavior:

- Native MOD binaries must be embedded at `Payload/<Minecraft>.app/Frameworks/<MOD>.framework`.
- The signed IPA's embedded default load order is `Payload/<Minecraft>.app/BedrockIOSMods/load-order.txt`.
- A user-selected startup order is read from the Minecraft app container at `Library/Application Support/BedrockIOSMods/activation-order.txt`.
- Per-MOD writable data is requested under the Minecraft app container's `Documents/BedrockIOSMods/<mod-id>/` directory.
- The catalog currently discovers embedded frameworks only. It does not dynamically load arbitrary frameworks placed in a-Shell's Documents folder or another app's sandbox.

Changing activation settings is intended for the next launch, not hot-loading into an already running game.

## 7. Release discipline

- Preserve the original IPA byte-for-byte.
- Build to a new output filename; never overwrite a known-good IPA.
- Keep the exact CI run and framework artifacts associated with each test IPA.
- Record Minecraft version, iOS version, device, CI run, and test outcome.
- Mark each feature as **verified**, **implemented but unverified**, or **planned**.
- Re-test the complete install and startup path after changes to Minecraft, iOS, signing, Bootstrap, ModMenu, or the MOD ABI.
