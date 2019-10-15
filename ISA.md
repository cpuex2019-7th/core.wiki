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

## 即値に関する注意
32bit 幅即値を利用したいときは、以下のように `li` を使う。
```
li rd (32bit幅即値)
``` 
なお、32bit 幅とは言っても MSB は符号ビットであるので、 `-0x80000000` から `0x7FFFFFFF` までの間しか使えないことに注意。

また浮動小数点レジスタに対して直接の即値読み込みを行う命令は存在しない。以下のように `li` で整数レジスタに 16 進数表現を入れて、 `fmvxs` で浮動小数点レジスタにそのビット列をコピーする。
```
; rd は適当な整数レジスタ
; f1 に 0.4 を書きたい時
li rd, (0.4 の 32bit 幅の16進数表現)
fmvxs f1, rd
```