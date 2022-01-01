# Home
This is an implementation of the Little Man Computer with extended functionality.

## Differences between the standard implementation and this one
### Memory

Each address now holds values between 0-9999999 (inclusive) and there are 10,000 memory addresses (0-9999) as opposed to 100.
To reflect this the Address Register (IR) and Accumulator (AC) can now hold values up to 99999 (see why there is an extra digit below).

## Instructions

The Instruction register holds values between 0 and 99 to be able to hold the additional instructions (see the instruction table here for the full list of instructions and their op-codes). 

The new instructions are:
| Assembly instruction      | machine code | Description |
| -----------               | -----------  | ------------|
| ADDV                      | 11xxxxx      | Adds value from address specified (unless immediate addressing used) in VRAM to ACC|
| SUBV                      | 12xxxxx      | Subs value address specified in VRAM (unless immediate addressing used) from ACC|
| STAV                      | 13xxxxx      | Stores value in ACC to address specified in VRAM|
| LDAV                      | 15xxxxx      | Loads value from specified address in VRAM to ACC|
| PUSH                      | 14xxxxx      | Push VRAM to display |
| INPK                      | 19xxxxx      | Stores newest character input from keyboard to address specified in RAM|

## Addressing modes

The extended assembly can now make use of 3 addressing modes immediate, direct and indirect. Immediate is indicated by a # before the number, Direct by just writing the label/address location, and Indirect by using a * after the label/address.
### Examples:
(Taken from DisplayGreen.elmc) on the examples page

Immediate - 
~~~
SUB #768
~~~
Direct -
~~~
LDA INDEX
~~~
Indirect -
~~~
STAV INDEX*
~~~

### In Machine code

The left most digit of the operand of instructions which take data will be either 0 (immediate), 1 (direct), or 2 (indirect). 

For example:

`SUB #786` - `0200786` - `02` (opcode for sub) `0` (immediate addressing) `0786` (value to be subtracted)

`SUB 786`  - `0210786` - `02` (opcode for sub) `1` (immediate addressing) `0786` (address of value to be subtracted)

`SUB 786*` - `0220786` - `02` (opcode for sub) `2` (immediate addressing) `0786` (address of address of value to be subtracted)

## VRAM
content goes here

## KEYBOARD INPUT
content goes here