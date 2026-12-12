False Vault
136 TRP

by Espilon (Sponsored)
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
We intercepted an over-the-air (OTA) update image for an ESP gateway: firmware.bin. The image is not signed.

A proprietary header at the start of the file describes its contents (magic, offsets, lengths). A configuration section at the end of the image was "obfuscated" before it was shipped. The gateway's secret is inside it.

Offline analysis: everything you need is in the file. No service to contact.

Flag format: L3m0n{...}

-- Challenge by Espilon --
