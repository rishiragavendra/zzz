Oracle's Riddle
388 TRP

by justfreakinggood
Hard
Started at 500 TRP. Falls as more studios solve it, down to 50.

The task
One secret input pattern makes the oracle say ROOT and prints the flag. Files: model.json, query.py, samples.csv, model_card.md

Flag format: L3m0n{<32 hex digits>}

L3m0n{ab5578c8cfcf30472a42aa99bcc8cd6d}

steps

mkdir -p ~/oracle && cd ~/oracle

cp "/mnt/c/Users/arthi/Downloads/Oracle (1).zip" .

unzip -o "Oracle (1).zip"

python3 query.py 10 11 5 5 7 8 12 8 12 15 12 15 3 0 4 7 2 10 4 2 10 10 9 9 11 12 12 8 12 13 6 13

how did u come up with python3 query.py 10 11 5 5 7 8 12 8 12 15 12 15 3 0 4 7 2 10 4 2 10 10 9 9 11 12 12 8 12 13 6 13 ?
ans - I read the numbers straight out of `model.json`. The "neural network" is a disguised distance check against a hidden list of 32 numbers.

**1. Each input gets two neurons.** For every input `x[i]`, the first layer has two neurons. One computes `relu(x[i] - t)` and the other computes `relu(t - x[i])`, where `t` comes from the bias values (`b1`). Only one of the two is ever positive, and their sum is `|x[i] - t|`, the distance between the input and `t`.

**2. The output adds up those distances.** Every hidden neuron has weight `-1/32` toward "admin" and `0` toward "user". The output biases are `user = 5` and `admin = 10`. So:
```
admin = 10 - (total distance)/32
user  = 5
```
ROOT is printed when `admin > user`, which means the total distance from the hidden list is under 160.

**3. The hidden list is in the biases.** The bias pairs are `-10, +10`, then `-11, +11`, then `-5, +5`, and so on. Taking the positive value of each pair gives:
```
10 11 5 5 7 8 12 8 12 15 12 15 3 0 4 7 2 10 4 2 10 10 9 9 11 12 12 8 12 13 6 13
```

**4. Why use exactly those numbers.** Inputs close enough would also pass the check, but `query.py` builds the flag from your input. It rounds each value and prints it as a hex digit, for example `10 → a`, `11 → b`, `15 → f`. Only the exact hidden numbers give the real flag: `ab5578c8cfcf30472a42aa99bcc8cd6d`.

**To pull the numbers out yourself** in Ubuntu, from the `~/oracle` folder:
```bash
python3 -c "import json; b=json.load(open('model.json'))['b1']; print(*[int(b[i+1]) for i in range(0,64,2)])"
```
