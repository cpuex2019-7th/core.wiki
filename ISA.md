# FPU なしで動く実装済み命令

```
// rv32i
lui
auipc
jal
jalr
beq
bne
blt
bge
bltu
bgeu
lb
lh
lw
lbu
lhu
sb
sh
sw
addi
aslti
sltiu
xori
ori
andi
slli
srli
srai
add
sub
sll
slt
sltu
xor
srl
sra
or
and
// rv32m
mul
mulh
mulhsu
mulhu
div
divu
rem
remu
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