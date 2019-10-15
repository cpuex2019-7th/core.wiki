# ISA
1st は rv32imf サブセット。仕様はすべて以下に準拠しているはず。
https://riscv.org/specifications/
以下の命令に対応している。

## rv32i サブセット
```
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
```

# rv32m
```
mul
mulh
mulhsu
mulhu
div
divu
rem
remu
```

## rv32f サブセット
```
FLW: Floating-point Load Word
FSW: Floating-point Store Word
FMV.W.X: Floating-point Move Word from Integer
FMV.X.W: Floating-point Move Word to Integer
FADD.S: Floating-point Add
FSUB.S: Floating-point Sub
FMUL.S: Floating-point Multiply
FDIV.S: Floating-point Divide
FSQRT.S: Floating-point Square-Root
FEQ.S: FLoating-point Equal Setting
FLE.S: Floating-point Less-or-Equal Setting
FCVT.W.S: Convert to Integer register from Floating-point register
FCVT.S.W: Convert to Floating-point register from Integer register
FSGNJ.S
FSGNJN.S
FSGNJX.S 
```
## ニーモニック

アセンブラ側では以下のようなニーモニックを持っている。

```
j ラベル … jal zero, ラベル
li rd, imm[31:0] … rd に addi と lui で 32 bit 即値を入れる
fneg rd, rs1 ... fsgnjn rd, rs1, rs1
fabs rd, rs1 ... fsgnjx rd, rs1, rs1
```