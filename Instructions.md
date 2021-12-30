
| Assembly instruction      | machine code | Description |
| -----------               | -----------  | ------------|
| ADDV                      | 11xxxxx      | Adds value from address specified (unless immediate addressing used) in VRAM to ACC|
| SUBV                      | 12xxxxx      | Subs value address specified in VRAM (unless immediate addressing used) from ACC|
| STAV                      | 13xxxxx      | Stores value in ACC to address specified in VRAM|
| LDAV                      | 15xxxxx      | Loads value from specified address in VRAM to ACC|
| PUSH                      | 14xxxxx      | Push VRAM to display |
| INPK                      | 19xxxxx      | Stores newest character input from keyboard to address specified in RAM|