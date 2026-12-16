# broken-quest-logs
A few logs from MQDH for a VR headset with a soft locking graphical bug.

**The bug**: Quest 2, 1WMHH821UJ0374, will not display passthrough, most UI, or 3D scenes inside the headset itself; however, 3D scenes and UI display over casting. In the headset display, only a red recording dot shows during casting.

This is a firmware level bug which I've seen asked about elsewhere, and Meta has only given cold responses of hopelessness and $200 (expensed to the user) returns.

Updating the firmware via adb sideload, and factory resetting, have no effect.

The only way I've been able to do anything since this bug appeared on this headset is through casting. **Now, wadda ya know, Meta's forced app updates seem to block casting, and a forced OTA update after the headset briefly connected to wifi have resulted in an update brick.**

I'm selling the headset on eBay (along with another broken one which I got to attempt to replace internal parts to fix) with hopes that someone may look at it and perform "security research" on the bootloader and kernel.

I am providing the logs to assist anyone interested in debugging this issue, since Meta ignored me.
