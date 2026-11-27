; Name: anas mahmoud harb
; Student ID: 2025000985
; Section: Lab Group 1
; Question: Q1 8-Bit Addition with Carry

LDA 2500H       ; Load first 8-bit unsigned number from 2500H
MOV B, A        ; Copy first number to register B
LDA 2501H       ; Load second 8-bit unsigned number from 2501H
ADD B           ; Add B to Accumulator (A = A + B)
STA 2502H       ; Store the 8-bit sum at 2502H

MVI A, 00H      ; Clear Accumulator (assume no carry = 00H)
JNC NO_CARRY    ; If Carry flag = 0, jump to NO_CARRY
INR A           ; If Carry flag = 1, increment A to 01H

NO_CARRY:
STA 2503H       ; Store carry (00H or 01H) at 2503H
HLT             ; End program
