License Validator(crack me)
468 TRP

by 7hr!5h
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
We found this proprietary license-checking binary. It asks for a 39-character license key. Can you find the key that makes it say 'Correct'?

L3m0n{bf809a7f9dfc1d44dfd9ff1a8fe10981}

cp "/mnt/c/Users/arthi/Downloads/crackme (1)" /tmp/crackme && chmod +x /tmp/crackme

T=($(xxd -s 0x2080 -l 39 -p -c1 /tmp/crackme))

KEY=$(for i in ${!T[@]}; do printf "\\x$(printf %02x $(( ((0x${T[i]} - 3*i) & 255) ^ ((i + 0x5a) & 255) )))"; done); echo "$KEY"

echo "$KEY" | /tmp/crackme



urnstile
460 TRP

by mr.V_007
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
A password-protected vault binary. Enter the correct 10-character password to decrypt and retrieve the flag. The password is verified through a chain of byte-level transformations that must be reversed.

L3m0n{tw1st3d_l1k3_a_t0p}

cp "/mnt/c/Users/arthi/Downloads/turnstile (1)" /tmp/turnstile && chmod +x /tmp/turnstile

K=($(xxd -s 0x2070 -l 10 -p -c1 /tmp/turnstile)); E=($(xxd -s 0x20a0 -l 10 -p -c1 /tmp/turnstile))

PW=$(for i in {0..9}; do r=$(( (2*i+5) % 8 )); v=$((0x${E[i]})); printf "\\x$(printf %02x $(( (((v>>r)|(v<<(8-r)))&255) ^ 0x${K[i]} )))"; done); echo "$PW"

echo "$PW" | /tmp/turnstile
