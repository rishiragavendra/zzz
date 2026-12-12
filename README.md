konami lock tester 

L3m0n{e4b5e30095666cabbb0d7c21aca6cd59}

cd /tmp && unzip -o /mnt/c/Users/arthi/Downloads/konami_lock_tester.zip && chmod +x konami_lock && F=/tmp/konami_lock

K=($(xxd -s 0x2020 -l 16 -p -c1 $F)); D=($(xxd -s 0x2040 -l 39 -p -c1 $F))

M=0xffffffff; H=$((0x811c9dc5)); for b in "${K[@]}"; do H=$(( ((H ^ 0x$b) * 0x1000193) & M )); done; printf '%x\n' $H

ST=$((H|1)); P=($(seq 0 255)); for ((i=255;i>0;i--)); do ST=$(( (ST*0x19660d+0x3c6ef35f) & M )); j=$(( (ST>>13) % (i+1) )); t=${P[i]}; P[i]=${P[j]}; P[j]=$t; done; for i in {0..255}; do INV[${P[i]}]=$i; done

S=$(( H ^ 0xa5a5a5a5 )); PR=$(( H & 255 )); for i in {0..38}; do S=$(( (S*0x41c64e6d+0x3039) & M )); k=$(( (S>>17)&255 )); b=${INV[$((0x${D[i]}))]}; r=$(( (i+3)&7 )); b=$(( ((b>>r)|(b<<(8-r)))&255 )); b=$(( ((b^k)-PR)&255 )); printf "\\x$(printf %02x $b)"; PR=$(( ((7*i+0x5b)^b)&255 )); S=$(( S ^ ((b*0x9e3779b1)&M) )); done; echo

echo 'L3m0n{e4b5e30095666cabbb0d7c21aca6cd59}' | /tmp/konami_lock
----------------------------------------------------
L3m0n{3lysi4_My_TruE_H3rrsch3r} - opening memory gif 
----------------------------------------------------

Vandallooo00000r T-37 🐯
500 TRP

by justfreakinggood
Medium
Starts at 500 TRP. Falls as more studios solve it, down to 50.

The task
Vandallooor Zoo, 5:40 a.m. : Tiger T37 is missing from her enclosure. The keeper found no blood, only a half-eaten rasher of bacon and a ball of yarn tangled in the railway fence behind the cage. Sixteen cats came to look, seven to a row, in the order they were born. Read what they saw in two voices first, then mend the fence, and you will find where T37 went. 🐾🐅😸🐆🐈😸😾😸😻😸😺🐅😺😹😺😸😺🐯😻😹😼🐅🐱😸🐯😹😾😸😻😹😿😸🐱😹🐆🐆🐾🐅🐯🐆🐯😸😽🐅😼🐅🙀😸😺😹😿🐆😻😸😺😹🐱😹🐈🐅🐆🐆😼😸😿😸😸🐅🐈😹🐱😹🐯🐅😹🐅😽🐆🙀🐆😿😸😼🐅🙀😹🐆🐆😺😸😾🐅🐈🐆🐆😹😽🐆😾😸😸🐆🐯🐅😹😸🐈😹😸🐅😺😸😿🐆🦁🐆😼🐆🦁🐅😺🐯😼🐆🙀🐅🐅😸🐅😹🐅🐅😾😹🦁😸🐅🐆😹🐆🐈😸😸🐆😸🐅😾😸🦁🐅🙀😸🦁🐆😺🐆🐆🐅🙀🐆😻😹🐅😸😹😹🙀🐅🙀🐆🐆😸😸🐆🧶🐆😹😸😹😹😾😹😽😹🙀🐅😿😸😼🐆😻🐯😾😸😽🐆🐈🐆😸🐅😾🐆🙀🐅😺😹😸🐅😸🧶🐱😹🐱😸🐆🐅😻😹😾😹🙀😹😼🐅😼🐆😸😹😽🐅😼🐅😸🐆🐯🐆😾😹😺🐅🐱😹🐱😸🧶
both not come
