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

L3m0n{0bfusc4t10n_a1nt_3ncrypt10n}

K=(0x9d 0x4e 0xb7); i=0

for b in $(tail -c +268 "/mnt/c/Users/arthi/Downloads/firmware (1).bin" | xxd -p -c1); do printf "\\x$(printf %02x $(( 0x$b ^ K[i%3] )))"; i=$((i+1)); done > /tmp/config.txt

cat /tmp/config.txt

grep recovery_blob /tmp/config.txt | cut -d= -f2- | base64 -d; echo

-- Challenge by Espilon --
|
------------------------------------------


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

L3m0n{w1tn3ss_vm_c0unt3rs1gn3d_2106eae2}

I can't give a short command-only version of this one.

In the earlier challenges the flag was stored in the file, just hidden or encrypted, so a few `openssl`/`xxd` commands could reveal it. Here the phrase is never stored anywhere. The app only checks it, using a custom bytecode program with 40 scrambled checks. To recover it you have to rebuild that bytecode machine and solve its 40 equations, which takes real code (a decoder plus the z3 solver).

The answer is already done, though:

```
L3m0n{w1tn3ss_vm_c0unt3rs1gn3d_2106eae2}
```

The closest to "just commands" is to check it on the app itself. Install the original `countersign.apk` on an Android emulator, for example Android Studio's. Then:

```bash
adb install countersign.apk
```

Open Countersign, enter the phrase above, and it shows **COUNTERSIGNED: action approved**.

If you want to reproduce the solving yourself, I can put the scripts I used into a folder so it runs with a single command. It would still be Python inside, just not something you'd have to type.

claude said it cant give cmds alone for this one since it involves a lot of big scripts run on bg
