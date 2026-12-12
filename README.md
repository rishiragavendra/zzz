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
FLYING MORTAR 

L3m0n{6ef8839c88897a74484460fe2e0137cd}

cd /tmp && unzip -o "/mnt/c/Users/arthi/Downloads/FLYING MORTAR.zip"

E=($(xxd -s 0x211 -l 39 -p -c1 "/tmp/FLYING MORTAR/stupa.gb"))

for i in {0..38}; do printf "\\x$(printf %02x $(( 0x${E[i]} ^ ((13*i+0x9e)&255) )))"; done; echo
----------------------------------------------
ciphertexts.txt

L3m0n{f85dbe01d2f6cb42a45c08683987504e}

K=(fc 8e 46 48 c6 c9 84 41 9b 31 fa 74 84 00 27 bc)

C=($(sed -n 3p "/mnt/c/Users/arthi/Downloads/ciphertexts (1).txt" | tr -d '\r' | fold -w2))

for i in "${!C[@]}"; do printf "\\x$(printf %02x $(( 0x${C[i]} ^ 0x${K[i%16]} )))"; done; echo

-------------------------------
jujutsu tester ( keep as last priority cuz claude took 8 mins to solve ts so this is hard )

L3m0n{d7cd7be38692851139675ccef754fd55}

---------------------------




H=6ef8839c88897a74484460fe2e0137cd; S=0; for ((i=0;i<32;i++)); do S=$((S+16#${H:i:1})); done; echo "$S % 27 = $((S%27))"
------------------------------------



