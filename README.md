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
|


2)CounterSign2
476 TRP

by
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
Case OV-IR-2026-031, mobile follow-up to evidence EV-01. The envelope from the approvals app contains what the engineering team calls the witness. When a developer responds to a pending Mira action, the witness decides whether the phrase is valid. It accepts exactly one countersign phrase. The team that collected the APK did not record that phrase, and the approval ticket is still waiting for a decision.

The analyst on intake saw REJECTED for a wrong phrase. The app reports COUNTERSIGNED for the accepted one and SEAL BROKEN if the build cannot open its envelope. Keep those outcomes distinct in your notes so the release team can reproduce the result on the collected build. They need the actual phrase for their review of the approval flow.

Use the same attachment given in Countersign1

Send a flag
