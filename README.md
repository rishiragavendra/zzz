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
