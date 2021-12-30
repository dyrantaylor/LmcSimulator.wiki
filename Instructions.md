|                           |              | <td colspan=3>  Supported Modes                                              ||||
| -                         |             -|   -                                                                                |-|-|-|
| Assembly instruction      | machine code |Description                                                                         |IM| DI| IN|
| ADD                       | 01xxxxx      | Add the contents of the memory address to the Accumulator                          |-[ ]|||
| SUB                       | 02xxxxx      | Subtract the contents of the memory address from the Accumulator                   ||||
| STA                       | 03xxxxx      | Store the value in the Accumulator in the memory address given.                    ||||
| LDA                       | 05xxxxx      | Load the Accumulator with the contents of the memory address given                 ||||
| BRA                       | 06xxxxx      | Branch - use the address given as the address of the next instruction              ||||
| BRZ                       | 07xxxxx      | Branch to the address given if the Accumulator is zero                             ||||
| BRP                       | 08xxxxx      | Branch to the address given if the Accumulator negative flag is false              ||||
| INP                       | 0900001      | Take from input to ACC                                                             ||||
| INPK                      | 0900011      | Stores newest character input from keyboard to address specified in RAM            ||||
| OUT                       | 0900002      | Output ACC                                                                         ||||
| OTC                       | 0900022      | Output ACC as ASCII character                                                      ||||
| HLT                       | 0000000      | Stop code execution                                                                ||||
| ADDV                      | 11xxxxx      | Adds value from address specified (unless immediate addressing used) in VRAM to ACC||||
| SUBV                      | 12xxxxx      | Subs value address specified in VRAM (unless immediate addressing used) from ACC   ||||
| STAV                      | 13xxxxx      | Stores value in ACC to address specified in VRAM                                   ||||
| LDAV                      | 15xxxxx      | Loads value from specified address in VRAM to ACC                                  ||||
| PUSH                      | 14xxxxx      | Push VRAM to display                                                               ||||
