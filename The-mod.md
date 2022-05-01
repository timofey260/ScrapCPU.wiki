coming soon...

#rewriting compiller and machine to lua

rewriting some scripts to lua be very hard, but fast

#code understanding

#new compiller features

you can connect input to your cpu and use it as register

like this:

```json
"COPY INP1 REG1", //copy from first input to register1
"COPY INP2 REG3", //copy from second input to register3
```

also yo can use PUSH and POPI commands

```json
"PUSH INP1", // push input to stack
"PUSH REG2", // push reg2 to stack
"POP REG2", // get reg2 from stack to reg2
"POPI REG1", // get input from stack to reg1
```