; Name:Anas mahmoud harb
; Student ID: 2025000985
; Section: Lab Group 1
; Question: Q3 Count Even and Odd Numbers

LDA 2500H       ; Load array length N from 2500H
MOV C, A        ; Set register C as loop counter
MVI D, 00H      ; Initialize D = 00H (Even counter)
MVI E, 00H      ; Initialize E = 00H (Odd counter)
LXI H, 2501H    ; Set HL pointer to start of array (2501H)

LOOP:
MOV A, M        ; Load current array element into A
ANI 01H         ; Check LSB (D0): 0 = Even, 1 = Odd
JNZ ODD         ; If result is non-zero, number is odd

INR D           ; Increment even counter
JMP NEXT        ; Jump to next element

ODD:
INR E           ; Increment odd counter

NEXT:
INX H           ; Point to next memory address
DCR C           ; Decrement counter N
JNZ LOOP        ; Repeat loop if C != 0

MOV A, D        ; Move even count to A
STA 2600H       ; Store even count at 2600H
MOV A, E        ; Move odd count to A
STA 2601H       ; Store odd count at 2601H
HLT             ; End program
