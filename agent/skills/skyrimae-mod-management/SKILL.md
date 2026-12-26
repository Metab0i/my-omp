---
name: skyrimae-mod-management
description: Manage Skyrim Special Edition and Anniversary Edition mods with Vortex. Use for installs, dependencies, profiles, load order, conflicts, deployment, SKSE, behavior generation, and mod-related bugs or crashes.
---

# Skyrim AE mod management

## Establish state

- Use `mcp-vortex` (or its `vortex` eval equivalent). Read command help; query the active game/profile and use expected-profile guards on writes where available. `Default` is the play profile; `Mod Dev (AI)` is separate. Verify rather than assume. Don't switch profiles unless requested or needed and agreed.
- If the bridge is unreachable, restore Vortex access or inspect deployed files and logs read-only. **Never edit `plugins.txt`, `loadorder.txt`, Vortex state, or managed Data files directly.** Make managed changes through Vortex.
- Distinguish downloaded, installed, enabled on this profile, deployed, plugin enabled, and loaded in game. Check each relevant state; none implies the next.

## Install and configure

1. Read the mod author's description, Files notes, requirements, and compatibility instructions. Check exact Skyrim runtime and SKSE build for DLLs, versions of installed dependencies, installer choices, and patches for this profile. Separate required downloads from optional integrations. Generic “AE” is not a runtime guarantee.
2. Check Vortex downloads and staging before prompting. Give exact Nexus file links and choices for what's missing. The user handles Nexus download and Vortex installer clicks unless they delegate them; prompting once is fine. Never requeue a file already downloaded, downloading, installing, or installed. Finish setup when the installer completes.
3. Enable the mod on the intended profile and deploy through Vortex. Plugin activation is separate: use Vortex Plugins or `mcp-vortex dispatch type:SET_PLUGIN_ENABLED` with one `{pluginName, enabled}` payload (use the Vortex load-order key; see `describe`). If Vortex state and `plugins.txt` disagree, sync through Vortex and verify again. Use targeted plugin/LOOT rules for load order, not mod conflict rules. Ask before removing unrelated mods, doing major overhauls, or risking an existing save.
4. Regenerate behaviors only when affected mods require it. Use the profile's existing generator (Nemesis here); keep unrelated selections, update the engine when required, and confirm the current run completed and wrote the intended behaviors. Don't run FNIS as a fallback or regenerate for UI, textures, or ordinary SKSE-only plugins without a documented reason.

Close Skyrim and Vortex-launched tools before deploying. If deployment stalls, check `list_notifications` and `list_external_changes`; resolve External Changes in Vortex UI based on which files should win.

## Diagnose and verify

- **File winners:** inspect Vortex conflict rules and deployed assets. **Record winners:** inspect plugin overrides in xEdit. LOOT and a clean Vortex conflict list don't prove record compatibility. Prefer a maintained patch for the exact versions; use a separate patch plugin rather than editing a shipped plugin. For duplicate doors, floating objects, or lighting artifacts, identify the cell and winning/overlapping references before changing order.
- **Startup/crash:** correlate the latest crash and SKSE logs with the reported time and recent changes. Distinguish missing masters, incompatible DLLs, deployment errors, and in-game conflicts. Don't infer a culprit from one stack entry. Isolate uncertain changes on the dev profile or a disposable save; don't overwrite the play save.
- **Missing MCM:** verify the plugin, menu scripts/config, SkyUI, and MCM Helper where required; read registration logs. If registration succeeded but the list is stale, try `setstage SKI_ConfigManagerInstance 1` in the loaded save; compare against a disposable new game if needed.
- After changes, check pending deployment, missing masters, unresolved Vortex conflicts, and affected plugin/file state. For DLL changes, smoke-test a fresh SKSE launch and check the new `skse64.log` and plugin logs. For gameplay changes, test the affected menu, location, or behavior in game, or say it wasn't tested. Report what passed and what remains uncertain; don't equate startup with save compatibility.
