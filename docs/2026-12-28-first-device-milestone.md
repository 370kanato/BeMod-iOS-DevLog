# First physical-device milestone — 2026-12-28

## Summary

The first integrated Bootstrap + built-in Bedrock ModMenu IPA was packaged, installed, and opened on the user's iPhone. The Minecraft main screen displayed a Mods button, and tapping it opened the Bedrock ModMenu interface.

This is a major UI integration milestone. It is **not yet proof that a native MOD has been loaded or executed**.

## Build inputs

- Original Minecraft IPA: user-provided local file, Minecraft Bedrock 1.26.71 (filename included 1.26.71).
- BedrockBootstrap-framework.zip
- BedrockModMenu-framework.zip
- prepare_minecraft_ipa_dual.py

The original IPA remained unchanged according to the packaging script output.

## Packaging result

The user ran the dual-framework packaging script on-device. Reported output:

    RESULT=PASS
    OUTPUT=.../Minecraft_BedrockBootstrap_ModMenu_unsigned.ipa
    BOOTSTRAP_LOAD_COMMAND=inserted
    EMBEDDED=BedrockBootstrap.framework,BedrockModMenu.framework
    EMBEDDED_NATIVE_MODS=0
    SIGNING=REQUIRED (use authorized SideStore signing; output is not install-ready)
    ORIGINAL=UNCHANGED

A subsequent IPA ZIP inspection reported:

    ZIP_INTEGRITY= PASS
    Payload/minecraftpe.app/Frameworks/BedrockBootstrap.framework/Info.plist
    Payload/minecraftpe.app/Frameworks/BedrockModMenu.framework/Info.plist
    BOOTSTRAP= True
    MODMENU= True

## Physical-device observation

User-provided screenshots show:

1. Minecraft main menu with a visible **Mods** button.
2. Tapping the button opens a screen titled **Bedrock ModMenu**.
3. The menu reports:
   - Active now: 0
   - Inactive: 0
   - Failed: 0
   - Native MODs: "No registered native MODs"
   - Selection changes are saved for the next launch; running MODs are not hot-toggled.

## Verified

- Separate unsigned IPA was generated.
- Bootstrap and ModMenu framework bundles were present in the IPA.
- IPA ZIP integrity check passed.
- Minecraft launched on the tested iPhone installation.
- Mods button appeared on the Minecraft main menu.
- Bedrock ModMenu opened successfully.

## Not verified yet

- Native MOD framework discovery with a real test MOD.
- Native MOD dynamic loading.
- MOD entry-point invocation and callbacks.
- A MOD becoming Active now.
- Activation persistence changing the next launch's loaded MODs.
- Broad compatibility across devices, iOS versions, or Minecraft versions.

## Next step

Implement a documented native MOD ABI and a minimal diagnostic test MOD. Package it into a separate test IPA, then prove discovery, load, initialization, and a visible/logged callback on device before claiming native MOD execution works.

## Related implementation repository

[370kanato/Bedrock-iOS-ModLauncher](https://github.com/370kanato/Bedrock-iOS-ModLauncher)
