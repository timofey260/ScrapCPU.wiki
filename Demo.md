this programm:
* add input to reg0
* if reg0 = 2 it add to reg0 25 and save it to reg1
* if reg0 != 2 it goes to start

```
MARK FRS
COPY INP REG0
TEST REG0 = 2 LOOP
JUMP FRS
MARK LOOP
ADDI REG0 25 REG1
```