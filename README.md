; Name: Anas mahmoud harb
; Student ID: 2025000985
; Section: Lab Group 1
; Question: Q2 1's and 2's Complement

LDA 2500H       ; Load 8-bit number from 2500H
CMA             ; Compute 1's complement (invert all bits)
STA 2501H       ; Store 1's complement at 2501H

INR A           ; Add 1 to get 2's complement
STA 2502H       ; Store 2's complement at 2502H
HLT             ; End program
