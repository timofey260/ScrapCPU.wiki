# load your scripts

TimCPU mod directory has scriptfile.json file, what stores all your scripts

# Examples


### toggle value

can toggle values using button on inp1

reg1 is toggles between 0 and PISTONUP value

reg2 is toggles between 0 and 1

[video usage](https://www.youtube.com/watch?v=YKzOVqFdccA)

```json
"1": [
		"CONS PISTONUP 10"
		"JUMP START",
		"MARK TON",
		"COPY 1 REG2",
		"COPY PISTONUP REG1",
		"JUMP WAITIN",
		"MARK TOFF",
		"COPY 0 REG2",
		"COPY 0 REG1",
		"JUMP WAITIN",
		"MARK START",
		"COPY 0 REG1",
		"COPY 0 REG2",
		"MARK WAITIN",
		"SLEP 1",
		"WAIT",
		"TEST REG2 = 0 TON",
		"TEST REG2 = 1 TOFF"
	],
```