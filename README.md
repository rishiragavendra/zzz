Prefs
498 TRP

by V01D7R4C3
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
Solve the Android challenge and recover its flag.

L3m0n{740beff8f497dfb3a3718c500390030e}

S=(71 236 93 61 230 70 210 102)

D=(33 150 88 138 46 248 1 81 85 207 88 36 30 195 104 169 100 226 97 44 18 192 103 166 98 236 53 49 93 219 46 190 116 245 37 105 80 134 107)

for i in ${!D[@]}; do printf "\\x$(printf %02x $(( D[i] ^ ((S[i%8] ^ ((i*31+42)&255)) & 255) )))"; done; echo


