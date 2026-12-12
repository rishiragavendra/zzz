Login
356 TRP

by V01D7R4C3
Hard
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
Solve the Android challenge and recover its flag.

L3m0n{63406278fb071ffe8e519ee7d92cdb3a}

run these in wsl 

cd /tmp

echo "skzBCok6OelrSZwweaKPQ82rJkNCALjNLhjcbGmjjjPCHPf3SOHxAf9huGynD7ASLNhxLUbghwcxHOWKM8jw8l6IOg==" | base64 -d > blob.bin

KEY=$(openssl kdf -keylen 16 -kdfopt digest:SHA1 -kdfopt 'pass:Tr0ub4dor&3' -kdfopt salt:vulnlab-login-salt -kdfopt iter:10000 PBKDF2 | tr -d ':')

IV=$(head -c 12 blob.bin | xxd -p)

tail -c +13 blob.bin | head -c 39 | openssl enc -d -aes-128-ctr -K "$KEY" -iv "${IV}00000002"; echo

L3m0n{63406278fb071ffe8e519ee7d92cdb3a}

