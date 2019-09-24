# FPU なしで動く命令

フィボナッチに向けて実装する命令
```
ADD: Add
ADDI: Add by Immediate
SUB: Sub
LW: Load Word
SW: Store Word
BEQ: Branch on Equal
BNE: Branch on Not Equal
BLT: Branch on Less than
```

その後実装する命令 (?)
```
LUI: Load Upper Immediate
JAL: Jump And Link by Immediate
JALR: Jump And Link by Register
SLLI: Shift Left Logically by Immediate
SRAI: Shift Right Arithmatically by Immediate
```

# FPU が必要な命令
```
FLW: Floating-point Load Word
FSW: Floating-point Store Word
FADDS: Floating-point Add
FSUBS: Floating-point Sub
FMULS: Floating-point Multiply
FDIVS: Floating-point Divide
FSQRTS: Floating-point Square-Root
FEQS: FLoating-point Equal Setting
FLES: Floating-point Less-or-Equal Setting
FSGNJXS: Floating-point Sign-Injection in Xor
FMVSX: Move to Floating-point register from Integer register
FCVTWS: Convert to Integer register from Floating-point register
FCVTSW: Convert to Floating-point register from Integer register
```