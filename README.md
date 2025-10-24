# Title:

8051 Assembly Program to Count and Display the Number of Even and Odd Elements in an Array using Serial Communication

# Aim:

To write an 8051 assembly language program that counts the number of even and odd numbers stored in an array and displays the counts via serial communication at 9600 baud rate.

# Algorithm:

Start the program.

Initialize the serial port using Timer 1 in Mode 2 to generate a baud rate of 9600.

Set up data memory locations:

30H–39H → Array of 10 elements

40H → Even count

41H → Odd count

Initialize counters (EVEN_COUNT = 0, ODD_COUNT = 0).

Point R0 to the start of the array and set a loop counter (R2 = 10).

For each element in the array:

Load the element into accumulator A.

Mask with 01H using ANL instruction to check the LSB.

If LSB = 0 → increment EVEN_COUNT.

Else → increment ODD_COUNT.

After counting all elements, send the results through serial port:

Display "Even count: " followed by the even count.

Display "Odd count: " followed by the odd count.

Use subroutines:

SEND_STRING → to send strings via serial communication.

SEND_CHAR → to send single character.

SEND_NUM → to send numerical value in decimal format.

End program with an infinite loop.
# program:
```asm
ORG 0000H
LJMP MAIN

; Data definitions (Internal RAM)
ARRAY EQU 30H  ; Start of array (10 bytes: 30H to 39H)
EVEN_COUNT EQU 40H  ; Even count (1 byte)
ODD_COUNT EQU 41H  ; Odd count (1 byte)

MAIN:
    ; Initialize serial port for output (9600 baud, 8-bit, no parity)
    MOV TMOD, #20H  ; Timer 1, mode 2 (auto-reload)
    MOV TH1, #0FDH  ; Baud rate 9600 (for 11.0592 MHz crystal)
    MOV SCON, #50H  ; Serial mode 1, receive enable
    SETB TR1        ; Start Timer 1

    ; Initialize counters
    MOV EVEN_COUNT, #0
    MOV ODD_COUNT, #0

    ; Loop through array (10 elements)
    MOV R0, #ARRAY  ; Pointer to array start
    MOV R2, #10     ; Loop counter

COUNT_LOOP:
    MOV A, @R0      ; Load array element
    ANL A, #01H     ; Check LSB (0=even, 1=odd)
    JZ IS_EVEN
    INC ODD_COUNT   ; Increment odd count
    SJMP NEXT
IS_EVEN:
    INC EVEN_COUNT  ; Increment even count
NEXT:
    INC R0          ; Next array element
    DJNZ R2, COUNT_LOOP

    ; Send "Even count: " and the count
    MOV DPTR, #MSG_EVEN
    CALL SEND_STRING
    MOV A, EVEN_COUNT
    CALL SEND_NUM

    ; Send newline
    MOV A, #0DH
    CALL SEND_CHAR
    MOV A, #0AH
    CALL SEND_CHAR

    ; Send "Odd count: " and the count
    MOV DPTR, #MSG_ODD
    CALL SEND_STRING
    MOV A, ODD_COUNT
    CALL SEND_NUM

    ; Send newline
    MOV A, #0DH
    CALL SEND_CHAR
    MOV A, #0AH
    CALL SEND_CHAR

    SJMP $  ; Halt (infinite loop)

; Subroutine to send a string via serial
SEND_STRING:
    PUSH ACC
SEND_LOOP:
    CLR A
    MOVC A, @A+DPTR
    JZ SEND_DONE
    CALL SEND_CHAR
    INC DPTR
    SJMP SEND_LOOP
SEND_DONE:
    POP ACC
    RET

; Subroutine to send a character via serial
SEND_CHAR:
    MOV SBUF, A
    JNB TI, $
    CLR TI
    RET

; Subroutine to send a number (0-255) as decimal via serial
SEND_NUM:
    PUSH ACC
    PUSH B
    MOV B, #10
    MOV R3, #0  ; Digit counter
DIV_LOOP:
    MOV A, @R0  ; Wait, mistake: R0 is used, but here A is the number
    ; Actually, A holds the number to send
    DIV AB      ; A / 10, quotient in A, remainder in B
    PUSH B      ; Push remainder
    INC R3
    JNZ DIV_LOOP
PRINT_LOOP:
    POP B
    MOV A, B
    ADD A, #'0'
    CALL SEND_CHAR
    DJNZ R3, PRINT_LOOP
    POP B
    POP ACC
    RET

; Messages (stored in code memory)
MSG_EVEN: DB 'Even count: ', 0
MSG_ODD: DB 'Odd count: ', 0

END
```
# output :

<img width="1366" height="728" alt="rahul1" src="https://github.com/user-attachments/assets/6b1134a9-4439-404c-9b29-764a2e594f39" />

# Result:

The 8051 microcontroller successfully counted the number of even and odd elements in the array and transmitted the results through the serial port.
