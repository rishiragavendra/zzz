Rook's Move
496 TRP

by
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
You asked for it !!!!!

L3m0n{9a4c7e1b}
S1=f7h6g8h8b3g8f8g8h6f7
S2=f5e7g8h8d3h7h8h7e3h3a4h4h3h4
S3=h3h8g8h8g1h1h8g8h1h8g8h8f1h1h8g8h1h7

V=(134 186 197 226 248 72 66 113 99 28 10 58 35 208 142 170 230)

M="$S1|$S2|$S3"; X=0; SUM=0; for ((i=0;i<${#M};i++)); do c=$(printf %d "'${M:i:1}"); X=$((X^c)); SUM=$(((SUM+c)&255)); done; echo "xor=$X sum=$SUM"

for i in {0..16}; do a=$(printf %d "'${S1:i%${#S1}:1}"); b=$(printf %d "'${S2:(i*3)%${#S2}:1}"); c=$(printf %d "'${S3:(i*5)%${#S3}:1}"); k=$(( (a^b^c^X^((SUM+i*17)&255)) & 255 )); printf "\\x$(printf %02x $(( ${V[i]} ^ k )))"; done; echo
---------------------------------------------


LicenseVM (chall_b)
488 TRP

by V01D7R4C3
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
This is a firmware image taken from an ESP32 device. It protects a flag. Recover it.

L3m0n{vm_1s_n0t_s0ft}

cp "/mnt/c/Users/arthi/Downloads/chall_B (3).bin" /tmp/chall_B.bin

E=($(xxd -s 0x5ff4 -l 21 -p -c1 /tmp/chall_B.bin)); T=($(xxd -s 0x6009 -l 16 -p -c1 /tmp/chall_B.bin)); echo "${T[*]}"

C=66; K=(); for i in {0..15}; do x=$((0x${T[i]} ^ C)); v=$(( (((x>>5)|(x<<3)) + 7*i) & 255 )); K[i]=$(( v%94 + 33 )); C=$(( (K[i]+C) & 255 )); done; for i in {0..15}; do printf "\\x$(printf %02x ${K[i]})"; done; echo

for i in {0..20}; do printf "\\x$(printf %02x $(( 0x${E[i]} ^ K[i%16] )))"; done; echo

----------------------------------------------------




Opening Memory
498 TRP

by Für Elysia
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
A fleeting memory preserved in motion, guarded by a vow written in crimson. Even after the final curtain falls, an echo remains—silent, unbroken, and waiting to be remembered.
