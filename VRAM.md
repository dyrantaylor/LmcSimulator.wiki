# Layout

The VRAM contains 768 addresses which can hold values of 0-9999999.
The display is 24x32 and is laid out in VRAM such that addresses 0-23 are the first x-row ((0,0) to (0,23)) then the next 24 are they y=1 and so on.
The values are laid out such that rrggbba, where r is the red value from 0-99, g is the green value from 0-99, b is the blue value from 0-99 and a is the alpha value from 0-9.