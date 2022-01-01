# Base LMC examples
(taken from [Peter Higginsons LMC page](https://peterhigginson.co.uk/LMC/))
## Addition
```
        INP
        STA 99
        INP
        ADD 99
        OUT
        HLT
```
## Addition/Subtraction
```
        INP
        STA FIRST
        INP
        ADD FIRST
        OUT
        INP
        SUB FIRST
        OUT
        HLT
FIRST   DAT
```
## Max of two numbers
```
        INP
        STA FIRST
        INP
        STA SECOND
        SUB FIRST
        BRP HIGHER
        LDA FIRST
        BRA DONE
HIGHER  LDA SECOND
DONE    OUT
        HLT
FIRST   DAT
SECOND  DAT
```

# Extended Examples
## Draw green to whole display
```
draw_loop LDA GRN
          STAV INDEX*
	  LDA INDEX
	  ADD #1
	  STA INDEX
	  SUB #768
	  CALL reset
          BRA draw_loop
HLT
reset LDA #0
      STA INDEX
      RTN

GRN DAT 900
INDEX DAT 0
```