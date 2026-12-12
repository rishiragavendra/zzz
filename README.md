Logs
440 TRP

by V01D7R4C3
Medium
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
Logs... ????

L3m0n{b0bd7a374b62fd00477b7d93e364a37a}

S=(8 31 67 70 58 35 157 62)

D=(11 66 163 218 159 178 246 38 45 29 241 131 202 246 168 124 1 115 88 190 177 201 80 17 8 43 1 182 176 194 9 29 17 101 79 249 166 136 9)

for i in ${!D[@]}; do printf "\\x$(printf %02x $(( D[i] ^ ((S[i%8] ^ ((i*31+79)&255)) & 255) )))"; done; echo

adb logcat -s VulnLab
