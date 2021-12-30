|                           |              | <td colspan=3>  Supported  Addressing Modes                                              ||||
| -                         |             -|   -                                                                                |-|-|-|
| Assembly instruction      | machine code |Description                                                                         |IM| DI| IN|
| ADD                       | 01xxxxx      | Add the contents of the memory address to the Accumulator                          |&check;|&check;|&check;|
| SUB                       | 02xxxxx      | Subtract the contents of the memory address from the Accumulator                   |&check;|&check;|&check;|
| STA                       | 03xxxxx      | Store the value in the Accumulator in the memory address given.                    |&cross;|&check;|&check;|
| LDA                       | 05xxxxx      | Load the Accumulator with the contents of the memory address given                 |&cross;|&check;|&check;|
| BRA                       | 06xxxxx      | Branch - use the address given as the address of the next instruction              |&cross;|&check;|&check;|
| BRZ                       | 07xxxxx      | Branch to the address given if the Accumulator is zero                             |&cross;|&check;|&check;|
| BRP                       | 08xxxxx      | Branch to the address given if the Accumulator negative flag is false              |&cross;|&check;|&check;|
| INP                       | 0900001      | Take from input to ACC                                                             |N/a|N/a|N/a|
| INPK                      | 0900011      | Stores newest character input from keyboard to address specified in RAM            |N/a|N/a|N/a|
| OUT                       | 0900002      | Output ACC                                                                         |N/a|N/a|N/a|
| OTC                       | 0900022      | Output ACC as ASCII character                                                      |N/a|N/a|N/a|
| HLT                       | 0000000      | Stop code execution                                                                |N/a|N/a|N/a|
| ADDV                      | 11xxxxx      | Adds value from address specified (unless immediate addressing used) in VRAM to ACC |&check;|&check;|&check;|
| SUBV                      | 12xxxxx      | Subs value address specified in VRAM (unless immediate addressing used) from ACC   |&check;|&check;|&check;|
| STAV                      | 13xxxxx      | Stores value in ACC to address specified in VRAM                                   |&cross;|&check;|&check;|
| LDAV                      | 15xxxxx      | Loads value from specified address in VRAM to ACC                                  |&cross;|&check;|&check;|
| PUSH                      | 14xxxxx      | Push VRAM to display                                                               |N/a|N/a|N/a|
|CALL                       | 21xxxxx      | Move to the specified address and resume exectution from the next Address when `RTN` is used |&cross;|&check;|&check;|
|RTN                        | 2200000      | Return to the instruction after CALL was used, crash otherwise                              |N/a|N/a|N/a|
|DAT                        | N/a          | Used to show that this memory address is just data|N/a|N/a|N/a|