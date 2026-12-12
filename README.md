CounterSign1
440 TRP

by Team Hunter
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
Case OV-IR-2026-031, mobile follow-up to workstation evidence EV-01. Ostrevane Labs keeps approvals for Mira's privileged actions on a developer's phone. Each pending action waits for the developer to enter a countersign phrase in Countersign, the company's approvals app. IR pulled the APK from the developer's phone after the incident and retained the original package for this review.

The mobile analyst could reach the approval screen, but the package keeps its real logic inside a sealed envelope. A build that can't open the envelope reports SEAL BROKEN. The release team wants the seal recorded before it reviews any pending approvals. Their handover notes say the phone was returned to its owner after collection, so the APK is the evidence available to the review team.

Open the sealed envelope and recover the courier's seal.


L3m0n{s34l3d_3nv3l0p3_0p3n3d_beec81}

mkdir -p /tmp/cs && cd /tmp/cs

unzip -o -q /mnt/c/Users/arthi/Downloads/countersign.apk META-INF/CERT.RSA assets/glyphcache.bin

openssl pkcs7 -inform DER -in META-INF/CERT.RSA -print_certs | openssl x509 -outform DER > cert.der

KEY=$( (openssl dgst -sha256 -binary cert.der; printf '\x6f\x76\xc2\xa1\xd4\x09\x3e\x5b\x88\xe7\xf0\x1c\x3a\x92\xb4\x6d'; printf 'cs/1') | openssl dgst -sha256 -binary | xxd -p -c 64)

IV=$(head -c 12 assets/glyphcache.bin | xxd -p)

tail -c +13 assets/glyphcache.bin | head -c $(( $(stat -c %s assets/glyphcache.bin) - 28 )) | openssl enc -d -aes-256-ctr -K $KEY -iv ${IV}00000002 | grep -ao 'L3m0n{[^}]*}'



