# Native MOD ABI and package contract (draft)

Status: draft for the first diagnostic MOD. Not a stable public SDK.

## Runtime entry point

Each native MOD framework exports the C function BIModGetRegistration, returning a BIModRegistration pointer.

The registration descriptor contains structure size, ABI major/minor, stable MOD ID, semantic version, display name, and lifecycle callbacks.

Current lifecycle callbacks:
- load(instance, host_api, mod_state)
- enable(instance, mod_state)
- disable(instance, mod_state)
- unload(instance, mod_state)

Bootstrap validates structure sizes, identifiers, ABI compatibility, callback presence, and duplicate IDs before activation.

## Host API

The current host API includes host logging, a game-version query (currently returns unavailable), and per-MOD data directory access.

Unavailable game-version data is not a compatibility pass. A future compatibility policy must report unknown explicitly.

## Framework identity

The framework CFBundleIdentifier must exactly match both mod.json.id and the registration descriptor mod_id.

## Draft manifest

    {
      "schemaVersion": 1,
      "id": "org.example.samplemod",
      "name": "Sample MOD",
      "version": "1.0.0",
      "dependencies": [],
      "conflicts": []
    }

The current validator requires schemaVersion 1, a lowercase reverse-DNS-style ID, non-empty name, three-part numeric version, and unique valid dependency/conflict declarations.

## Draft package

A .bemod package is planned as a ZIP containing one native MOD framework and its manifest, plus optional resources. The extension and full specification are not frozen.

## Security and compatibility

- Native MODs are executable code, not passive content.
- A MOD may crash or corrupt the Minecraft process; in-process execution is not a security sandbox.
- Package signatures, provenance, permissions/capabilities, revocation, and update policy remain open design work.
- Never install an unknown MOD silently.
- ABI compatibility does not guarantee Minecraft internal API compatibility.
- This project has not established a stable public Minecraft iOS modding API.