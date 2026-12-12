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

thanos ring tester

L3m0n{ebfd4c0ec86adbabab1a1d91f7933668}

cd /tmp && mkdir -p thanos && cd thanos && unzip -o /mnt/c/Users/arthi/Downloads/thanos_ring_tester.zip

S=($(printf '%s' 637c777bf26b6fc53001672bfed7ab76ca82c97dfa5947f0add4a2af9ca472c0b7fd9326363ff7cc34a5e5f171d8311504c723c31896059a071280e2eb27b27509832c1a1b6e5aa0523bd6b329e32f8453d100ed20fcb15b6acbbe394a4c58cfd0efaafb434d338545f9027f503c9fa851a3408f929d38f5bcb6da2110fff3d2cd0c13ec5f974417c4a77e3d645d197360814fdc222a908846eeb814de5e0bdbe0323a0a4906245cc2d3ac629195e479e7c8376d8dd54ea96c56f4ea657aae08ba78252e1ca6b4c6e8dd741f4bbd8b8a703eb5664803f60e613557b986c11d9ee1f8981169d98e949b1e87e9ce5528df8ca1890dbfe6426841992d0fb054bb16 | fold -w2))

RK=($(printf 'GAUNTLET16/outer/\x0d\x0e\x84' | sha256sum | cut -c1-64 | fold -w8) $(printf 'GAUNTLET16/inner/\x05\xec\x9d' | sha256sum | cut -c1-64 | fold -w8))

rotl() { echo $(( (($1 << $2) | ($1 >> (32-$2))) & 0xFFFFFFFF )); }; F() { local x=$(( $1 ^ $2 )); local y=$(( (0x${S[(x>>24)&255]}<<24) | (0x${S[(x>>16)&255]}<<16) | (0x${S[(x>>8)&255]}<<8) | 0x${S[x&255]} )); echo $(( y ^ $(rotl $y 8) ^ $(rotl $y 16) )); }

C=$(cat flag_encrypted.txt); OUT=""; for ((b=0;b<${#C};b+=16)); do L=$((16#${C:b:8})); R=$((16#${C:b+8:8})); for ((r=15;r>=0;r--)); do T=$L; L=$(( R ^ $(F $L $((16#${RK[r]}))) )); R=$T; done; OUT+=$(printf '%08x%08x' $L $R); done

echo "$OUT" | xxd -r -p | tr -d '\0'; echo

--------- all done love you gn




H=6ef8839c88897a74484460fe2e0137cd; S=0; for ((i=0;i<32;i++)); do S=$((S+16#${H:i:1})); done; echo "$S % 27 = $((S%27))"
------------------------------------



