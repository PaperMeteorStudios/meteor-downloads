# Native Kodi repository updates

This repository is an opt-in device-test channel for Meteor, currently version 0.4.10. The private development repository remains private. Only Paper Meteor Studios packages are published.

## One-time installation

Add https://papermeteorstudios.github.io/meteor-downloads/ as a Kodi File Manager source. Install repository.papermeteorstudios-1.0.2.zip using Install from zip file. Then use Install from repository > Paper Meteor Studios Repository > Program add-ons > Meteor. For a previous ZIP-installed copy, open the Meteor add-on information screen and choose Versions/Update to select this repository (or use the next higher version if Kodi will not reinstall the same version). Preserve the existing profile; do not uninstall or clear data just to change update origin. Turn on Auto-update for Meteor and ensure Kodi's global update setting permits automatic installation. Kodi 19 and later are targeted; runtime repository acceptance not yet verified.

## Publication contract

For each deliberately published preview, retain the add-on ID script.meteor.tv, increment its version, and validate the archive. Put the exact ZIP under packages/script.meteor.tv/script.meteor.tv-VERSION.zip and optionally at the root for manual rollback. Use the exact addon.xml extracted from the ZIP as the Meteor entry in addons.xml, retaining the repository entry. Update addons.xml.md5 with the actual MD5 of the exact UTF-8 index bytes and retain addons.xml.checksum as the Git blob SHA marker for older clients. These are change markers, not signatures. Publish all files in one Git commit; wait for Pages deployment and verify HTTPS endpoints. Do not advertise intermediate commits or failed builds. Keep earlier ZIPs available for manual rollback but list only the latest intended version in the index.

GitHub Pages hosts the bootstrap download; GitHub raw HTTPS hosts the catalog, checksum and package URLs for 1.0.2 onward. The repository does not require a paid service or separate update daemon. Kodi controls update check timing; no immediate delivery is guaranteed. Package-specific HTTP hash headers are disabled because Pages does not guarantee them. The repository does not implement cryptographic package signing. Versions 0.4.5, 0.4.6, 0.4.7 and 0.4.8 passed their full offline regression suites and deterministic build verification. Native Kodi runtime acceptance and authenticated live metadata route testing remain pending; earlier previews had narrower checks. This is not a stable production channel.

## 1.0.1 compatibility repair
Removed the directory minimum version restriction: Kodi's repository implementation compares it with the xbmc.addon API version, not the application version. Existing 1.0.0 installations must manually install 1.0.1 because they cannot load the index. The repository ID and HTTPS paths remain unchanged. Source: https://github.com/xbmc/xbmc/blob/21.2-Omega/xbmc/addons/Repository.cpp.

## 1.0.2 connection workaround
Kodi logged failed checksum reads on Pages even though Windows curl returned HTTP 200. Switch to raw.githubusercontent.com and a conventional MD5 index filename. No TLS verification settings are weakened. Root cause and Kodi runtime acceptance remain unverified. Install 1.0.2 over 1.0.1; no profile changes required.

### Adopting the repository
For a ZIP-installed Meteor 0.3.5, refresh the Paper Meteor Studios Repository, then select Meteor's Versions entry and explicitly install 0.3.6 from Paper Meteor Studios Repository, rather than a ZIP. Verify automatic updates are enabled. Do not delete the profile or uninstall as a first troubleshooting step.
