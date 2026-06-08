# UniversalRoot — FAQ

**Q: Will my banking apps stop working after rooting?**  
A: With Magisk's "Hide" feature enabled for specific apps, most banking apps work fine. Apps using hardware attestation (Google Wallet, certain bank apps) may still detect root. This is an ongoing arms race between Magisk and app developers.

**Q: Is rooting legal?**  
A: In most countries, rooting your own device is legal. However, it may void your manufacturer warranty. Check local laws and your carrier agreement.

**Q: Can I still receive OTA updates after rooting?**  
A: With Magisk root, yes — Magisk can be temporarily uninstalled before applying OTA, then reinstalled. System partition root typically breaks OTA.

**Q: My device says "Unlocked" in the bootloader screen after rooting. Is that bad?**  
A: This is normal on Samsung and Pixel devices with unlocked bootloaders. The warning screen appears at every boot but doesn't affect functionality.

**Q: Will root survive a factory reset?**  
A: Magisk root with the boot image patched: No — a factory reset wipes the patched boot. You'd need to re-root. System partition root may survive depending on device.

**Q: Does rooting slow down my phone?**  
A: No. Root itself has zero performance overhead. Root apps that run in the background (like Greenify) actually improve performance.

**Q: The SafetyNet check fails even with Magisk Hide. What to do?**  
A: Install the Universal SafetyNet Fix module in Magisk and reboot. If the hardware keystore attestation fails, there's currently no universal fix for Android 13+ devices with hardware attestation.

**Q: Can I root without a PC?**  
A: Older methods existed but are no longer reliable. UniversalRoot requires a PC for stable, safe rooting on modern Android versions.
